# Changelog

Todas as mudanças notáveis neste projeto são documentadas neste arquivo.

O formato segue [Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

### Institucionalização SDKA — 2026-12-03

- Protocolo bidirecional, template universal, estados de handoff e onboarding obrigatório.
- Alinhamento com as três políticas MASTER atualizadas no Drive; adoção progressiva por produto.

### Added

- Registro da Skill VEREDAS no índice como inactive, com baseline e critérios de ativação

- Política central READ / WRITE / ACCESS e estados padronizados de falha
- Descoberta e roteamento governado dos pacotes GPT_SOURCE
- Requisitos explícitos de autoridade, segurança e autorização no Technical Decision Gate

### Changed

- Prompt Handoff canônico passa a explicitar resultado esperado, estado de acesso e classificação de segurança
- Harmonizado o ciclo de vida do Observatório Mandacaru em `IMPLEMENTADO`, `EM IMPLEMENTAÇÃO`, `PLANEJADO`, `CONCEITUAL` e `DESCONTINUADO`, mantendo estados de auditoria como qualificadores
- Qualificada a autoridade do Observatório Mandacaru como MASTER por domínio implementado e homologado
- Atualizado o registro de leitura das quatro fontes funcionais MASTER do Observatório Mandacaru em 2026-10-12, sem autorização de escrita

### Fixed

- fixed Markdown lint configuration, documented its compatibility baseline, and aligned repository schema usage
- corrected domain-aware source authority and product catalogue semantics
- marked detailed Prompt Handoff examples as fictional and non-normative
- validated repository registry
- removed unverified technical assumptions
- clarified normative vs illustrative content
- hardened technical decision governance
- improved source-of-truth consistency

## [1.0.0] - 2026-08-15

### Added

- Estrutura inicial SDKA (Arquitetura de Conhecimento e Skills)
- Skill `sertaodigital-core` — contexto institucional e arquitetural
- Skill `legislagd` — contexto funcional da plataforma legislativa
- Manifestos de conhecimento (knowledge.yaml, sources.yaml, products.yaml, repositories.yaml)
- Documentação arquitetural completa (docs/)
- JSON Schemas para validação de manifestos
- GitHub Actions workflows para CI/CD
- Validação automática (YAML, JSON, Markdown)
- Guia de contribuição (CONTRIBUTING.md)
- Código de conduta (CODE_OF_CONDUCT.md)
- Procedimento de segurança (SECURITY.md)
- Template de Pull Request
- Estrutura de Issues templates
- Diretório de exemplos

### Planned

- Integração com IDs reais do Google Drive
- Skills adicionais (SIGI-SD, VEREDAS, Plataforma360, etc)
- Ferramenta de exportação de contexto para IA
- Validação automática de referências
- Sincronização controlada com Google Drive
- Registry de Skills global

---

## Como Versionar

- **Major**: Mudanças estruturais na SDKA, quebra de compatibilidade
- **Minor**: Novas Skills, novos produtos registrados, extensões
- **Patch**: Correções, atualizações de documentação, melhorias

Siga [Semantic Versioning](https://semver.org/).
