<div align="center">
  <img src="./ecu-soft-banner.png" alt="ECU SOFT: AI, cloud and automotive engineering" width="100%">
  <h1>ECU SOFT</h1>
  <p>AI and cloud software built for practical engineering work.</p>
  <p><a href="https://www.ecusoftai.com/">Official website</a> · <a href="https://www.ecusoftai.com/guide.html">MCP connection guide</a> · <a href="https://ecusoftai.com/">Open ECU SOFT Cloud</a> · <a href="https://www.ecusoftai.com/ar/">العربية</a></p>
</div>

[![M8ven Score](https://m8ven.ai/badge/mcp/ecusoftai-ecusoftai-fzku6j?v=65c849893ba7cf3a67507e10056b2abe)](https://m8ven.ai/mcp/ecusoftai-ecusoftai-fzku6j?s=readme)

## ECU SOFT MCP

**Connect a compatible AI client to authorized engineering tools in ECU SOFT Cloud.**

MCP (Model Context Protocol) lets compatible AI clients discover and use the tools available to an authorized ECU SOFT Cloud account. Review each tool's inputs and results before relying on them in engineering work.

1. Sign in to [ECU SOFT Cloud](https://ecusoftai.com/).
2. Follow the [MCP connection guide](https://www.ecusoftai.com/guide.html) to connect your client.
3. Check tool requirements, account permissions and usage before your first run.

[Explore the ECU SOFT MCP distribution and documentation hub](https://github.com/infoecusoft-create/ECU-SOFT-AGENT-PLUGINS) · [See what Cloud offers](https://www.ecusoftai.com/cloud.html)

**[▶ Watch the ECU SOFT MCP video on Facebook](https://www.facebook.com/share/v/1VPRzYk7hF/)**

### Try your first MCP request

After connecting your client with the [MCP guide](https://www.ecusoftai.com/guide.html), paste this prompt:

```text
Use the ECU SOFT Cloud MCP catalog to list the tool categories available to my project.
Show the category names only. Do not execute any operation or upload any files.
```

**Illustrative response:** “Available categories: ECU Tuning & Firmware.” Your catalog may differ depending on your project and access. This check reads the catalog only; it does not run an engineering tool.

If the catalog is unavailable, check your client connection and project permissions before trying again.

### Tested example: Subnet inspection

After connecting ECU SOFT Cloud MCP, ask your client to run **Network Tools → Network Diagnostics → Subnet inspection**. This read-only calculation uses an address reserved for documentation ([RFC 5737](https://www.rfc-editor.org/info/rfc5737/)); it does not probe a network or need a file.

```text
Use ECU SOFT Cloud MCP to run Subnet inspection for 192.0.2.0/28.
Return the netmask, broadcast address, usable range and count.
Do not run any other operation.
```

**Result from an actual ECU SOFT Cloud MCP run** (selected fields):

| Field | Result |
| --- | --- |
| Netmask | `255.255.255.240` |
| Broadcast address | `192.0.2.15` |
| Usable address range | `192.0.2.1` to `192.0.2.14` |
| Usable addresses | `14` |
| Write performed | `false` |

Running the calculation requires access to the tool and may use Cloud credits.

## Official projects

| Project | Status | Start here |
| --- | --- | --- |
| ECU SOFT Cloud | Live | [Open Cloud](https://ecusoftai.com/) · [Platform overview](https://www.ecusoftai.com/cloud.html) |
| ECU SOFT MCP | Available to authorized accounts | [Tools and documentation](https://github.com/infoecusoft-create/ECU-SOFT-AGENT-PLUGINS) · [Connection guide](https://www.ecusoftai.com/guide.html) |
| Watcher | In development | [Product preview](https://www.ecusoftai.com/watcher.html) · [GitHub repository](https://github.com/infoecusoft-create/Watcher) |
| Automotive engineering software | Portfolio | [Explore the software](https://www.ecusoftai.com/software.html) |

### Watcher development preview

[![Official Watcher workspace preview](./watcher-workspace.webp)](https://www.ecusoftai.com/watcher.html)

_Watcher is in development. The image is a product preview, not a release announcement._

## About ECU SOFT

Founded in Giza, Egypt, in 2025 by Eng. Ahmed El-Sakhawy and Dr. Sayed Mostafa. ECU SOFT develops AI systems, cloud tools and automotive engineering software, with an emphasis on documented integrations and user control.

[Company information](https://www.ecusoftai.com/company.html) · [Contact ECU SOFT](https://www.ecusoftai.com/contact.html)

## Technical support

[Contact technical support](https://www.ecusoftai.com/contact.html) for setup or integration help. Include your client name, the step that failed and any error text with credentials, identifiers and customer data removed.
