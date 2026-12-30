# Validador de chamados de suporte | Testes automatizados

**Projeto acadêmico | JavaScript · Node.js · Jest · GitHub Actions**

[![CI](https://github.com/brcmorales/topicosavancados/actions/workflows/ci-cd.yaml/badge.svg?branch=main)](https://github.com/brcmorales/topicosavancados/actions/workflows/ci-cd.yaml)

Exercício para validar o título de um chamado de suporte de TI antes de seu processamento. O foco é transformar uma regra simples de negócio em cenários verificáveis, incluindo entradas inválidas.

## Visão rápida

- Função de validação em [src/validator.js](src/validator.js): títulos preenchidos retornam `true`; vazios ou compostos apenas por espaços lançam erro.
- Três testes unitários em [src/validator.test.js](src/validator.test.js).
- Workflow de integração contínua em [.github/workflows/ci-cd.yaml](.github/workflows/ci-cd.yaml).

## Arquitetura

```text
Título do chamado → validator.js → válido ou erro
                       └── validator.test.js (Jest)
```

## Executar

Requisitos: Node.js e npm (o workflow utiliza Node.js 22).

```bash
git clone https://github.com/brcmorales/topicosavancados.git
cd topicosavancados
npm ci
npm test
```

## Cenários de teste

| Entrada | Resultado esperado |
|---|---|
| `"Erro de conexão com o banco MySQL"` | Aceita |
| `""` | Rejeita |
| `"   "` | Rejeita |

O Jest verifica tanto o resultado válido quanto o lançamento de exceções.

## Integração contínua

O GitHub Actions instala as dependências e executa a suíte de testes em pushes e pull requests para a branch `main`. Após os testes, o workflow executa uma **simulação** de deploy (mensagem no terminal); não publica uma aplicação real.

[Consultar execuções do workflow](https://github.com/brcmorales/topicosavancados/actions)

## Escopo

Este exercício demonstra lógica de validação e testes automatizados. Não é um sistema de chamados completo e não possui API, interface, banco de dados ou implantação real. Essas seriam evoluções futuras.
