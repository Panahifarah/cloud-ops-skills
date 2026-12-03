---
name: cloud-ops-logging
description: Manage a cloud provider's log routing through MCP - log storage spaces and retention, routing rules (sinks) with filter queries, forwarders to external destinations. Follows the cloud-ops rules; provider details in providers/.
---
# Cloud ops: logging

Follow the `cloud-ops` skill. Then read `providers/<provider>.md` here.

- Model the flow before changing it: which sources match which routing rule, and where each rule sends logs (stored space or external forwarder).
- Read the provider's filter-query reference before writing a rule; test a narrow filter first.
- Lowering retention deletes older logs: state the date from which data is lost.
- Deleting a space or forwarder breaks the rules that point to it: list the rules first and handle them.
- Forwarder destinations hold credentials: take them from a secret store; never echo them back.
- Logs can contain personal data: route to external destinations only with the user's explicit intent.
