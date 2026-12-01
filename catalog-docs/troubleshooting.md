---
title: 'Troubleshooting'
description: 'Diagnose endpoint, credential, policy, timeout, and response-budget failures.'
sidebar_position: 8
---

## Save & test cannot reach the provider

Check the endpoint from the Grafana server or container. Container `localhost` is the container, not the host. Verify the provider is running, its model is available, and routing and firewall rules allow the connection. Use the endpoint shape in [Provider details](providers.md).

## Credentials or models are rejected

Check the correct secure field, provider permissions, default model, and exact allow-list membership. An empty model allow-list permits only the default. Reset and replace an invalid stored credential, then save again. A model name does not establish access or image support.

## Image requests fail

Enable vision explicitly and approve the exact model in both normal and vision policy. Check count, decoded size, dimensions, and payload limits in [Image policy](images.md). A successful model-list request or text response does not prove vision capability.

## Requests time out or have no visible answer

Check the panel cap and administrator output ceiling. Reasoning may consume the output budget before the final answer. Use an appropriate bounded budget for the provider. Align request deadlines and check shorter proxy or provider timeouts. Reduce input size when necessary.

## Rate or concurrency limits are reached

Reduce automatic-analysis frequency and simultaneous requests. Wait for active requests to finish before retrying. Provider quotas and billing limits are separate from the gateway's per-instance limits.

## Copilot asks the user to sign in or never completes

The Direct Line preview does not implement end-user token exchange or enterprise SSO. Use only an approved agent/channel configuration; do not disable authentication to work around the limitation. Replies must correlate with the sent activity and include the documented completion signal. **Save & test** alone does not prove a conversation can complete.

If these checks do not resolve the problem, [report an issue](https://github.com/digitalrcs/grafana-intelligence-gateway-datasource/issues) with Grafana and plugin versions, browser details, and a sanitized reproducer. Omit credentials, customer records, and sensitive dashboard content.
