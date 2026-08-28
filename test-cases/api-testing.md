# 🔌 Testes de API — Urban Scooter

## 📌 Objetivo

Realizar testes de API no backend da aplicação Urban Scooter, aplicando técnicas de análise e design de testes para validar as funcionalidades de criação e exclusão de entregadores.

O projeto foi desenvolvido durante minha formação em **Quality Assurance (QA) na TripleTen**.

---

## 🔎 Escopo

Foram testados os endpoints responsáveis por:

- Criação de entregadores
- Exclusão de entregadores

Foram elaborados e executados **44 casos de teste**, contemplando cenários positivos e negativos, validações de parâmetros, valores-limite, dados inválidos e diferentes condições de entrada.

### Endpoints testados

- `POST /api/v1/courier`
- `DELETE /api/v1/courier/:id`

---

## 🧪 Técnicas de teste

- Testes positivos e negativos
- Particionamento em classes de equivalência
- Análise de valores-limite
- Validação de parâmetros obrigatórios
- Validação de dados nulos e vazios
- Validação de formatos e tipos de dados
- Validação de códigos de resposta HTTP
- Testes funcionais de API

---

## 📋 Abordagem

O trabalho envolveu a análise dos requisitos de backend e da documentação da API, identificação das condições de teste, elaboração dos casos de teste, execução das requisições e análise dos resultados obtidos.

Foram utilizados diferentes valores de entrada para verificar o comportamento da API em situações válidas e inválidas, incluindo variações de caracteres, quantidade de caracteres, parâmetros ausentes, valores nulos e identificadores inexistentes.

Os resultados foram registrados em planilha, incluindo **resultado esperado, resultado real e status** de cada caso de teste.

---

## 📊 Resultados

Durante a execução dos **44 casos de teste**, foram identificados **19 comportamentos divergentes do esperado**.

Os problemas encontrados estavam principalmente relacionados a:

- Validação dos parâmetros `login`, `firstName` e `password`
- Aceitação de caracteres e formatos que deveriam ser rejeitados
- Validação de valores-limite
- Tratamento de parâmetros vazios, nulos ou ausentes
- Validação de identificadores no endpoint de exclusão
- Retornos HTTP diferentes dos esperados

Os **19 defeitos identificados foram registrados no Jira** durante a execução dos testes.

### Resumo da execução

| Resultado | Quantidade |
|---|---:|
| Casos aprovados | 25 |
| Casos com falha | 19 |
| **Total** | **44** |

---

## 🐞 Principais defeitos identificados

Os defeitos encontrados envolveram principalmente:

- Validação de entrada
- Valores-limite
- Formatos e tipos de dados
- Parâmetros obrigatórios
- Tratamento de dados inválidos
- Códigos de resposta HTTP
- Tratamento de identificadores inválidos

Os defeitos foram **documentados e registrados no Jira** durante a execução dos testes.

---

## 🛠️ Ferramentas

`Postman` `Jira` `Google Sheets` `JSON`

---

## 🧠 Competências

- Análise de requisitos
- Planejamento e design de testes
- Elaboração e execução de casos de teste
- Testes de API
- Testes funcionais
- Validação de requisições e respostas
- Validação de códigos HTTP
- Aplicação de classes de equivalência e valores-limite
- Identificação e documentação de defeitos
- Gerenciamento de bugs com Jira
- Análise de dados de entrada

---

## 📚 Contexto

Projeto prático desenvolvido como parte do **Bootcamp de Analista de QA da TripleTen**.

A atividade teve como foco o teste do backend da aplicação Urban Scooter, envolvendo análise de requisitos, design de casos de teste, execução de requisições por meio do Postman e registro dos resultados.

Foram executados **44 casos de teste**, com **25 casos aprovados e 19 casos apresentando falhas**. Os comportamentos divergentes encontrados foram documentados e registrados no Jira.

Esta documentação resume as atividades realizadas durante o projeto, sem reproduzir materiais proprietários, requisitos internos ou arquivos originais da plataforma.
