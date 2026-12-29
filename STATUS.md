# Status do PCM

Este documento registra o estado público atual do PCM (Project Continuity Mechanism).

## Disponível

Estão disponíveis neste repositório:

- o protocolo do PCM;
- a especificação (spec);
- os gates de verificação;
- os templates;
- o starter em `starter/.pcm/`;
- os exemplos em `examples/`.

## Fora do escopo atual

Não fazem parte do escopo atual e não devem ser presumidos como disponíveis:

- ativação operacional;
- Regression Guard;
- governança multiagêntica;
- reprodução independente.

## Observação

A presença de protocolo, especificação, gates, templates, starter e exemplos não equivale à ativação operacional do PCM em um projeto. Qualquer adoção deve ser avaliada e registrada explicitamente pelo projeto adotante.


## Aprofundamento de conteúdo (PUB-07)

Na `main`, sem nova tag:

- **Spec normativa completa** em `spec/`: PCM-SPEC, LIFECYCLE, GOVERNANCE, CONTRACTS, GATES e VERSIONING, com MUST/MUST NOT, entidades, invariantes, transições, autoridade, evidência `REPORTED`/`VERIFIED` e resultados `PASS`/`PARTIAL`/`FAIL`/`NOT_RUN`.
- **Schemas completos** em `schemas/`: `state`, `mission`, `checkpoint`, `evidence` e `handoff` (`pcm-*/1.0`), com tipos, campos obrigatórios e enums.
- **Templates alinhados** em `templates/`, incluindo o novo `mission.json`; **starter aprofundado** em `starter/.pcm/` (`PROJECT`, `PROTOCOL`, `ROLES`, `STATE`).
- **Exemplos sintéticos com artefatos** em `examples/`: mínimo aceito, missão interrompida com `PARTIAL`/`NOT_RUN` preservados e mudança arquitetural com ADR substituída e mapa de impacto.
- **Documentação consolidada**: índice em `docs/README.md`, mapa em `README.md` e fluxo em `WORKFLOW.md`.

## O que continua não estabelecido

Este aprofundamento é de conteúdo e conformidade documental. Ele **não** avança ativação operacional, Regression Guard, governança multiagêntica nem reprodução independente: esses itens permanecem fora do escopo atual, sem gate `PASS` e sem nova tag. Validação independente dos artefatos por terceiros continua `NOT_RUN` até ser executada e registrada com evidência.
