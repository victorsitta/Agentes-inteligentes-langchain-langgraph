# Agentes e grafo

[Wiki](Home.md) · Anterior: [Como usar](01-como-usar.md) · Próxima: [Ferramentas](03-ferramentas.md)

No LangGraph, cada etapa é um **nó**, as ligações são **arestas**, e todos leem e escrevem no mesmo **estado**.

## O estado

| Campo | Quem preenche |
| --- | --- |
| `user_query` | A pessoa |
| `web_answer` | Agente web |
| `scientific_answer` | Agente científico |
| `final_answer` | Consolidador |
| `next` | Supervisor: quem vem a seguir |

## Os nós

| Nó | O que faz |
| --- | --- |
| `supervisor` | Procura o primeiro campo vazio e escolhe quem o preenche |
| `agente_web` | Agente ReAct com a busca da Tavily |
| `agente_cientifico` | Agente ReAct com a busca do arXiv |
| `agente_consolidador` | Uma chamada ao Gemini com as duas respostas |

ReAct é o ciclo em que o modelo pensa, usa uma ferramenta, lê o resultado e decide se já pode responder.

## Sequência fixa e supervisor

```mermaid
flowchart LR
  subgraph Fixa
    a[web] --> b[científico] --> c[consolidador]
  end
  subgraph Supervisor
    s{supervisor} <--> d[web]
    s <--> e[científico]
    s <--> f[consolidador]
  end
```

Hoje as duas percorrem o mesmo caminho: web, artigos, síntese. O que muda é a forma. Com o supervisor, a escolha fica em um lugar só, e dá para pular uma busca, repetir um passo ou incluir um agente sem religar o grafo inteiro.

Se um agente devolver texto vazio, o supervisor o chama de novo, até o limite de passos do LangGraph.

## Incluir um agente

1. Crie o campo dele em `AgentState`.
2. Escreva a função que recebe o estado e devolve esse campo.
3. Registre com `add_node` e ligue de volta ao supervisor com `add_edge`.
4. Acrescente a regra em `supervisor` e o nome no tipo de retorno de `roteador`.
5. Use o novo campo no texto do consolidador e inclua-o vazio em `app.py`.
