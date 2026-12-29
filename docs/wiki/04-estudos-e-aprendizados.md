# Estudos e aprendizados

[Wiki](Home.md) · Anterior: [Ferramentas](03-ferramentas.md)

A pasta `estudos/` guarda as versões feitas durante o aprendizado:

| Arquivo | O que testava |
| --- | --- |
| `main.py` | Primeiro agente, com Gemini e busca na web |
| `TavilyBusca.py` | A busca na web sozinha |
| `arxiv_tool.py` | A busca de artigos sozinha |
| `agente_react.py` | Um agente com as duas ferramentas |
| `usando_varios_agentes.py` | A sequência fixa |
| `supervisor.py` | O supervisor |
| `Vizualizacao.py` | A interface |

Elas ficam como registro. Para usar o projeto, prefira `app.py`, `agents/` e `tools/`.

## Um problema resolvido

A ferramenta pronta do `langchain-community` para o arXiv falhava:

```
AttributeError: 'Search' object has no attribute 'results'
```

Ela não acompanhou uma mudança do pacote `arxiv`. A saída foi usar o pacote direto, com `Client().results(search)`, e criar a ferramenta com `@tool`.

## O que melhorar

- Rodar as duas buscas ao mesmo tempo.
- Deixar o modelo pular uma fonte que não ajuda na pergunta.
- Mostrar na tela em que etapa a pesquisa está.
- Juntar o código repetido entre `multi_agent.py` e `supervisor.py`.
- Fixar as versões no `requirements.txt` e criar testes.
