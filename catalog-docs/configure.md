---
title: 'Configure a connection'
description: 'Set a provider endpoint, approved models, secure credentials, and server-side limits.'
sidebar_position: 2
---

## Create and test the connection

1. In **Connections > Data sources**, add **Intelligence Gateway Secure AI**.
2. Choose the **Provider** and its **Base URL**. The endpoint must be reachable from the Grafana server or container, not only your browser.
3. Enter the exact **Default model** and the models that dashboard authors may use in **Allowed models**. For Copilot Studio, these controls are **Default agent alias** and **Allowed agent aliases**.
4. Enter the required secret in **API key**, **Bearer token**, or **Direct Line secret**, as appropriate for the provider.
5. Set request limits and select **Save & test**.
6. Follow [Panel integration](panel-integration.md) or use the [query editor](query-editor.md).

**Save & test** checks provider access. It does not run an assessment or prove image understanding. A supplied mock connection returns a fixed receipt, not inference; configure a separate real provider for actual analysis.

## Connection settings

| Setting               | Default                     | Purpose                                                                                                 |
| --------------------- | --------------------------- | ------------------------------------------------------------------------------------------------------- |
| Provider              | OpenAI                      | Selects OpenAI, LM Studio, Open WebUI, Grafana LLM, Copilot Studio, or Custom.                          |
| Base URL              | `https://api.openai.com/v1` | Sets the administrator-controlled destination. Queries cannot override it.                              |
| Default model         | `gpt-4.1-mini`              | Fills an omitted request model. Select a model available to your provider account.                      |
| Allowed models        | `gpt-4.1-mini`              | Permits exact model IDs. An empty list permits only the default. Include the default when using a list. |
| Allow insecure HTTP   | Off                         | Permits non-TLS connections only after an explicit administrator decision.                              |
| Timeout (seconds)     | `300`                       | Bounds a provider request from 1 to 600 seconds.                                                        |
| Maximum output tokens | `256000`                    | Sets a ceiling from 1 to 1048576. The lower request cap wins.                                           |
| Enable image analysis | Off                         | Allows images only for approved vision models.                                                          |
| Allowed vision models | Empty                       | Restricts image requests to exact IDs already allowed by model policy.                                  |

Defaults are starting configuration values, not promises of model access or supported token capacity. Refer to [Provider details](providers.md) and [Image policy](images.md).

## Credential storage

Grafana stores secrets in encrypted `secureJsonData`, not dashboard JSON. After saving, the editor shows configured/reset state rather than the stored value. Reset the relevant field to replace it, then save again. For compatible providers, **Bearer token** takes precedence over **API key**. Grafana LLM specifically uses a service-account bearer token; Copilot Studio specifically uses a Direct Line secret.

Use HTTPS. An HTTP exception can expose prompts, replies, and credentials in transit; it does not bypass HTTPS certificate validation. Restrict who can edit and query the data source according to your organization's policy.

## Budgets and deadlines

For Chat Completions, the backend uses the lower panel/query token cap and administrator ceiling. If the panel omits its cap, the administrator ceiling still applies. Hidden reasoning can consume the budget before a visible answer appears. The panel's soft answer-length target does not reserve tokens.

Align panel, data source, proxy, and provider deadlines. Increasing one does not override a shorter upstream timeout. Copilot Studio controls generation policy in the published agent. Responses are buffered; streaming and OAuth client-credentials exchange are not supported.
