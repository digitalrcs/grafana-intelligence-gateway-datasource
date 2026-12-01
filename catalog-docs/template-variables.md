---
title: 'Template variables'
description: 'Substitute Grafana dashboard variables in system and user prompts.'
sidebar_position: 6
---

The query data source applies Grafana template replacement to **System prompt** and **User prompt**. It does not interpolate **Model override**, provider URLs, or credentials.

## Use an existing dashboard variable

If your dashboard has a variable named `service`, you can write:

```text
For service $service, summarize only the measurements supplied in this prompt.
```

The variable value supplies text, not the service's measurements. Include evidence yourself or use the companion panel's query-data workflow. Review variable contents before sending them to a provider.

## Distinguish the panel template

The Intelligence Gateway panel separately supports placeholders such as `{{data}}` and `{{skills}}`. The data source's query editor does not implement those panel placeholders or offer a model-list variable query editor. Refer to [Query editor](query-editor.md) and [Panel integration](panel-integration.md).
