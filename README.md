<div align="center">

# Agentes de pesquisa com LangGraph

**Uma pergunta, duas buscas, uma resposta só.**

Um agente procura na web, outro procura artigos científicos,<br>
e um terceiro junta tudo em um texto.

[Wiki](docs/wiki/Home.md) · [Como funciona](#como-funciona) · [Rodar no computador](#rodar-no-computador)

![Python](https://img.shields.io/badge/Python-1c3c3c?logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1c3c3c?logo=langgraph&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1c3c3c?logo=langchain&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_2.5_Flash-1c3c3c?logo=googlegemini&logoColor=white)
![Tavily](https://img.shields.io/badge/Tavily-1c3c3c)
![arXiv](https://img.shields.io/badge/arXiv-1c3c3c?logo=arxiv&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-1c3c3c?logo=gradio&logoColor=white)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/imagens/interface-escuro.webp">
  <img src="docs/imagens/interface.webp" width="860" alt="Interface em Gradio com uma pergunta de exemplo preenchida">
</picture>

<sub>A interface, com uma das perguntas de exemplo. Projeto de estudo feito no Alura Tech Builder.</sub>

</div>

## O problema

Uma boa pesquisa pede fontes diferentes: a web para o que é recente, artigos para o que foi estudado a fundo. Um modelo sozinho não consulta nenhuma das duas. Aqui cada fonte tem um agente, e o LangGraph organiza a ordem do trabalho.

## Como funciona

```mermaid
flowchart TD
  I([Pergunta]) --> S{Supervisor}
  S -->|falta a web| W[Agente web<br>Tavily]
  S -->|faltam os artigos| C[Agente científico<br>arXiv]
  S -->|falta juntar| K[Consolidador<br>Gemini]
  W --> S
  C --> S
  K --> S
  S -->|tudo pronto| F([Resposta final])
```

O supervisor olha o que já está preenchido e chama o próximo. Essa escolha é uma regra em Python, não uma decisão do modelo: o caminho é previsível e não gasta chamada de IA.

## Três versões, da mais simples à mais completa

| Versão | Arquivo | Quem escolhe o caminho |
| --- | --- | --- |
| Agente único | `agents/single_agent.py` | O Gemini, que decide qual busca usar |
| Sequência fixa | `agents/multi_agent.py` | O grafo: web, depois artigos, depois síntese |
| Supervisor | `agents/supervisor.py` | Uma regra que confere o que falta. É a versão da interface |

## Rodar no computador

Precisa do Python 3.10 ou mais novo, de uma chave do [Gemini](https://aistudio.google.com/apikey) e de uma da [Tavily](https://tavily.com). O arXiv não pede chave.

```bash
git clone https://github.com/victorsitta/Agentes-inteligentes-langchain-langgraph.git
cd Agentes-inteligentes-langchain-langgraph
python -m venv venv
venv\Scripts\activate          # Linux e macOS: source venv/bin/activate
pip install -r requirements.txt
copy .env.example .env         # Linux e macOS: cp .env.example .env
python app.py
```

Preencha as chaves no `.env` antes do último comando. A interface abre em `http://localhost:7860`.

| Comando | O que faz |
| --- | --- |
| `python app.py` | Abre a interface |
| `python -m agents.supervisor` | Roda o supervisor no terminal |
| `python -m agents.multi_agent` | Roda a sequência fixa |
| `python -m agents.single_agent` | Roda o agente único |
| `python tools/tavily_tool.py` | Testa só a busca na web |
| `python tools/arxiv_tool.py` | Testa só a busca de artigos |

## Documentação

| Página | O que tem |
| --- | --- |
| [Como usar](docs/wiki/01-como-usar.md) | A interface, as chaves e os problemas comuns |
| [Agentes e grafo](docs/wiki/02-agentes-e-grafo.md) | O estado, os nós e a diferença entre as versões |
| [Ferramentas](docs/wiki/03-ferramentas.md) | As duas buscas e como criar outra |
| [Estudos e aprendizados](docs/wiki/04-estudos-e-aprendizados.md) | O caminho até aqui e o que mudaria |

## Pastas

```
app.py       interface em Gradio
agents/      as três versões
tools/       busca na web e busca no arXiv
estudos/     versões feitas durante o aprendizado
docs/        wiki e imagens
```

## Em que pé está

- **Pronto:** as três versões, as duas ferramentas e a interface.
- **É um estudo:** sem demonstração no ar, sem usuários e sem testes automatizados.
- **Limites:** as buscas rodam uma depois da outra, cada pergunta começa do zero e o supervisor sempre passa pelas duas fontes.

---

Projeto de João Victor Sitta no Alura Tech Builder.
