# 📱 Testes Mobile — Urban Scooter

## 📌 Objetivo

Realizar a análise e o design de testes para o aplicativo mobile Urban Scooter, aplicando técnicas de planejamento de testes para validar funcionalidades, regras de negócio, comportamento da interface e diferentes condições de uso.

O projeto foi desenvolvido durante minha formação em Quality Assurance (QA) na TripleTen.

---

## 🔎 Escopo

A atividade contemplou a análise dos requisitos do aplicativo mobile e a elaboração de casos de teste para as funcionalidades destacadas nos requisitos do projeto.

Foram modelados **106 casos de teste**, abrangendo cenários funcionais, validações de interface, regras de negócio, situações de erro e diferentes estados da aplicação.

### Áreas cobertas

- Login e senha
- Lista de pedidos
- Filtros por estação de metrô
- Cards de pedidos
- Aceite de pedidos
- Conclusão de pedidos
- Notificações
- Falha de conexão com a internet
- Orientação da tela

---

## ⚠️ Condição de execução

A execução dos casos de teste não foi realizada neste projeto devido a um erro crônico identificado na versão do aplicativo mobile disponibilizada para a atividade.

Conforme orientação recebida durante o projeto, a atividade foi concluída com a **modelagem dos cenários e casos de teste**.

Por esse motivo, os campos de resultado real, status de execução e evidências de execução não foram preenchidos para este conjunto de testes.

Esta documentação apresenta, de forma transparente, a etapa de **análise e design de testes** realizada no projeto.

---

## 🧪 Estratégia de teste

A partir dos requisitos fornecidos, foram elaborados cenários para validar:

- Comportamento esperado das funcionalidades
- Elementos e componentes da interface
- Fluxos positivos e negativos
- Regras de negócio
- Estados diferentes dos pedidos
- Interações do usuário
- Mensagens e notificações
- Tratamento de falhas de conexão
- Comportamento da aplicação em diferentes orientações da tela

A modelagem buscou transformar os requisitos em condições verificáveis e cenários de teste objetivos.

---

## 📋 Casos de teste modelados

A suíte de testes foi organizada nas seguintes áreas:

### 🔐 Login e senha — 16 casos

Foram elaborados casos para validar:

- Exibição da tela de login
- Comportamento para usuários já autenticados
- Logotipo e elementos visuais da tela
- Campos de login e senha
- Placeholders
- Botão de login
- Recuperação de senha
- Mensagens apresentadas ao usuário
- Encerramento do aplicativo
- Validação de credenciais inválidas

---

### 📋 Lista de pedidos — 81 casos

Esta foi a maior área de cobertura do projeto.

Foram elaborados casos envolvendo:

- Abas "Todos os pedidos" e "Meus pedidos"
- Estado vazio da lista
- Atualização da lista
- Filtro por estação de metrô
- Ordenação dos pedidos
- Pedidos atrasados
- Pedidos aceitos
- Pedidos cancelados
- Cards de pedidos
- Versão curta e completa dos cards
- Expansão e recolhimento dos cards
- Aceite de pedidos
- Confirmação ou cancelamento do aceite
- Pedidos já aceitos por outro entregador
- Pedidos cancelados pelo usuário
- Indicador de novos pedidos
- Conclusão de pedidos
- Confirmação ou cancelamento da conclusão
- Ordenação de pedidos concluídos
- Comportamento visual de pedidos atrasados
- Campos exibidos nos cards
- Atualização da lista após diferentes ações

---

### 🔔 Notificações — 3 casos

Foram elaborados casos para validar:

- Notificação quando faltam duas horas para a conclusão do pedido
- Conteúdo da notificação
- Redirecionamento para a aba "Meus pedidos" ao tocar na notificação

---

### 🌐 Falha de conexão com a internet — 4 casos

Foram elaborados casos para validar o comportamento da aplicação quando não há conexão com a internet:

- Exibição da mensagem "Sem acesso à internet"
- Fechamento da janela pelo botão "Ok"
- Comportamento ao tocar fora da janela
- Reexibição da mensagem enquanto a conexão permanecer indisponível

---

### 📱 Orientação da tela — 2 casos

Foram elaborados casos para validar:

- Disponibilidade da aplicação na orientação retrato
- Restrição da aplicação na orientação paisagem

---

## 🛠️ Ferramentas e tecnologias

- Android Studio
- Figma
- Google Sheets
- Testes manuais
- Análise de requisitos
- Design de testes

---

## 🧠 Competências demonstradas

- Análise e interpretação de requisitos
- Planejamento de testes
- Design de casos de teste
- Criação de cenários positivos e negativos
- Validação de regras de negócio
- Testes funcionais
- Testes de interface (UI)
- Testes de usabilidade e comportamento
- Análise de diferentes estados da aplicação
- Identificação de condições de exceção
- Documentação de testes

---

## 📊 Resumo da cobertura

| Área | Casos modelados |
|---|---:|
| Login e senha | 16 |
| Lista de pedidos | 81 |
| Notificações | 3 |
| Falha de conexão | 4 |
| Orientação da tela | 2 |
| **Total** | **106** |

---

## 📚 Contexto

Projeto prático desenvolvido como parte do Bootcamp de Analista de QA da TripleTen.

A atividade teve como foco a análise de requisitos e o planejamento de testes para uma aplicação mobile.

Embora a execução dos cenários não tenha sido possível devido a um erro crônico na versão do aplicativo disponibilizada para o projeto, a modelagem dos testes foi concluída conforme orientação do tutor.

Esta documentação resume as atividades realizadas durante o projeto, sem reproduzir materiais proprietários, requisitos internos ou arquivos originais da plataforma.
