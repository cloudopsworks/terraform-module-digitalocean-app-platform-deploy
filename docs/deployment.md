# DigitalOcean App Platform Deployment

## Blueprint deployment

Copy `inputs-DIGITALOCEAN-APPPLATFORM-ENV.yaml` into the environment's application configuration. The existing provider-specific Blueprint job selects this module and supplies `release_name`, `settings`, and the prepared `artifact`.

Pin the repository root, for example `git::https://github.com/cloudopsworks/terraform-module-digitalocean-app-platform-deploy.git?ref=<approved-release>`. Use the existing target directory, backend key, release identity, and provider configuration when switching from the earlier application-deploy repository. This source move does not add a Terraform module nesting level or rename existing resources.

The caller must stage absolute application artifact paths, configure the backend and providers, and give the deployment identity only the needed permissions. Do not commit credentials or sensitive settings.

## Prerequisites and ownership

Use `project_name` to select a uniquely named existing project in the configured DigitalOcean team. Use `project_id` instead if names are duplicated, or omit both to use the default project. Name lookup requires permission to list projects in the team.

Set `settings.region` to an App Platform region such as `nyc` and `settings.instance_size_slug` to an available instance plan. The default `settings.component_type` is `service`; use `worker` for non-HTTP processing without service routing or a health endpoint. Configure runtime values in `settings.environment` only if they are nonsecret. Use `DIGITALOCEAN_TOKEN` or caller-injected credentials.

The supported image forms are `registry.digitalocean.com/<registry>/<repository>@sha256:…`, `ghcr.io/<owner>/<repository>@sha256:…`, and `docker.io/<owner>/<repository>@sha256:…`. Blueprint publishes to DOCR; the artifact must be in the registry connected to App Platform in the target account. Public external registries can be used by callers that supply their own prebuilt artifact; private external-registry credentials, mutable tags, and source builds are not wired. See the [App Platform container guide](https://docs.digitalocean.com/products/app-platform/how-to/deploy-from-container-images/) and [Terraform app resource](https://docs.digitalocean.com/reference/terraform/reference/resources/app/).

DigitalOcean Functions, API gateway policies, and device testing are unsupported.

## Standalone Terragrunt

Blueprint consumers should not scaffold a second deployment. To generate a separate Terragrunt unit in an existing platform hierarchy, run:

```sh
terragrunt scaffold 'github.com/cloudopsworks/terraform-module-digitalocean-app-platform-deploy?ref=<approved-release>'
```
