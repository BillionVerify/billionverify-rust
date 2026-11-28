# Changelog

## Unreleased

- New `list_file_jobs(ListFileJobsOptions)` for `GET /v1/verify/file`: one page of file jobs, newest first, as `FileJobPage` with `FileJobListItem` items, `has_more` and `next_cursor`.
- `get_file_job_status` accepts a timeout of 0-90 seconds (was 0-300). The server returns as soon as the job is completed, completed_with_warning, failed, cancelled or paused, with the same full status.
- `FileJobStatus` gains `file_name`.
- `create_webhook` documents the `domain_search.completed` and `domain_search.batch_completed` events.

## 1.0.1

- Webhook verification: the timestamp window no longer overflows on extreme timestamps (checked arithmetic), negative timestamps are rejected, and an empty secret never verifies.
- Network error messages no longer carry the request URL, so pre-signed download signatures stay out of logs.

## 1.0.0

- First release.
- Async client covering every BillionVerify API operation: single and batch verification, disposable check (POST and GET), file verification (upload, status with long polling, results download, resume), credits, webhooks, domain search, batch domain search and health check.
- Typed errors with automatic retries on 429, 500, 502 and 503.
- Webhook signature verification over `{timestamp}.{raw_body}` with a replay window.
