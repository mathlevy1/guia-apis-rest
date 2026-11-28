# Guia APIs REST — Segundo Cérebro

## 1. Tema e objetivo

**Tema:** APIs REST.

**Objetivo:**

Compreender os fundamentos e o funcionamento das APIs REST, explorando os métodos HTTP, endpoints, requisições, respostas e formatos de dados, para aprender a consumir APIs utilizando Python e entender como diferentes aplicações se comunicam.

**Público-alvo:** estudantes iniciantes em programação.

**Aplicação prática:** consumir APIs existentes utilizando Python.

---

## 2. Fontes utilizadas e critérios de confiabilidade

Foram selecionadas fontes relacionadas aos fundamentos de APIs REST, protocolo HTTP, autenticação, segurança, tratamento de erros e consumo de APIs utilizando Python.

A seleção das fontes considera os seguintes critérios:

- **Credibilidade:** identificação do autor ou da instituição responsável pelo conteúdo.
- **Precisão técnica:** informações corretas e fundamentadas.
- **Atualidade:** conteúdo atualizado ou cujas informações continuam tecnicamente válidas.
- **Clareza didática:** explicações compreensíveis para estudantes iniciantes.
- **Relevância:** relação direta com o objetivo do projeto.
- **Aplicabilidade:** presença de exemplos, demonstrações ou exercícios práticos.

### Relação das fontes

| Fonte | Assunto abordado | Por que foi selecionada |
|---|---|---|
| [Inserir nome e link] | APIs REST | [Justificar] |
| [Inserir nome e link] | Protocolo HTTP | [Justificar] |
| [Inserir nome e link] | Python e Requests | [Justificar] |
| [Inserir nome e link] | Autenticação e segurança | [Justificar] |
| [Inserir nome e link] | Tratamento de erros | [Justificar] |

*Observação: preencher esta tabela com os títulos e links reais das fontes adicionadas ao NotebookLM.*

---

## 3. Diretriz de comportamento do notebook

O notebook recebeu a seguinte diretriz:

> Você é um assistente especializado em APIs REST e integração de sistemas, com foco no ensino para estudantes iniciantes em programação.
>
> Seu objetivo é ajudar o estudante a compreender os fundamentos das APIs REST e aprender, de forma progressiva, a consumir APIs existentes utilizando Python.
>
> **Uso das fontes:**
> - Utilize prioritariamente as fontes adicionadas a este notebook.
> - Apresente citações ou referências que permitam identificar de onde cada informação foi retirada.
> - Não invente informações, exemplos ou referências.
> - Quando as fontes disponíveis não forem suficientes, informe claramente essa limitação.
> - Quando houver divergência entre fontes, apresente as diferentes explicações e suas origens.
>
> **Forma de ensinar:**
> - Explique os conceitos em linguagem simples.
> - Apresente os termos técnicos e seus significados.
> - Organize o aprendizado do básico ao avançado.
> - Utilize exemplos práticos.
> - Explique os conceitos passo a passo.
>
> **Conteúdo técnico:**
> - Fundamentos de APIs e APIs REST.
> - Comunicação entre cliente e servidor.
> - Métodos HTTP.
> - Endpoints, parâmetros e cabeçalhos.
> - Requisições e respostas HTTP.
> - Códigos de status HTTP.
> - Formato JSON.
> - Autenticação e chaves de API.
> - Consumo de APIs utilizando Python e Requests.
> - Tratamento de erros.
>
> **Exemplos com Python:**
> - Apresente exemplos simples.
> - Explique cada parte do código.
> - Demonstre requisições e interpretação das respostas.
> - Proponha exercícios práticos quando possível.
>
> **Postura:**
> Seja didático, objetivo e paciente. Incentive o raciocínio e a compreensão dos conceitos, em vez de apenas fornecer respostas prontas.

---

## 4. Testes realizados no notebook

Foram elaboradas oito perguntas para verificar a capacidade do notebook de explicar conceitos, apresentar exemplos práticos e utilizar as fontes selecionadas.

### Perguntas realizadas

1. O que é uma API REST e qual é sua função na comunicação entre diferentes aplicações?

2. Explique a diferença entre os métodos GET, POST, PUT, PATCH e DELETE. Apresente um exemplo de utilização para cada um.

3. Como posso consumir uma API REST utilizando Python e a biblioteca Requests? Apresente um exemplo simples e explique cada linha do código.

4. Quais são os erros mais comuns ao consumir uma API REST utilizando Python e como posso identificá-los e tratá-los?

### Resultados dos testes

Para cada pergunta, registrar:

- **Resposta obtida:** resumo do que o notebook respondeu.
- **Fontes utilizadas:** documentos citados pelo notebook.
- **Avaliação:** se a resposta foi clara, correta e fundamentada.

| Pergunta | Resposta obtida | Fontes utilizadas |
|---|---|---|
| 1 | Explicou o conceito de API REST e sua função na comunicação entre cliente e servidor utilizando princípios como stateless e recursos via HTTP. | **#91 Tutorial Consumindo API Gratuita com Python** — Papel da API na comunicação com servidores e uso da biblioteca `requests` em Python.
**Aprenda APIs em 10 Minutos: Guia Rápido com Exemplos Práticos para Iniciantes** — Conceito de API, analogia do restaurante e consumo de endpoints.
**Aprenda de vez o que é uma API com esse exemplo simples em Python** — Requisições, respostas, códigos de status HTTP e manipulação de JSON com Python.
**Arquitetura Cliente-servidor | O que é, Como Funciona e Exemplo** — Papéis de clientes e servidores na comunicação web.
**Arquitetura Protocolar HTTP: Métodos, Endpoints, Semântica de Requisições e Estruturação de Respostas** — Conceitos do modelo REST e restrições arquiteturais de Roy Fielding.
**HTTP Desvendado: Como o Navegador e o Servidor se Comunicam** — Protocolo HTTP como padrão de comunicação cliente-servidor.
**O QUE É UMA API? | ENTENDA DE FORMA SIMPLES** — Analogia do restaurante/garçom, respostas JSON e códigos de status.
**O que é API? O que é REST? O que é RESTful? Uma introdução para iniciantes em programação** — Interfaces de programação, verbos HTTP, rotas/endpoints e padronização REST.
**REST Architectural Constraints** — Princípios da arquitetura REST e comunicação *stateless*. |

