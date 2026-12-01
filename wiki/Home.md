# Intelligence Gateway Secure AI data source

> **The included demo does not run AI.** **DEMO ONLY - Mock AI (no inference)** returns a fixed delivery receipt, not an assessment of data or images. First verify that credential-free path; then [add a separate real provider](Installation-and-Quick-Start#phase-2-real-assessment-with-your-own-provider) with your own reachable model and required credential. No cloud credentials or hosted AI access are included.

This backend data source is the secure provider boundary for the [Grafana Intelligence Gateway panel](https://github.com/digitalrcs/grafana-intelligence-gateway). Grafana encrypts provider credentials in `secureJsonData`; only the Go backend decrypts them and adds them to outbound provider requests. Dashboard JSON and browser code receive neither the stored value nor provider error bodies.

Designed specifically for the Intelligence Gateway dashboard experience, the data source supplies model access rather than the metrics being analyzed. Install the two plugins side by side, then select a configured instance in the panel's **AI provider** options. The panel's **Queries** connection remains your metric/table source or Grafana's Dashboard data source.

The 1.1.0 companion pair supports **data-only**, **images-only**, and **combined data and image** assessments. Capture a rendered dashboard or selected panels, or upload PNG/JPEG images, then review previews before explicitly sending them. Administrators enable image support and approve each vision model separately. Available provider profiles are OpenAI, LM Studio, Open WebUI, Grafana LLM, Copilot Studio (bounded Direct Line preview), and Custom. Copilot Studio enterprise SSO is not implemented or certified by this preview.

![Companion panel assessment using the secure AI connection with synthetic data](https://raw.githubusercontent.com/digitalrcs/grafana-intelligence-gateway-datasource/main/src/img/intelligence-gateway-assessment.png)

The screenshot shows the companion panel's output, not a visualization supplied by this data source. Read the [catalog overview](https://github.com/digitalrcs/grafana-intelligence-gateway-datasource/blob/main/src/README.md) for capabilities, setup, and limitations.

## Start here

- [Worked example: traffic assessment and real-provider evidence](https://github.com/digitalrcs/grafana-intelligence-gateway/wiki/Reviewer-Walkthrough)
- [Installation and Quick Start](Installation-and-Quick-Start)
- [Configuration](Configuration)
- [Security and Secrets](Security-and-Secrets)
- [Panel Integration](Panel-Integration)
- [Testing and Review](Testing-and-Review)
- [Release 1.1.0](Release-1.1.0)
- [Grafana Catalog Readiness](Grafana-Catalog-Readiness)
- [Troubleshooting](Troubleshooting)

Plugin ID: `digitalrcs-intelligencegateway-datasource`  
Minimum Grafana version: `11.6.0`

## Versioned documentation

The [multi-page user guide](https://github.com/digitalrcs/grafana-intelligence-gateway-datasource/tree/docs/multi-page-documentation/catalog-docs) covers setup, supported workflows, options, and troubleshooting. These development-branch pages will ship with the next release that includes the documentation integration.

The Grafana catalog Documentation tab requires a new plugin release containing these pages and Grafana approval; a GitHub documentation update alone does not update the catalog.
