# Ferramentas

[Wiki](Home.md) · Anterior: [Agentes e grafo](02-agentes-e-grafo.md) · Próxima: [Estudos e aprendizados](04-estudos-e-aprendizados.md)

| Ferramenta | Arquivo | Chave | Resultado |
| --- | --- | --- | --- |
| `busca_web` | `tools/tavily_tool.py` | `TAVILY_API_KEY` | 2 páginas, com título, endereço e conteúdo |
| `busca_arxiv` | `tools/arxiv_tool.py` | nenhuma | 3 artigos, com título, até 3 autores, 500 caracteres do resumo e link |

O arXiv tem quase tudo em inglês. O agente pode traduzir a busca, mas perguntar com os termos em inglês costuma ajudar.

## Criar outra

```python
from langchain_core.tools import tool

@tool
def busca_exemplo(query: str) -> str:
    """Explique aqui quando usar esta ferramenta."""
    return "resultado"
```

O texto entre aspas importa: é por ele que o modelo decide quando chamar a ferramenta. Depois, exporte a função em `tools/__init__.py` e passe-a na lista `tools` do agente.
