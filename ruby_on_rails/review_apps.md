# Review Apps

A review app is a short-lived copy of your `develop` app that runs the code of a feature branch.
Use it to smoke-test a pull request or to show a feature sketch to the customer before it is merged.

> [!WARNING]
> You must have already set up [Deploio](create_application_server_deploio.md) and
> [the CI/CD](configure_ci.md) with a `develop` app.

## How it works

Two Semaphore promotions, `review-app-deploy` and `review-app-purge`, appear as buttons on every branch workflow.
They don't run automatically: click them on the workflow of the branch you want to review.

* **Deploy** copies the `develop` app, its Postgres database (restored from the latest backup),
  its key-value store and its bucket into new resources named `review-app-<project hash>-<branch hash>`.
  The app then follows the branch.
* **Purge** deletes all resources of the branch's review app again.

A scheduled Semaphore task purges the review apps of merged or deleted branches,
and those older than 14 days, every day.

Both pipelines post to the project's Slack notifications channel: the review app URL (with its basic auth credentials)
and the pull request when it is ready, and a second message once it is purged.
The scheduled task posts the same message for every review app it purges.

## Setup

```sh
renuo review-app:setup-semaphoreci \
  --project renuo-[project-name] \
  --origin-pattern develop \
  --slack-channel '#project-[project-name]-notifications'
```

The command writes `.semaphore/review-app-deploy.yml`, `.semaphore/review-app-purge.yml` and
`.semaphore/review-app-purge-stale.yml` and prints the remaining steps. The templates are maintained in the
[renuo-cli repository](https://github.com/renuo/renuo-cli/tree/main/lib/renuo/cli/templates/semaphore).

1. Create a service account restricted to the Deploio project: `nctl create asa review-apps --project renuo-[project-name]`
1. Create a [Slack incoming webhook](https://api.slack.com/messaging/webhooks) for `#project-[project-name]-notifications`
1. Store both as the Semaphore project secret `review-apps` with the `sem create secret` command the setup printed.
   It assumes that the Semaphore project is named like the Deploio project: pass your Semaphore project name to `-p`.
1. The deploy pipeline also reads the `bundle-github` secret to link the pull request in Slack.
1. Add the two promotions printed by the command to `.semaphore/semaphore.yml`, without `auto_promote`
1. Schedule a Semaphore task (Project settings > Tasks) running `review-app-purge-stale.yml` on the default branch,
   e.g. daily with the cron expression `0 17 * * *`
1. Enable "Automatically delete head branches" in the GitHub repository settings,
   so the review apps of merged branches become stale

## Environment variables

With `--origin-pattern develop`, the review app takes over all environment variables of the `develop` app,
secrets included: the generated deploy pipeline passes `--keep-envs=build,sensitive-build,runtime,sensitive-runtime`.
Only `DATABASE_URL`, `REDIS_URL` and the bucket credentials are replaced by those of its own new resources.
Treat review apps like staging and override what must differ in the deploy pipeline,
where the template leaves a gap for it between deploying and starting the app.

Any other origin (e.g. `main`) could be production, so the review app gets none of its variables
and you have to set them all in that gap.

Check at least:

* **Bucket**: the new bucket's credentials are always set as `DEPLOIO_S3_BUCKET`, `DEPLOIO_S3_ENDPOINT`,
  `DEPLOIO_S3_ACCESS_KEY` and `DEPLOIO_S3_SECRET_KEY`. If your `config/storage.yml` reads other names and you
  keep `develop`'s variables, the review app writes into `develop`'s bucket. Map them in the pipeline.
  A kept `DEPLOIO_S3_BUCKET_HOST` still points to `develop`'s bucket: override or unset it.
* **Database**: only a Postgres database whose name contains `develop` is copied, and only if it has a backup.
  Otherwise a kept `DATABASE_URL` still points to `develop`'s database and the review app migrates it.
* **Host and mails**: set `APP_HOST` and allow the review app's domain (e.g. `RAILS_ALLOWED_DOMAINS`,
  as the template's comment shows), and decide whether it may send real emails,
  since it runs on a copy of `develop`'s data.
* **Monitoring**: set `APPSIGNAL_APP_ENV=review`.

Never set `RAILS_MASTER_KEY` on the review app: it would expose all Rails credentials to unreviewed branch code.

## Check it

1. Push a branch and click `review-app-deploy` on its workflow
1. The job log lists the copied database and bucket, not `none`
1. The Slack message arrives and the app opens
1. Click `review-app-purge` and check that `nctl get all -p renuo-[project-name]` lists none of its resources anymore
1. Run the scheduled task once by hand: it keeps every review app whose branch exists and that is younger than 14 days
