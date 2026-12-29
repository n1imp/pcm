# Documentação do PCM

Guias práticos do PCM. **A spec normativa fica em [`../spec/`](../spec/PCM-SPEC.md)**; em conflito entre um guia desta pasta e a spec, prevalece a spec, e o conflito deve ser registrado como defeito de documentação.

## Comece por aqui

| Objetivo | Documento |
|---|---|
| Entender e adotar em minutos | [QUICKSTART.md](./QUICKSTART.md) |
| Instalar o starter em um projeto | [INSTALLATION.md](./INSTALLATION.md) |
| Saber o que o PCM não faz | [LIMITATIONS.md](./LIMITATIONS.md) |

## Operação

| Tema | Documento | Spec relacionada |
|---|---|---|
| Evidência bruta, REPORTED × VERIFIED | [EVIDENCE.md](./EVIDENCE.md) | `spec/CONTRACTS.md`, `spec/GATES.md` |
| Estado da validação e gates | [VALIDATION-STATUS.md](./VALIDATION-STATUS.md) | `spec/GATES.md`, `schemas/` |
| Mudança de escopo/arquitetura | [CHANGE-MANAGEMENT.md](./CHANGE-MANAGEMENT.md) | `spec/GOVERNANCE.md` |
| Interrupção e retomada | [RECOVERY.md](./RECOVERY.md) | `spec/LIFECYCLE.md` |
| Portabilidade entre agentes/ferramentas | [PORTABILITY.md](./PORTABILITY.md) | `spec/PCM-SPEC.md` |
| Release e tags | [RELEASE-CHECKLIST.md](./RELEASE-CHECKLIST.md) | `spec/VERSIONING.md` |

## Referência normativa e artefatos

- Spec: [`../spec/PCM-SPEC.md`](../spec/PCM-SPEC.md), [`LIFECYCLE`](../spec/LIFECYCLE.md), [`GOVERNANCE`](../spec/GOVERNANCE.md), [`CONTRACTS`](../spec/CONTRACTS.md), [`GATES`](../spec/GATES.md), [`VERSIONING`](../spec/VERSIONING.md).
- Schemas JSON: [`../schemas/`](../schemas/) — `state`, `mission`, `checkpoint`, `evidence`, `handoff` (`pcm-*/1.0`).
- Templates: [`../templates/`](../templates/) — incluindo `mission.json`, `checkpoint.json`, `evidence-manifest.json` e `handoff.json` alinhados aos schemas.
- Starter: [`../starter/.pcm/`](../starter/.pcm/) — `PROJECT.md`, `PROTOCOL.md`, `ROLES.md`, `STATE.json`.
- Exemplos sintéticos com artefatos: [`../examples/minimal-project/`](../examples/minimal-project/), [`../examples/interrupted-mission/`](../examples/interrupted-mission/), [`../examples/architectural-change/`](../examples/architectural-change/).
- Fluxo e estado deste repositório: [`../WORKFLOW.md`](../WORKFLOW.md) e [`../STATUS.md`](../STATUS.md).

## Vocabulário canônico

- Papéis: `owner` (Proprietário), `controller_reviewer` (Controller/Revisor), `executor` (Executor).
- Missão: `PROPOSED -> AUTHORIZED -> IN_PROGRESS -> UNDER_REVIEW -> ACCEPTED`, com `BLOCKED` e `CLOSED` (encerrar não é aprovar).
- Evidência: `REPORTED` → `VERIFIED` somente por papel distinto do produtor.
- Resultado: `PASS` | `PARTIAL` | `FAIL` | `NOT_RUN`; gate ausente `NOT_ESTABLISHED`, sem evidência `NOT_ACTIVATED`, fora da autorização `BLOCKED`. `PARTIAL` não vira `PASS`.

## Fora de escopo atual

Ativação operacional automática, Regression Guard, governança multiagêntica e reprodução independente não fazem parte desta versão e não devem ser inferidos dos guias. Entram apenas por spec própria aprovada pelo Proprietário.
