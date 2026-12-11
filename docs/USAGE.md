# Usage

What TJ sees from this repo, and what to do when it breaks.

## On a PR

- **An "Argo CD Diff Preview" comment** with the rendered diff of every app the PR touches, updated on each push.
- **Bump PRs from other repos' releases** (`chore: bump ...`). They merge themselves once the checks pass.
- **Renovate PRs** (`chore(deps): update ...`). Everything below a major merges itself after seven days; yggdrasil's pin, and an image from GHCR, Quay or ECR, with no wait. Majors wait for TJ, and so does every bump of LiteLLM's postgres chart ([why](CONFIGURATION.md#renovate)).

## In Argo CD

Every app syncs from `main` within Argo CD's poll after a merge. Refresh one app to skip the wait:

```bash
kubectl -n argo-system annotate application <app> argocd.argoproj.io/refresh=normal --overwrite
```

## When it breaks

- **`Validate manifests` fails with "Failed to extract application".** Argo CD couldn't render that app. The error in the job's log is the same one Argo CD would show after a merge, such as a missing file or a chart that won't template. Fix the manifest in the PR.
- **`Validate manifests` times out.** A PR that touches many apps can need more than the job's `TIMEOUT` (300 seconds). Raise it in `pr.yml`, or split the PR.
- **A bump PR doesn't merge itself.** One of the checks failed on it; the job's log says which app. Fix forward in the releasing repo, or fix the manifest here in its own PR.
- **An app is OutOfSync or Degraded after a merge.** The render passed but the cluster refused it, often a missing Secret or volume. Check the README's list, and the app's events with `kubectl`.
- **`litellm-postgres-0` crash-loops with "database files are incompatible with server".** The postgres chart moved PostgreSQL to a new major, which won't start on the old one's data. Upgrade the data as below. Until you do, LiteLLM can't start either, since it runs its migrations against the database first.

## Upgrading LiteLLM's PostgreSQL

The groundhog2k postgres chart has no upgrade of its own, so a new major needs `pg_upgrade` run by hand on the volume. `tianon/postgres-upgrade:<old>-to-<new>` carries both versions' binaries. The data lives in `pg/` on the `litellm-postgres-data` volume, and the new major's pod only checks its version there and exits, so it can keep crash-looping while you work.

1. Find the node the volume is attached to, since it's ReadWriteOnce:

   ```bash
   kubectl get volumeattachment -o custom-columns=PV:.spec.source.persistentVolumeName,NODE:.spec.nodeName | grep litellm-postgres
   ```

2. Start a pod on that node with the volume, as the postgres user (999). Set its image's tag and `nodeName`, then `kubectl apply -f` it:

   ```yaml
   apiVersion: v1
   kind: Pod
   metadata:
     name: litellm-pg-upgrade
     namespace: litellm-system
     annotations:
       sidecar.istio.io/inject: "false"
   spec:
     nodeName: k8s-node-1
     restartPolicy: Never
     securityContext:
       runAsUser: 999
       runAsGroup: 999
       fsGroup: 999
     containers:
       - name: upgrade
         image: docker.io/tianon/postgres-upgrade:18-to-19
         command: ["sleep", "infinity"]
         workingDir: /var/lib/postgresql/data
         env:
           - name: PGDATAOLD
             value: /var/lib/postgresql/data/pg
           - name: PGDATANEW
             value: /var/lib/postgresql/data/pg-new
         volumeMounts:
           - name: data
             mountPath: /var/lib/postgresql/data
     volumes:
       - name: data
         persistentVolumeClaim:
           claimName: litellm-postgres-data
   ```

3. Check the data fits twice on the volume (`df -h .` and `du -sh pg`), then upgrade by copying, which leaves the old data as it was. The first command creates the new cluster and checks it against the old one:

   ```bash
   kubectl -n litellm-system exec litellm-pg-upgrade -- docker-upgrade pg_upgrade --check
   kubectl -n litellm-system exec litellm-pg-upgrade -- docker-upgrade pg_upgrade
   ```

4. Carry over `pg_hba.conf`, whose last line lets LiteLLM log in over the network. The new cluster's only allows local logins. Then move the new data into place, keep the old as a backup, and delete `delete_old_cluster.sh`, which would now delete the new data:

   ```bash
   kubectl -n litellm-system exec litellm-pg-upgrade -- sh -c 'cp -p pg/pg_hba.conf pg-new/ && mv pg pg-old-backup && mv pg-new pg && rm delete_old_cluster.sh'
   ```

5. Delete the upgrade pod first, so it lets go of the volume, then restart PostgreSQL and LiteLLM:

   ```bash
   kubectl -n litellm-system delete pod litellm-pg-upgrade
   kubectl -n litellm-system delete pod litellm-postgres-0
   kubectl -n litellm-system wait --for=condition=Ready pod/litellm-postgres-0 --timeout=300s
   kubectl -n litellm-system delete pod -l app.kubernetes.io/name=litellm
   ```

6. `pg_upgrade` doesn't carry the planner's statistics over, so rebuild them:

   ```bash
   kubectl -n litellm-system exec litellm-postgres-0 -c postgres -- vacuumdb -U postgres --all --analyze-in-stages --missing-stats-only
   kubectl -n litellm-system exec litellm-postgres-0 -c postgres -- vacuumdb -U postgres --all --analyze-only
   ```

Once LiteLLM has run for a while, delete `pg-old-backup` from the volume. To roll back before then, move it back to `pg` and pin the chart's `image.tag` to the old version in `values-postgres.yml`.
