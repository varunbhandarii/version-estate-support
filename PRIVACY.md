# Version Estate privacy notice

Updated December 12, 2026

Version Estate is a Codegeist prototype for Jira Cloud and Jira Service Management. Use it on a test site with synthetic customer, installation, and advisory data.

## What the app uses

- To show sample exposure and deliver test advisories, Version Estate uses Jira work items and releases, JSM requests and organization memberships, and sample installation names and versions. If a site admin runs the Assets or Teamwork Graph probes, the app also uses the corresponding sandbox objects and connector records.
- To check who can view or acknowledge a test advisory, the app uses the signed-in Atlassian account identifier, organization membership, and request access. It stores a hash of the account identifier with the request key and acknowledgement time to avoid duplicating acknowledgements. An acknowledgement creates a public comment on the Jira Service Management request. The comment includes a shortened hash that the app uses to reconcile retries.
- Probe logs may contain Atlassian account and Jira record identifiers, access-check results, and error details. Authorized app operators can view logs where the site shares them with the developer. Atlassian makes Forge app logs available for the past 30 days. [Forge app logs](https://developer.atlassian.com/platform/forge/view-app-logs/)

## Where the data goes

The shared prototype runs on Atlassian Forge. App configuration and acknowledgement records are kept in Forge-hosted storage. Requests, comments, and Assets objects created by the probes are stored in the site's Atlassian products. Teamwork Graph records are written to Atlassian when the connector is enabled. Jira Service Management may send its usual notifications to the synthetic test contacts.

Site administrators control connected Rovo tools. An administrator who enables and uses the optional MCP tool with an external client shares the tool input and synthetic result with that client. The shared prototype does not use the paid Forge LLM probe.

## Removal and support

Site administrators can uninstall the app from Atlassian Administration and remove test requests, comments, and other fixtures directly in Jira. Separate Jira records may remain after the app is uninstalled. Atlassian retains Forge-hosted storage for 28 days after uninstallation for eligible recovery requests. [Forge storage lifecycle](https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/)

Use the [Version Estate support page](https://github.com/varunbhandarii/version-estate-support/issues) for questions. That page is public. Leave out account identifiers, Jira links, and other private information. For an account-specific data request, ask your Jira site administrator to coordinate with the app operator.
