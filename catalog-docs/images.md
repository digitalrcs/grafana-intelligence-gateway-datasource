---
title: 'Image policy'
description: 'Approve vision models and enforce image request limits.'
sidebar_position: 4
---

Under **Image analysis policy**, enable **Enable image analysis** and fill **Allowed vision models** with exact model IDs already approved under **Allowed models**. An empty image-model list is not permitted when image analysis is enabled. Verify vision support with the provider; model names and successful text requests do not establish image support. For Grafana LLM, approve `base` or `large` only when the corresponding configured model supports images.

The backend enforces PNG/JPEG only, at most 8 images, at most 4 MiB decoded bytes per image and 12 MiB total, 4096 pixels per side, 16,000,000 pixels per image and 32,000,000 pixels total. Both the incoming JSON and rebuilt provider JSON are limited to 18 MiB. Text-only requests and the serialized text portion of image requests retain their 1 MiB cap. These are ceilings, not promises of provider acceptance; a provider may enforce smaller limits. Dashboard screenshots may reveal visible data, labels, or annotations, so use the companion panel's preview before explicitly sending them.

The `/capabilities` resource exposes the effective vision policy and these limits to the panel without contacting the provider. Changing the administrator policy takes effect server-side even if a browser has an older preview.

The panel can send query data only, images only, or both. **Include query data with images** controls whether serialized query rows accompany attachments; it does not disable the configured prompt or ordinary dashboard context. Refer to [Panel integration](panel-integration.md) for exact controls and the separate metric-query versus AI-connection selectors.
