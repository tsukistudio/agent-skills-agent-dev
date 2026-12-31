# OpenTelemetry API Tracing — AWS, Console, Delivery, and Troubleshooting

Detail for `shared/opentelemetry.md`. Read that file first for whether to use API tracing and for content modes and limits. The Admin API destination steps, backend table, and manage/test/update/delete commands are in `opentelemetry-api-destinations.md` ("step 1" to "step 4" below refer to that file). Open this file for Claude Platform on AWS differences, adding a destination in the Console, checking that spans arrive, connecting API spans to your own traces, identifying end users, delivery and health, or API troubleshooting.

## On Claude Platform on AWS

An organization on Claude Platform on AWS manages destinations through Amazon's gateway, with the user's AWS credentials and SigV4 signing (`shared/claude-platform-on-aws.md`). Admin API keys and `ant auth login` don't work there, so skip "1. Get an admin credential" in `opentelemetry-api-destinations.md` and the admin sign-out in "Check that spans arrive" below. `ant` signs with AWS credentials there (`shared/anthropic-cli.md` -> Install and auth): run the commands of steps 2 to 4 in `opentelemetry-api-destinations.md` **without `--profile admin`**, with `AWS_REGION` and `ANTHROPIC_AWS_WORKSPACE_ID` set. The confirmation in step 3 of `opentelemetry-api-destinations.md` stays the same. The following differ:

- **Credentials.** `ant` finds a profile, SSO session or role through the AWS default credential chain (`AWS_PROFILE` names a profile), so never export or print the `AWS_*` keys for it. Check the credentials with `aws sts get-caller-identity`, and check with `ant auth status` that AWS is the active credential. When the user confirms a change, show the AWS account that `aws sts get-caller-identity` prints in place of the organization. Start every command as the create request below does, in place of the shorter `env -u` prefix: a leftover `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_PROFILE`, federation variable or Google Cloud variable would win over the AWS settings, a leftover `ANTHROPIC_AWS_API_KEY` would replace the credentials you just checked, and a leftover `ANTHROPIC_AWS_BASE_URL` would send the signed requests, with the backend's key, to another host. Recommend a role or SSO session whose policy grants only the actions under **Permissions** over long-term IAM user keys.

  ```bash
  test -s ~/.honeycomb-key &&
  body=$(jq -n --rawfile key ~/.honeycomb-key '{headers: {"x-honeycomb-team": ($key | rtrimstr("\n") | sub("^@"; "\\@"))}}') &&
  env -u ANTHROPIC_API_KEY -u ANTHROPIC_AUTH_TOKEN -u ANTHROPIC_PROFILE -u ANTHROPIC_AWS_API_KEY -u ANTHROPIC_AWS_BASE_URL \
    -u ANTHROPIC_FEDERATION_RULE_ID -u ANTHROPIC_ORGANIZATION_ID -u ANTHROPIC_SERVICE_ACCOUNT_ID -u ANTHROPIC_IDENTITY_TOKEN -u ANTHROPIC_IDENTITY_TOKEN_FILE \
    -u ANTHROPIC_GOOGLE_CLOUD_PROJECT -u ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID -u ANTHROPIC_GOOGLE_CLOUD_LOCATION \
    AWS_REGION=<region> ANTHROPIC_AWS_WORKSPACE_ID=<workspace id> \
    ant beta:organization:telemetry-destinations create \
      --display-name Honeycomb \
      --endpoint-url https://api.honeycomb.io \
      --traces '{content_mode: metadata_only, max_content_bytes: 50000}' \
      --workspaces '{type: all}' <<<"$body"
  ```