| 2 | Diferenciou os cinco métodos HTTP e apresentou exemplos práticos de uso para cada operação. | **Aprenda APIs em 10 Minutos: Guia Rápido com Exemplos Práticos para Iniciantes** — Papel dos métodos `GET`, `POST`, `PUT` e `PATCH` no consumo de APIs REST.
**Arquitetura Protocolar HTTP: Métodos, Endpoints, Semântica de Requisições e Estruturação de Respostas** — Propriedades de segurança, idempotência e semântica (RFC 9110 e RFC 5789) para métodos HTTP.
**Common Operations - developer.siemens.com** — Operações comuns em APIs REST (`GET`, `POST`, `PUT`, `PATCH` e `DELETE`).
**Desvendando Requisições HTTP: Métodos, Parâmetros, Body e Status Codes para Devs** — Diferença entre `PUT` e `PATCH`, parâmetros de rota e busca, e corpo da requisição.
**HTTP support in .NET - Microsoft Learn** — Idempotência, segurança e capacidade de cache dos métodos HTTP.
**HTTPX vs Requests vs AIOHTTP / How to Use Python Requests Retry Effectively** — Métodos de requisição na biblioteca `requests` em Python.
**Métodos de requisição HTTP - HTTP | MDN** — Definição e padronização dos métodos HTTP na MDN.
**O que é API? O que é REST? O que é RESTful? / O QUE É UMA API?** — Verbos HTTP e padronização REST para iniciantes.
**RFC 9110 - HTTP Semantics** — Especificação oficial IETF sobre métodos HTTP, idempotência e segurança. |

| 3 | Apresentou um exemplo em Python utilizando a biblioteca requests e a API JSONPlaceholder, com explicação do código. | **#91 Tutorial Consumindo API Gratuita com Python** — Instalação com `pip`, `requests.get()`, `status_code`, `.json()` e leitura de dicionários.
**Aprenda APIs em 10 Minutos: Guia Rápido com Exemplos Práticos para Iniciantes** — Conceitos iniciais de consumo de API e resposta HTTP.
**Aprenda de vez o que é uma API com esse exemplo simples em Python** — Requisições, verificação de status `200` e conversão de JSON.
**HTTPX vs AIOHTTP vs Requests: Which to Choose?** & **HTTPX vs Requests vs AIOHTTP: Best Python HTTP Client in 2026** — Filosofia da biblioteca e comparativo de clientes HTTP em Python. |

| 4 | Listou os erros mais frequentes no consumo de APIs com Python e mostrou como identificá-los e tratá-los no código. | **#91 Tutorial Consumindo API Gratuita com Python** & **Aprenda APIs em 10 Minutos** — Leitura de `resposta.status_code`, condicionais e tratamento de erros.
**Aprenda de vez o que é uma API com esse exemplo simples em Python** — Códigos `401`, `404` e `500`, leitura com `.text`/`.content` e conversão com `.json()`.
**Arquitetura Protocolar HTTP**, **Charge your APIs (RFC 9457)**, **Padronização de Respostas de Erro em APIs com RFC-9457** & **Padrão de Erros (RFC 9457)** — Especificação RFC 9457 (*Problem Details*) e campos `type`, `title`, `status`, `detail` e `instance`.
**Arquitetura, Concorrência e Padrões de Resiliência no Consumo de APIs com Python**, **HTTPX vs. Requests vs. AIOHTTP**, **How to Use Python Requests Retry Effectively** & **Python Requests Retry** — Exceções do `requests`, `timeout`, `raise_for_status()` e *retries* com `HTTPAdapter` e `Retry`.
**Códigos de status de respostas HTTP MDN**, **Desvendando Requisições HTTP** & **RFC 9110 - HTTP Semantics** — Classificação e semântica de erros `4xx` e `5xx`. |

---

## 5. Materiais complementares

Além das respostas às perguntas, foram utilizados os recursos do NotebookLM para organizar e apresentar o conhecimento.

- **Mapa mental:** [Visualizar mapa mental (PNG)](Material/NotebookLM_Mind_Map.png)  [Parte 2](Material/NotebookLM_Mind_Map(1).png)  [Parte 3](Material/NotebookLM_Mind_Map(2).png)  [Parte 4](Material/NotebookLM_Mind_Map(3).png)  [Parte 5](Material/NotebookLM_Mind_Map(4).png)  — visão geral dos conceitos relacionados às APIs REST.
- **Apresentação de slides:** [Acessar pasta Material](Material/APIs_REST_com_Python.pdf).

---

## 6. Notebook compartilhado

**Link de acesso:** https://notebook.google.com/notebook/6796aa07-d0d3-4243-a6ef-b1e7a09c5434

---

## 7. Considerações finais

O projeto teve como finalidade construir um segundo cérebro sobre APIs REST, reunindo fontes de estudo, organizando conceitos e utilizando inteligência artificial para facilitar a compreensão do assunto.

A proposta também buscou aproximar a teoria da prática por meio de exemplos de consumo de APIs utilizando Python, contribuindo para o aprendizado de estudantes iniciantes em programação.
