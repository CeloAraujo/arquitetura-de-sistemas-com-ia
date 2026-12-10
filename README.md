# Arquitetura de Sistemas com IA

Material de estudo e protótipos da pós-graduação, organizado por **Marcelo Araujo**.

## Estrutura

| Pasta | Exemplos |
| --- | --- |
| `fundamentos-ai-first/` | Decisões de arquitetura |
| `single-agent/` | Agentes, ReAct e demonstrações |
| `multi-agent/` | Orquestração e fila de mensagens |
| `padroes-ai-especificos/` | Gateway, RAG e aprovação humana |
| `arquitetura-enterprise/` | Avaliação, guardrails e seleção de modelos |

Os PDFs e canvases são material de estudo. Os arquivos `.js` e `.py` são protótipos executáveis.

## Como executar

Requisitos: Node.js 20+, Python 3.10+ e [Ollama](https://ollama.com/) para os exemplos locais. Confira no script escolhido quais modelos ele usa. Vários usam `gemma4:e2b`; alguns também precisam de `nomic-embed-text` e `gemma4`.

```powershell
ollama pull gemma4:e2b
cd single-agent
npm ci
node agent-components-demo.js
```

Para Python, execute o arquivo equivalente, por exemplo `python single-agent/agent_components_demo.py`. Os scripts que usam APIs pagas exigem credenciais próprias. Execute `npm ci` em cada pasta que contém `package.json` antes de rodar seus exemplos Node.js.

## Autoria

Organização e documentação deste repositório: **Marcelo Araujo**. TrialForge/Vitalis Pharma é um caso fictício de demonstração.
