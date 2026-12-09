# Controle de ganhos da Uber

Aplicação web para registrar cada dia de trabalho no aplicativo e acompanhar, no mês, se a meta de ganhos líquidos está sendo batida.

O líquido de cada dia é calculado automaticamente: **faturamento bruto − combustível − outros custos**. Exemplo real do meu controle: bruto R$ 300, combustível R$ 90, líquido R$ 210 (04/12/2026).

> Status: projeto em construção — Semana 1 (fundamentos de JavaScript moderno e primeiro commit). As seções "Como rodar" serão preenchidas conforme o backend e o frontend forem criados.

## O que o sistema faz

- Cadastrar um dia de trabalho: data, horas rodadas, faturamento bruto, gasto com combustível e outros custos
- Calcular o líquido do dia automaticamente
- Listar os dias do mês, com busca por mês
- Editar e excluir um dia
- Painel do mês: total bruto, total de combustível, total líquido, dias trabalhados, média líquida por dia e por hora, e progresso para a meta de R$ 2.000 líquidos no mês

## Tecnologias

- **Frontend:** Angular + TypeScript — telas de painel, lista de dias e formulário de cadastro/edição
- **Backend:** Node.js + Express + TypeScript — API REST com JSON, validação de entrada e status HTTP corretos
- **Dados:** arquivo JSON no início; migração para banco relacional simples se sobrar tempo
- **Testes:** rotas principais da API e a regra do cálculo do líquido
- **Git/GitHub:** commits pequenos e descritivos, branches por funcionalidade, pull requests e GitHub Actions rodando os testes

## Rotas da API (planejadas)

- `GET /api/dias?mes=2026-12` — listar dias do mês
- `POST /api/dias` — criar um dia
- `PUT /api/dias/:id` — editar um dia
- `DELETE /api/dias/:id` — excluir um dia
- `GET /api/resumo?mes=2026-12` — totais do mês e progresso da meta

## Como rodar

_Em construção — os comandos serão documentados aqui assim que o backend (Semana 3) e o frontend (Semana 4) existirem._

Pré-requisitos previstos: Node.js LTS e npm.

## Telas (planejadas)

1. Painel do mês: totais, médias e barra de progresso para os R$ 2.000
2. Lista de dias: data, bruto, combustível, líquido, com busca por mês
3. Formulário: cadastrar e editar um dia, com validação e mensagens de erro e de sucesso

## O que este projeto prova

- CRUD completo, com frontend e backend conversando de verdade
- Validação de entrada e tratamento de erros consistente
- Regra de negócio (cálculo do líquido) com teste automatizado
- Organização de trabalho: commits pequenos, branches, pull requests e CI

## Por que este tema

É um problema real da minha rotina, com números reais que eu conheço. Isso permite explicar cada regra e depurar ao vivo, em vez de apresentar um projeto copiado de tutorial.

## Aprendizados

_Seção para preencher ao longo do desenvolvimento: o que aprendi e o que faria diferente numa próxima versão._
