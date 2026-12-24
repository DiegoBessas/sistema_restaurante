# 3. Escolha de banco de dados: PostgreSQL

Date: 2026-12-24

## Status

Accepted

Relates to [0002 - Escolha de arquitetura em camadas](0002-escolha-de-arquitetura-em-camadas.md)

Relates to [0004 - Integração contínua com GitHub Actions](0004-integracao-continua-com-github-actions.md)

## Context

O sistema de restaurante gerencia pedidos e produtos. Esses dados têm estrutura bem definida
e relacionamentos claros (pedido, itens do pedido, produtos). A equipe já conhece SQL.
O enunciado pede que a escolha seja entre banco relacional, NoSQL ou grafos.
Como a arquitetura em camadas (ADR 0002) reserva uma camada ao acesso a dados, a escolha do banco afeta principalmente essa camada.

## Decision

Adotar um banco de dados relacional, o **PostgreSQL**.

## Consequences

**Positivas**

- A estrutura dos dados se encaixa bem no modelo relacional.
- A equipe é familiarizada com SQL, o que reduz a curva de aprendizado.
- O PostgreSQL oferece recursos avançados e boa integração com frameworks ORM.
- Transações com garantias ACID são adequadas para registrar pedidos e pagamentos.

**Negativas**

- Os testes automatizados executados pela integração contínua (ADR 0004) que dependam do banco precisarão de uma instância do PostgreSQL no ambiente de CI.
- Exige instalar, configurar e manter um servidor de banco de dados, o que dá mais trabalho do que um banco embutido.
- Mudanças no esquema exigem migrações controladas.
- Se no futuro os dados passarem a ter estrutura muito variável, a escolha poderá ser revisitada. Nesse caso, um novo ADR deve substituir este (`adr new -s 3 "..."`), preservando o histórico.

## Decisões relacionadas

- **ADR 0002 (arquitetura em camadas):** o acesso ao PostgreSQL fica concentrado na camada de acesso a dados; se o banco mudar, o impacto tende a ficar nessa camada.
- **ADR 0004 (GitHub Actions):** o pipeline de CI precisa de um PostgreSQL disponível para rodar testes que usem o banco.
