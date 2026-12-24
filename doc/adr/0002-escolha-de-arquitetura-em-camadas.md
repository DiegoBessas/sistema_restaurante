# 0002 - Escolha de arquitetura em camadas

Date: 2025-10-03

## Status
Accepted

Relates to [3. Escolha de banco de dados: PostgreSQL](0003-escolha-de-banco-de-dados-postgresql.md)

Relates to [0004 - Integração contínua com GitHub Actions](0004-integracao-continua-com-github-actions.md)

## Context
O sistema precisa de uma estrutura organizada que facilite a manutenção, testes e evolução. A equipe está familiarizada com o padrão de arquitetura em camadas, que separa responsabilidades como apresentação, lógica de negócio e acesso a dados.

## Decision
Adotar a arquitetura em camadas para o desenvolvimento do sistema.

## Consequences
**Positivas**
- Facilita a manutenção e testes.
- Permite reutilização de componentes.
- Clareza na separação de responsabilidades.

**Negativas**

- Pode aumentar a complexidade inicial.
- Requer atenção para evitar acoplamento excessivo entre camadas

## Decisões relacionadas

- **ADR 0003 (PostgreSQL):** o banco de dados é acessado pela camada de acesso a dados definida aqui.
- **ADR 0004 (GitHub Actions):** o pipeline de CI executa os testes que a separação em camadas facilita.
