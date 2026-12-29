# Como usar

[Wiki](Home.md) · Próxima: [Agentes e grafo](02-agentes-e-grafo.md)

## Chaves

| Variável no `.env` | De onde vem | Precisa? |
| --- | --- | --- |
| `GEMINI_API_KEY` | [Google AI Studio](https://aistudio.google.com/apikey) | Sim |
| `TAVILY_API_KEY` | [tavily.com](https://tavily.com) | Sim |
| `GOOGLE_API_KEY` | | Não: o código a preenche com a `GEMINI_API_KEY` |

O `.env` está no `.gitignore`. Nunca coloque chave no código.

## A interface

1. Rode `python app.py` e abra `http://localhost:7860`.
2. Escreva a pergunta ou clique em um exemplo.
3. Clique em **Submit**. A resposta aparece à direita quando os três agentes terminam.

**Clear** limpa os campos. **Flag** é um botão padrão do Gradio que salva a pergunta e a resposta em uma pasta local.

## Problemas comuns

| O que aparece | O que fazer |
| --- | --- |
| `TypeError: str expected, not NoneType` | Falta a `GEMINI_API_KEY`. Confira se o arquivo se chama `.env` e está na raiz |
| `ModuleNotFoundError: No module named 'tools'` | Rode da raiz com `python -m agents.supervisor`, não com `python agents/supervisor.py` |
| Erro de chave ou de limite | Confira a chave e a cota no painel do Gemini ou da Tavily |
| Demora | É esperado: são duas buscas e várias chamadas ao modelo, em sequência |

Confira as fontes antes de usar uma resposta: o modelo pode resumir errado.
