# gigevate-recommendation-deploy

Describes how the Gigevate Recommendation API runs on OpenShift. Argo CD watches the `main`
branch and makes the cluster match it (GitOps).

> **This repo is public**, because the shared Argo CD can only read public repos.
> Never commit secrets, tokens or pull secrets. The pull secret for the private image lives
> only in the cluster, linked to the `default` ServiceAccount of each namespace.

## Structure

```
base/                  what both environments share
  configmap.yaml       scoring weights
  deployment.yaml      the pods: image, probes, resources
  service.yaml         internal address
  route.yaml           public HTTPS address
  postgresql.yaml      the database: StatefulSet + disk (PVC) + internal Service
  kustomization.yaml   list of files + the image tag
overlays/
  test/                namespace paas-group3-test, 1 replica
  showcase/            namespace paas-group3-showcase, 1 replica
```

Kustomize takes `base` and applies the small differences of an overlay on top. The two Argo CD
Applications, `gigevate-recommendation-test` and `gigevate-recommendation-showcase`, are in
[inholland-cloud/argoCD](https://github.com/inholland-cloud/argoCD). Each points to one overlay.

Preview the result without changing anything:

```
oc kustomize overlays/test
oc kustomize overlays/showcase
```

**Every push to `main` is deployed automatically**, usually within a few minutes. Make changes
in Git, not in the console: Argo CD undoes manual changes to anything defined here (selfHeal).
A resource you remove from Git is also deleted from the cluster (prune).

## Change the weights

1. Edit `base/configmap.yaml`. The weights must add up to 100, otherwise the API does not start.
2. Commit and push to `main`, and wait until Argo CD shows `Synced`.
3. Restart the pods. They read the weights only at startup, so a changed ConfigMap alone does nothing:

```
oc rollout restart deployment/recommendations-api -n paas-group3-test
oc rollout restart deployment/recommendations-api -n paas-group3-showcase
```

This changes both environments. Check test before you restart showcase.

## Release a new version

The app repo builds an image for every commit on its `main`, with the tag `sha-` + the first
7 characters of the commit. The tag in `base/kustomization.yaml` is used by **both**
environments, so changing it updates both at once. To go through test first:

1. **Test.** Add the new tag to `overlays/test/kustomization.yaml` and push. An overlay wins from the base:

   ```yaml
   images:
     - name: ghcr.io/inholland-cloud/gigevate-recommendation-api
       newTag: sha-xxxxxxx
   ```

2. **Check** that the new version works in test.
3. **Showcase.** In one commit, put the new tag in `base/kustomization.yaml` and remove the
   `images:` block from the test overlay. Push.

For a small change you can skip step 1 and change only the line in `base`.
Do not use `latest`: Argo CD cannot see that it changed, and you cannot roll back to it.

## Roll back

Undo the commit that caused the problem. Argo CD then deploys the previous version:

```
git log --oneline
git revert <commit>
git push
```

If you roll back weights, also restart the pods (see above). Do not use `oc rollout undo`:
Argo CD puts back what is in Git.

## Check the status

```
oc get applications.argoproj.io -n paas-group3-argocd
oc get pods,route -n paas-group3-test
```

## Database

Each namespace has its own PostgreSQL (`base/postgresql.yaml`) with a 1Gi disk on
`berry-storage-block`. It is only reachable inside the namespace, as `recommendations-db:5432`.
Argo CD starts it before the API (sync wave `-1`). The API creates and updates the tables itself
when it starts (EF Core migrations), so there is no separate step for that.

**The Secret `recommendations-db` is not in Git** (this repo is public). Create it once per
namespace, **before** Argo CD deploys the database, each with its own password:

```powershell
$pw = -join ((48..57) + (65..90) + (97..122) | Get-Random -Count 24 | ForEach-Object { [char]$_ })
oc create secret generic recommendations-db --from-literal=POSTGRESQL_USER=gigevate --from-literal=POSTGRESQL_PASSWORD=$pw --from-literal=POSTGRESQL_DATABASE=recommendations -n paas-group3-test
```

Only letters and digits: characters like `;` or `=` would break the connection string.
Check it with `oc describe secret recommendations-db -n <namespace>` (shows the keys, not the values).

Look in the database:

```
oc exec -it recommendations-db-0 -n paas-group3-test -- psql -d recommendations -c "\dt"
```

**Never delete the PVC `data-recommendations-db-0`**: that deletes all events and logs.
Deleting the StatefulSet keeps the PVC.
