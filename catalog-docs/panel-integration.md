---
title: 'Panel integration'
description: 'Connect the AI provider separately from the Grafana measurements being analyzed.'
sidebar_position: 7
---

The two selectors have different purposes:

| Selector in the Intelligence Gateway panel | Purpose                                                    |
| ------------------------------------------ | ---------------------------------------------------------- |
| **Queries > Dashboard > Source panel**     | Supplies existing measurement results from another panel.  |
| **1. Connect AI > Secure AI data source**  | Chooses the configured AI connection and its model policy. |

Configure the secure instance in the same Grafana organization as the dashboard. Select it in the panel, load an approved model, configure the question, and select **Analyze**.

For the public panel's image workflow, add PNG/JPEG files, review the previews, choose **Use images**, then **Analyze images**. Images-only analysis does not require query results; turn off **Include query data with images**. The public panel does not capture dashboard or selected-panel images.

The data source transports only the evidence supplied by its caller. It does not fetch every pictured panel's raw values. Refer to the [public panel documentation](https://github.com/digitalrcs/grafana-intelligence-gateway/tree/main/catalog-docs) for presets, baseline comparisons, and follow-ups.
