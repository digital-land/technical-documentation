---
title: Add an endpoint to specific environments
---

Use this when you want to try an endpoint in the development or staging environment before it reaches production, for example to check it collects and processes correctly, or to fix its configuration first.

Each collection's `collection/<collection>/endpoint.csv` in the [config repo](https://github.com/digital-land/config) has an `environment` column. It decides which environments collect the endpoint:

| `environment` | Collected in |
| --- | --- |
| blank | development, staging and production |
| `production` | development, staging and production |
| `staging` | development and staging |
| `development` | development only |

Blank is the default, so existing endpoints are collected everywhere. Any other value fails the config tests.

The value can only narrow where a dataset is built, not widen it. If the dataset itself isn't built in an environment (see `pipeline/dataset-config.csv` in [adding a dataset](../Add-a-new-dataset-and-collection)), its endpoints aren't collected there whatever this column says.

> **NOTE!**
> The development and staging sites, APIs, Datasette and files are publicly accessible. "Development only" stops data reaching production, but it does not keep it private.

## How it works

Every weekday evening the [config evening pipeline](../../../Tutorials/Monitoring-Data-Quality/Config-Evening-Pipeline) uploads the config repo to each environment. Before each upload it removes, from that environment's copy only, the endpoints not enabled there and the `source.csv` rows that point at them. Each environment's nightly collection only sees the endpoints it is allowed to collect. The files in the config repo are not changed.

## Add an endpoint to development only

1. **Add the endpoint in a config pull request**, following [add an endpoint](../Add-an-endpoint).

   Don't use Manage for this. Manage's changes are merged and uploaded to every environment by the same evening pipeline run, so there is no chance to set `environment` before production collects the endpoint.

2. **Set the value.** In `collection/<collection>/endpoint.csv`, find the new endpoint's row and put `development` (or `staging`) in the last column, `environment`. For example:


   ```
   endpoint,endpoint-url,parameters,plugin,entry-date,start-date,end-date,environment
   1a2b3c...,https://example.gov.uk/data.csv,,,2026-12-15,,,development
   ```

   Leave the endpoint's `source.csv` row and any lookups as `make add-data` created them. They are filtered with the endpoint.

3. **Merge the pull request.** The next weekday evening pipeline uploads it, and the endpoint is collected in development that night.

4. **Check it reached the right environments.** In that night's Config Evening Pipeline run (Actions tab of the config repo), the "Remove endpoints not enabled in …" step should report removed rows for your collection in the staging and production jobs, and none in the development job, e.g. `production: removed 1 rows from <collection>/endpoint.csv`. The next morning, check the data on the [development site](https://www.development.planning.data.gov.uk/) or [development Datasette](https://datasette.development.planning.data.gov.uk/).

## Promote the endpoint

When the data looks right, change `environment` to `staging`, or to blank (or `production`) for every environment, in a config pull request. After the next weekday evening pipeline, the newly enabled environments collect it that night.

## Stop collecting an endpoint

Once an endpoint has been collected in an environment, **never narrow its `environment` and never delete its rows** to remove it. That environment still lists its resources, and with the endpoint's source rows gone the whole collection's processing fails there from the next night.

To stop collecting it, end-date the endpoint and its source as in [retiring an endpoint](../../Retiring/Retire-endpoints). To remove its data as well, retire its resources as in [retiring a resource](../../Retiring/Retire-resources).

This applies to a development trial too: end-date it rather than deleting it, even if it never went beyond development.

## Things to know

- Manage reads the config repo itself, so it sees development-only endpoints as existing. If Manage says an endpoint already exists and you expected it to be new, check its `environment`. A source added to it through Manage is only collected where the endpoint is.
- Setting `environment` is a by-hand edit. Manage can't set it yet.