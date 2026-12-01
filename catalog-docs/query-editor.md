---
title: 'Query editor'
description: 'Send a supplied prompt to the configured model and inspect the returned answer frame.'
sidebar_position: 5
---

## Write a prompt query

Select **Intelligence Gateway Secure AI** as a query data source when you want to submit a prompt directly. This is different from selecting it as the companion panel's AI connection.

| Field            | Default               | Purpose                                                                      |
| ---------------- | --------------------- | ---------------------------------------------------------------------------- |
| System prompt    | Empty                 | Provides role and response instructions.                                     |
| User prompt      | Empty                 | Supplies the required question and evidence. Blank prompts are filtered out. |
| Model override   | Administrator default | Requests another exact model permitted by the administrator.                 |
| Temperature      | `0.2`                 | Requests a sampling value from 0 to 2 for providers that support it.         |
| Output token cap | Administrator ceiling | Limits output within the server-side ceiling.                                |

Leaving an edited field triggers the query editor's run callback. Grafana refreshes can run the query again, which can incur provider usage. Do not place credentials in either prompt.

## Example: analyze supplied values

Enter this synthetic **User prompt**:

```text
Requests were 120, 150, and 90 in three consecutive five-minute windows.
Describe the changes. Distinguish observations from possible causes.
```

Run the query with an approved model. The response is an **AI assessment** frame containing one string field named `answer`. Use a table or another suitable visualization to inspect it. The answer is model-generated, not a fixed expected result.

## Query boundaries

The editor does not collect other panels' data, attach images, or fetch historical measurements. Supply prompt evidence explicitly, or use the [companion panel](panel-integration.md) to serialize its query results. Prompt variables are described in [Template variables](template-variables.md). No plugin-specific alerting or annotation workflow is provided.
