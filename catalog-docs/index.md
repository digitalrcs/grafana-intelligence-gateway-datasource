---
title: 'Secure AI documentation'
description: 'Configure the server-side AI connection used by Intelligence Gateway panels.'
sidebar_position: 1
---

Choose the task you need after the data source is available in your Grafana organization:

- [Configure a connection](configure.md): set the provider, credentials, models, and request limits.
- [Provider details](providers.md): check endpoint formats and provider-specific behavior.
- [Query editor](query-editor.md): submit a supplied prompt and return an answer frame.
- [Template variables](template-variables.md): substitute dashboard variables into prompts.
- [Image policy](images.md): approve vision models and understand payload limits.
- [Panel integration](panel-integration.md): separate the measurement query from the AI connection.
- [Troubleshooting](troubleshooting.md): diagnose connection and request failures.

The data source requires Grafana 11.6 or later. It is an AI connection, not a metric source or a service that automatically collects dashboard measurements. The optional Grafana LLM app has a higher version requirement.
