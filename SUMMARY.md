# Table of contents

* [Introduction](introduction.md)

## Get started

* [Quick start](get-started/quick-start.md)
* [Your first pipeline](get-started/first-pipeline.md)

## Concepts

* [Pipelines](concepts/pipelines.md)
* [Steps, store and senders](concepts/stages.md)
* [Units and state](concepts/units-and-state.md)
* [Systems](concepts/systems.md)
* [Errors](concepts/errors.md)

## Guides

* [Webhooks](guides/webhooks.md)
* [A queue consumers poll](guides/pull-queue.md)
* [Writing your own source](guides/own-source.md)
* [Chaining pipelines with bridges](guides/bridges.md)
* [Reading files from storage](guides/reading-files/README.md)
  * [Sending files to Interbox](guides/reading-files/sending-files.md)
  * [SFTP](guides/reading-files/sftp.md)
  * [Local and mounted folders](guides/reading-files/local-folder.md)
  * [Amazon S3](guides/reading-files/amazon-s3.md)
  * [Google Cloud Storage](guides/reading-files/google-cloud-storage.md)
  * [Azure Blob Storage](guides/reading-files/azure-blob-storage.md)
* [Env and config](guides/env-and-config.md)
* [Integration guidelines](guides/integration-guidelines.md)

## Deploy

* [System requirements](deploy/requirements.md)
* [Deployment](deploy/deployment.md)
* [The workspace](deploy/workspace.md)
* [PostgreSQL backups](deploy/postgres-backups.md)
* [Databricks Lakebase](deploy/lakebase.md)
* [Testing locally with k3d](deploy/local-k3d.md)

## Secure

* [Securing dashboard access](secure/dashboard-access.md)
* [Sign-in provider examples](secure/sign-in-providers.md)
* [Private ingress and TLS](secure/private-ingress.md)
* [Network access](secure/network.md)
* [Supply chain security](secure/supply-chain.md)

## Operate

* [The dashboard](operate/dashboard.md)
* [Operating pipelines](operate/operating.md)
* [Monitoring pipelines](operate/monitoring.md)
* [Admin scripts](operate/admin-scripts.md)
* [Troubleshooting](operate/troubleshooting.md)

## Upgrade

* [Release notes](release-notes.md)
* [Updating the engine](upgrade/updating.md)
* [Updating a workspace from the template](upgrade/workspace-template.md)
* [Upgrading from 1.x](upgrade/from-1x.md)

## Reference

* [CLI](reference/cli.md)
* [Environment variables](reference/environment-variables.md)
* [@health-samurai/interbox](reference/index.md)
* [Steps and batches](reference/steps.md)
* [Step context](reference/step-context.md)
* [Built-in sources, steps and senders](reference/built-in-stages.md)
* [/core](reference/core.md)
* [/builtins](reference/builtins.md)
* [1.x API](reference/legacy-1x.md)
* [/files](reference/files.md)
* [/hl7v2](reference/hl7v2.md)
* [/fhir](reference/fhir.md)
