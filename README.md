# Guia APIs REST — Segundo Cérebro

## 1. Tema e objetivo

**Tema:** APIs REST.

**Objetivo:**

Compreender os fundamentos e o funcionamento das APIs REST, explorando os métodos HTTP, endpoints, requisições, respostas e formatos de dados, para aprender a consumir APIs utilizando Python e entender como diferentes aplicações se comunicam.

**Público-alvo:** estudantes iniciantes em programação.

**Aplicação prática:** consumir APIs existentes utilizando Python.

---

## ## 2. Fontes utilizadas e critérios de confiabilidade

O projeto utiliza 48 fontes de pesquisa, organizadas em oito categorias temáticas. As fontes foram selecionadas considerando sua relevância para o estudo de APIs REST e o aprendizado de consumo de APIs utilizando Python.

### 2.1. Critérios de seleção

Para avaliar a qualidade das fontes, foram considerados seis critérios:

- **Credibilidade:** identificação do autor, instituição ou organização responsável.
- **Precisão técnica:** consistência e fundamentação das informações apresentadas.
- **Atualidade:** conteúdo atualizado ou conceitos que continuam tecnicamente válidos.
- **Clareza didática:** facilidade de compreensão para estudantes iniciantes.
- **Relevância:** relação direta com os objetivos do projeto.
- **Aplicabilidade:** presença de exemplos, demonstrações ou exercícios práticos.

### 2.2. Principais referências

Algumas fontes receberam destaque por sua autoridade técnica, acadêmica ou institucional.

| Fonte | Instituição ou origem | Motivo da confiança |
|---|---|---|
| Fielding Dissertation: Chapter 5 — Representational State Transfer (REST) | Trabalho acadêmico de Roy Fielding | Referência acadêmica fundamental para compreender os princípios arquiteturais do REST. |
| RFC 9110 — HTTP Semantics | IETF | Especificação técnica que documenta a semântica do protocolo HTTP. |
| RFC 9457 — Problem Details for HTTP APIs | IETF | Especificação técnica sobre a padronização de respostas de erro em APIs HTTP. |
| HTTP e Métodos de requisição HTTP | MDN Web Docs | Documentação técnica de referência para compreender o protocolo e seus métodos. |
| Códigos de status de respostas HTTP | MDN Web Docs | Material de referência para interpretar as respostas HTTP. |
| Trabalhando com JSON | MDN Web Docs | Documentação de apoio sobre o formato JSON. |
| HTTP support in .NET | Microsoft Learn | Documentação técnica publicada pela Microsoft. |
| Common Operations | Siemens Developer Documentation | Documentação técnica institucional sobre operações. |

### 2.3. Fontes complementares

Além das referências principais, foram utilizadas fontes complementares para ampliar a compreensão e apresentar aplicações práticas.

As fontes estão organizadas nas seguintes categorias:

1. **APIs REST:** fundamentos, arquitetura e conceitos de REST.
2. **Autenticação e Acesso:** tokens, autenticação e controle de acesso.
3. **Clientes HTTP Python:** bibliotecas Requests, HTTPX e AIOHTTP.
4. **Desenvolvimento Web:** JSON, paginação e arquitetura cliente-servidor.
5. **Idempotência e Segurança:** segurança dos métodos HTTP e prevenção de operações duplicadas.
6. **Protocolo HTTP:** métodos, parâmetros, requisições e códigos de status.
7. **Resiliência e Retentativas:** repetição de requisições e recuperação de falhas.
8. **Tratamento de Erros:** padronização e interpretação de erros em APIs.

Foram incluídos artigos técnicos, tutoriais, vídeos educativos e discussões de comunidades de programação. Esses materiais complementam as referências principais, sendo considerados de acordo com a autoria, a qualidade das explicações e a consistência técnica.

**Observação:** a inclusão de uma fonte no notebook não significa que todas as suas informações foram automaticamente consideradas confiáveis. A seleção e a avaliação devem considerar os critérios estabelecidos para o projeto.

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

| *Pergunta* | *Resposta obtida* | *Fontes utilizadas* |
| ----- | ----- | ----- |
| 1 | Explicou o conceito de API REST e sua função na comunicação entre cliente e servidor utilizando princípios como stateless e recursos via HTTP. | `13–21`, `22–51` (Fundamentos e HTTP) |
| 2 | Diferenciamos os cinco métodos HTTP e apresentamos exemplos práticos de uso para cada operação. | `1–12`, `22–51` (HTTP e exemplos práticos) |
| 3 | Apresentou um exemplo em Python utilizando a biblioteca requests e a API JSONPlaceholder, com explicação do código. | `1–12`, `13–21`, `152–154`, `162–163` (Clientes HTTP Python) |
| 4 | Listou os erros mais frequentes no consumo de APIs com Python e mostrou como identificá-los e tratá-los no código. | `22–51`, `35–37` (Erros e códigos de status) |
---

## 5. Materiais complementares

Além das respostas às perguntas, foram utilizados os recursos do NotebookLM para organizar e apresentar o conhecimento.

- **Mapa mental:** [Visualizar mapa mental (PNG)](Material/NotebookLM_Mind_Map.png), [Parte 2](Material/NotebookLM_Mind_Map(1).png), [Parte 3](Material/NotebookLM_Mind_Map(2).png), [Parte 4](Material/NotebookLM_Mind_Map(3).png), [Parte 5](Material/NotebookLM_Mind_Map(4).png)  — visão geral dos conceitos relacionados às APIs REST.
- **Apresentação de slides:** [Acessar Material](Material/APIs_REST_com_Python.pdf).

---

## 6. Notebook compartilhado

**Link de acesso:** https://notebook.google.com/notebook/6796aa07-d0d3-4243-a6ef-b1e7a09c5434

---

## 7. Considerações finais

O projeto teve como finalidade construir um segundo cérebro sobre APIs REST, reunindo fontes de estudo, organizando conceitos e utilizando inteligência artificial para facilitar a compreensão do assunto.

A proposta também buscou aproximar a teoria da prática por meio de exemplos de consumo de APIs utilizando Python, contribuindo para o aprendizado de estudantes iniciantes em programação.