- **Permissions.** For requests through the gateway, the customer's IAM policy decides who can manage destinations, not the Console role. The actions, each with the `aws-external-anthropic:` prefix, are `CreateAccountTelemetryDestination`, `GetAccountTelemetryDestination`, `ListAccountTelemetryDestinations`, `UpdateAccountTelemetryDestination`, `DeleteAccountTelemetryDestination`, `TestAccountTelemetryDestination`, `ListAccountTelemetryDestinationWorkspaces` and `ListWorkspaces` (to look up workspace IDs) on `"Resource": "*"`, and `AddTelemetryDestinationWorkspace` and `RemoveTelemetryDestinationWorkspace` on a workspace's ARN (`arn:aws:aws-external-anthropic:<region>:<account id>:workspace/<workspace id>`). Create and update can send every workspace's spans, in every Region, to any endpoint, so tell the user to grant them only to principals trusted with all of it.
- **Workspaces.** A request sees only the workspaces of the caller's AWS account in the Region it calls; others answer `404`. So name a workspace in `workspace_ids`, or add or remove it, with `AWS_REGION` set to its own Region. `{"type": "all"}` covers every workspace in every Region. Workspaces the caller can't see stay on the list when an update sets `workspace_ids` and keeps the `type`. A change of `type` drops them, which can start or stop sending their spans, so say so when the user confirms.
- **One workspace.** To add or remove one, pass its ID twice, as `--aws-workspace-id` before the command name and as `--workspace-id` after it: `ant` sends the first as the `anthropic-workspace-id` header, and a header that differs from the ID in the path answers `400`. For a destination with `exclude`, add and remove answer `403`, so change its list with an update.

## Add a destination in the Console

For a user who prefers the Console: Console -> organization settings -> OpenTelemetry (`https://platform.claude.com/settings/opentelemetry`) -> **Add destination**. A listed **Provider** fills in the endpoint, headers and **Maximum content size** from the user's details, such as an API key; **Custom** takes the endpoint URL and headers as the Admin API does. To edit a destination, click it while the page's **Workspace** filter shows **All**. To disable, enable or delete it, open its **More actions** menu under the same filter. **Test** is in that menu under any filter. For the other fields of the form, fetch the API tracing page in `shared/live-sources.md` -> OpenTelemetry.

## Check that spans arrive

