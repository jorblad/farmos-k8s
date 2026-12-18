[![Build and Push Docker Image](https://github.com/jorblad/farmos-k8s/actions/workflows/release.yml/badge.svg)](https://github.com/jorblad/farmos-k8s/actions/workflows/release.yml)

# farmos-k8s

This project sets up a Docker image for farmOS with additional modules, designed to run on Kubernetes.

## Included Modules

The following modules are included in this setup:

- `farm_ledger`
- `farmos_asset_link`
- `gin_login`
- `farm_organic`
- `farm_map_custom_layers`
- `farm_crop_plan`
- `oauth_login_oauth2`

## Building the Docker Image

To build the Docker image, run the following command:

```sh
docker build -t farmos-k8s .
```

## Releases and deployment

| Workflow | Runs | Purpose |
|---|---|---|
| **Build check (PRs)** | on PRs touching `Dockerfile` / `project/**` | Test build, nothing pushed |
| **1. Release** | automatically on push to `main` touching `Dockerfile` / `project/**`; or manually | Build + push image, create tag/Release, then update k8s manifests |
| **2. Update k8s manifests** | called by Release; or manually | Set the image tag in `k8s/*.yaml` and commit to `main` |

The version comes from the Dockerfile `FROM farmos/farmos:X.Y.Z` line, giving
`vX.Y.Z`. If that tag exists already (for example only `composer.json` changed)
the next revision is used: `vX.Y.Z.1`, `vX.Y.Z.2`, ...

**If something fails**

- Open the failed run and click **Re-run failed jobs**. Finished steps are not repeated.
- Whole release again: Actions -> *1. Release* -> Run workflow (optionally give `version`).
- Image already pushed, only tag/release/manifests missing: run *1. Release* with `skip_build`.
- Only the manifest commit failed: run *2. Update k8s manifests* with the version.

The manifests are committed, not applied: roll out with `kubectl apply -f k8s/`
(or let your GitOps tool pick up the commit).

## Running the Docker Container
```sh
docker run -p 80:80 farmos-k8s
```

## Deploying to Kubernetes

1. Ensure you have a Kubernetes cluster set up and `kubectl` configured.
2. Create a Kubernetes deployment and service configuration in the `k8s` directory.
3. Apply the configurations using `kubectl`:

```sh
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```

## Adding Modules

To add or update modules, modify the `composer.json` file in the `project` directory and rebuild the Docker image.


## Support

For support, visit the following resources:

- [Documentation](https://farmOS.org/guide)
- [Forum](https://farmOS.discourse.group)
- [Chat](https://matrix.to/#/#farmOS:matrix.org)
