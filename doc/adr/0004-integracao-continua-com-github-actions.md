# 0004 - Integração contínua com GitHub Actions

Date: 2025-10-03

## Status
Accepted

Relates to [0002 - Escolha de arquitetura em camadas](0002-escolha-de-arquitetura-em-camadas.md)

Relates to [3. Escolha de banco de dados: PostgreSQL](0003-escolha-de-banco-de-dados-postgresql.md)

## Context
O projeto está hospedado no GitHub e precisa de uma ferramenta de integração contínua para automatizar testes e deploy. A equipe busca uma solução gratuita, fácil de configurar e integrada ao repositório.

## Decision
Utilizar GitHub Actions como ferramenta de integração e entrega contínua.

## Consequences
**Positivas**
- Configuração simples via arquivos YAML.
- Integração nativa com GitHub.
- Gratuito para projetos públicos.

**Negativas**
- Limitações de tempo de execução em planos gratuitos.
- Dependência da infraestrutura do GitHub.

## Decisões relacionadas

- **ADR 0002 (arquitetura em camadas):** o pipeline executa os testes das camadas.
- **ADR 0003 (PostgreSQL):** testes que usem o banco exigem um PostgreSQL disponível no ambiente de CI.