1. Test the destination ("4. Manage destinations" in `opentelemetry-api-destinations.md`, or **Test** in the Console's **More actions** menu). If the test fails, fix the cause first.
2. Send a Messages API request in a covered workspace - from the Console playground, from the application, or by starting a Managed Agents session there.
3. Within about a minute, list the destinations. A healthy destination has `state.type` `enabled` and a `last_success_at` later than any `last_error_at` in its delivery health ("4. Manage destinations" in `opentelemetry-api-destinations.md`, List). If neither is set yet, wait a minute and list again; if the error is later, see API troubleshooting. In the Console, the destination's **Delivery** column shows **Healthy**.
4. In the backend, filter on `service.name` = `claude-platform` and find step 2's request. The `anthropic.test` span matches the filter too, but it doesn't show that the workspace is covered.
5. Once the setup is done, offer to sign out the admin login if you used one, so no `org:admin` login stays on the machine. If the user agrees, run `env -u ANTHROPIC_BASE_URL ant auth logout --profile admin`; if Claude Code's sandbox refuses it, ask the user to type it after `!` or in their own terminal. They can also delete the backend's key file: the API keeps the header values. Only a change of the endpoint's host needs them sent again.

## Connect API spans to your own traces

By default the API's spans are in their own traces. The API reads the trace context of each request from the W3C **`traceparent`** header; with it, the API span becomes a child of the caller's span. **If the header's sampled flag is off, the API emits no span for the request or anything under it.**

**With the Anthropic SDK:** set up SDK tracing and call the SDK from inside one of your own spans. Your span then contains the SDK span, which contains the API span. Send all of them to the same backend so it can show one trace. The SDK writes `traceparent` with the application's propagator, and the sampled flag follows the application's sampler. If the application uses another propagator (B3, for example), also add the W3C trace context propagator.

Code for each language: `{lang}/claude-api/opentelemetry.md` -> Connect API spans to your own traces.

**Without the SDK (raw HTTP or another client):** inject the active span's trace context into the request headers with the OpenTelemetry SDK's W3C trace context propagator. The call for each language is in `{lang}/claude-api/opentelemetry.md` -> Connect API spans to your own traces. From a shell, send `traceparent: 00-<trace-id>-<span-id>-01` with the active span's IDs (the `01` is the sampled flag).

## Identify end users

To record which of the application's end users made a request, send a `user.id` entry in the W3C `baggage` header (`baggage: user.id=<id>`). The API then sets `user.id` on that request's API span and the API spans under it, unless the organization has a HIPAA or FERPA data-handling restriction with Anthropic. A Managed Agents turn's span doesn't have it if the turn's messages don't all share one `user.id`. Use an opaque ID, such as a database key, never an email address: the API drops a `user.id` that contains one. With the Anthropic SDK, make the call inside an OpenTelemetry baggage context that holds the entry. If the application's propagator doesn't write baggage, also register the W3C baggage propagator. OpenTelemetry registers no propagator by default in Go, in TypeScript with `TracerProvider` from `@opentelemetry/sdk-trace`, and in Java or PHP when you build it in code. With `ant`, set `ANTHROPIC_CUSTOM_HEADERS="baggage: user.id=<id>"`. For each language's code, fetch the SDK tracing page in `shared/live-sources.md` -> OpenTelemetry and read its "Identify your end users" section.

## Delivery and health

- **Duplicates.** A destination can receive the same span more than once; dedupe by trace ID plus span ID.
- **Best effort.** A span can be lost before delivery and is not resent. Exported spans are **not** a complete record of API usage - for per-key usage (spotting a leaked key, billing), use the usage reports in `shared/admin-api.md` -> Usage and Cost Analytics, which also count requests that have no spans. Their analytics endpoints can lag up to 24 hours, so for a same-day per-key read on a Console organization, use the legacy `usage_report/messages` described there.

Delivery health can be up to a minute late. Its `last_error` describes the last failed delivery. The API **disables** a destination when the endpoint sends a `3xx` redirect (`state.reason.type` `redirect`) or when all deliveries fail for 24 hours (`sustained_failure`, or `invalid_address` when the hostname has no public IP address). `caller` means someone disabled it. After a disable by the API, fix the cause and check it with a test ("4. Manage destinations" in `opentelemetry-api-destinations.md`). Once you enable it again, export resumes within about a minute. In the Console, the **Delivery** column shows **Healthy**, **Failing**, **No data** or **Disabled** (hover for the error or the reason).

For retries, delivery timeouts, gzip handling, and the limits on selected workspaces, headers and URL length, fetch the API tracing page in `shared/live-sources.md` -> OpenTelemetry.

## API troubleshooting

| Problem | Check |
|---|---|
| No API spans | An **enabled** destination must cover the workspace the request runs in. After a destination starts covering a workspace, spans can take up to a minute. Also check the caller is not sending `traceparent` with the sampled flag off |
| Delivery is failing | Read `last_error` in the destination's delivery health, or hover over **Failing** in the Console. `401` / `403` - wrong authentication header. `404` - wrong path in `endpoint_url` or `traces.endpoint_url`. Invalid address - the hostname doesn't exist or resolves only to non-public addresses. DNS failure - the DNS lookup failed. TLS failure - certificate or protocol problem. Timeout - the endpoint answered too slowly (timeouts on the API tracing page). Connection failure - the API could not connect on port 443 |
| Destination is disabled | Read `state.reason.type`, or hover over **Disabled** in the Console; see the disable reasons above |
| No prompts or responses although the destination is set to Full content, or `403` when setting `content` | The organization may have a HIPAA or FERPA data-handling restriction with Anthropic |
| No span for an OpenAI-compatible request | The Span reference page (`shared/live-sources.md` -> OpenTelemetry) says whether `POST /v1/chat/completions` requests get a span. Requests to `POST /v1/messages` and the Sessions API get one |
