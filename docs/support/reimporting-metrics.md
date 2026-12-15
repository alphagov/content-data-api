# Requests to re-import Content Data metrics

Occasionally a member of GOV.UK’s Insights team will ask for data to be manually imported.

There's a [rake task][rake_task] (`etl:rerun_main_list`) designed for this 
purpose. It takes a list of dates and should be run in the **production** env via a 
Kubernetes [Job Request][job_request].

To re-import a single date:

bash:

```
govuk-cli jobrequest create deployment/content-data-api --follow -- \
  rake etl:rerun_main_list[2026-08-03]
```

zsh:

```
govuk-cli jobrequest create deployment/content-data-api --follow -- \
  'rake etl:rerun_main_list[2026-08-03]'
```

This outputs something like:

```
INFO  Job request created
┌─────────────────┬──────────────────────────────────────┐
│ Name            │ jr-content-data-api-1652359885       │
│ Command         │ rake etl:rerun_main_list[2026-08-03] │
│ Source Workload │ deployment/content-data-api          │
└─────────────────┴──────────────────────────────────────┘
Get your request reviewed by a colleague:
I need a job request reviewing in production: 
  govuk-cli jobrequest review -n apps jr-content-data-api-1652359885
```

To re-import a set of dates:

bash:

```
govuk-cli jobrequest create deployment/content-data-api --follow -- \
  rake etl:rerun_main_list[2026-01-31,2026-08-03,2026-09-05]
```

zsh:

```
govuk-cli jobrequest create deployment/content-data-api --follow -- \
  'rake etl:rerun_main_list[2026-01-31,2026-08-03,2026-09-05]'
```

## Monitoring task progress

To view the output of the job, you can include the `--follow` flag when reviewing
and accepting the job request, e.g.

```
govuk-cli jobrequest review jr-content-data-api-1652359885 --follow
```

or you can find the pod for your job request:

```
kubectl -n apps get pods | grep jr-content-data-api-1652359885
```

and then tail the pod's logs:

```
kubectl -n apps logs -f jr-content-data-api-1652359885-g7jzf
```

You'll be able to monitor the progress of the import job, which takes around
50 mins to produce output describing the import for a single day:

- main process (metrics, ga_views_navigation, ga, ga_search, feedex)
- monthly and search aggregations

You should see log output including messages similar to:

```
Running Etl::Main process for 2026-04-17

Process: 'main' started at 2026-04-21 14:52:06
Process: 'metrics' started at 2026-04-21 14:52:06
Process: 'metrics' : about to get the Dimensions::Date
Process: 'metrics' : got the Dimensions::Date
Process: 'metrics' : processing 5000 items in batch 0
...
Process: 'ga_views_navigation' started at 2026-04-21 15:07:05
Process: 'ga' : Processing 10000 events in batch 1
Process: 'ga_search' ended at 2026-04-21 15:16:13, duration: less than a minute
Process: 'feedex' ended at 2026-04-21 15:16:15, duration: less than 5 seconds
Process: 'main' ended at 2026-04-21 15:16:15, duration: 24 minutes

finished running Etl::Main for 2026-04-17

Running monthly and search aggregations for 2026-04-30

Process: 'aggregations_monthly' ended at 2026-04-21 15:19:31, duration: 3 minutes
Process: 'search_last_thirty_days' ended at 2026-04-21 15:27:40, duration: 8 minutes
Process: 'search_last_three_months' ended at 2026-04-21 15:42:26, duration: 9 minutes
Process: 'search_last_six_months' ended at 2026-04-21 15:52:02, duration: 10 minutes
Process: 'search_last_twelve_months' ended at 2026-04-21 16:03:01, duration: 11 minutes
```


## Verifying import in BigQuery

You can check if the data you expect to have been imported is available in 
[BigQuery](https://console.cloud.google.com/bigquery?project=govuk-content-data&ws=!1m0) 
by running a query:

```
SELECT the_date, cleaned_page_location
FROM `govuk-content-data.ga4.GA4 dataform`
WHERE the_date = "2024-10-29"
LIMIT 5
```

[rake_task]:
https://github.com/alphagov/content-data-api/blob/main/lib/tasks/etl.rake#L83-L94

[Job_request]:
https://docs.publishing.service.gov.uk/kubernetes/job-requests/user-guide/#creating-a-jobrequest