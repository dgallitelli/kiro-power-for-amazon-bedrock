# Kiro Power for Amazon Bedrock

A [Kiro Power](https://kiro.dev/docs/powers/) for building generative AI applications on Amazon Bedrock. Covers model invocation via Converse API, cross-region inference (CRIS), agents, knowledge bases (RAG), guardrails, model customization, prompt management, and flows.

Integrates with the [Bedrock KB Retrieval MCP Server](https://github.com/awslabs/mcp/tree/main/src/bedrock-kb-retrieval-mcp-server) and [Bedrock Custom Model Import MCP Server](https://github.com/awslabs/mcp/tree/main/src/aws-bedrock-custom-model-import-mcp-server).

## What's Included

| Steering File | Topic |
|---|---|
| `model-catalog.md` | Model IDs, CRIS inference profiles, provider reference, embedding models |
| `converse-api.md` | Converse API, streaming, tool use, multimodal, prompt caching, reasoning |
| `agents.md` | Bedrock Agents — action groups, Lambda, return control, code interpreter |
| `knowledge-bases.md` | Knowledge Bases (RAG) — vector stores, data sources, chunking, querying |
| `guardrails.md` | Guardrails — content filters, PII, topic denial, grounding checks |
| `model-customization.md` | Fine-tuning, reinforcement fine-tuning, distillation, custom model import |
| `prompts-and-flows.md` | Prompt Management (versions, variables) and Flows (multi-step workflows) |

## MCP Tools

| Tool | Server | Description |
|---|---|---|
| `ListKnowledgeBases` | bedrock-kb-retrieval | List available knowledge bases and data sources |
| `QueryKnowledgeBases` | bedrock-kb-retrieval | Search a knowledge base with optional reranking |
| `create_model_import_job` | bedrock-custom-model-import | Import a custom model into Bedrock |
| `list_model_import_jobs` | bedrock-custom-model-import | List existing import jobs |
| `get_model_import_job` | bedrock-custom-model-import | Get import job details |
| `list_imported_models` | bedrock-custom-model-import | List imported models |
| `get_imported_model` | bedrock-custom-model-import | Get imported model details |
| `delete_imported_model` | bedrock-custom-model-import | Delete an imported model |

## Installation

### From Local Directory

1. Clone this repository:
   ```bash
   git clone https://github.com/dgallitelli/kiro-power-for-amazon-bedrock.git
   ```

2. In Kiro, open the Powers panel -> "Add Custom Power" -> "Local Directory"

3. Paste the absolute path to the cloned repo and click "Add"

### From GitHub URL

1. In Kiro, open the Powers panel -> "Add Custom Power" -> "Git Repository"

2. Paste:
   ```
   https://github.com/dgallitelli/kiro-power-for-amazon-bedrock
   ```

3. Click "Add"

## Requirements

- [Kiro IDE](https://kiro.dev)
- [`uv`](https://docs.astral.sh/uv/getting-started/installation/) (for MCP servers)
- AWS CLI configured with credentials
- Model access enabled in Bedrock console

## License

Apache-2.0
