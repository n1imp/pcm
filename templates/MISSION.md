# Missão — PCM

> Versão legível de `templates/mission.json` (`pcm-mission/1.0`). Em divergência, o JSON validado contra `schemas/mission.schema.json` prevalece. Regras: `spec/CONTRACTS.md`, `spec/LIFECYCLE.md`, `spec/GOVERNANCE.md`.

- **id:** MIS-0001
- **schema:** pcm-mission/1.0
- **status:** PROPOSED | AUTHORIZED | IN_PROGRESS | BLOCKED | UNDER_REVIEW | ACCEPTED | CLOSED
- **autorização:** aguardando autorização do Proprietário (registrar papel `owner`, instante e referência; sem isso a missão MUST NOT sair de PROPOSED)
- **baseline:** branch/commit de partida

## Objetivo

Descrever o resultado esperado desta missão, de forma verificável.

## Escopo

Listar exatamente o que está incluído nesta missão. O que não está listado MUST NOT ser executado sem nova autorização.

-

## Fora de escopo

Listar o que não deve ser feito nesta missão, mesmo que pareça relacionado.

-

## Limites de autoridade

- Proibido sem nova autorização: mudança material de escopo; efeito externo não listado; acesso a dados privados/segredos.
- Efeitos externos permitidos: nenhum, salvo listados aqui.

## Critérios de aceite

Cada critério tem id estável e é verificável. Marque `required: true/false`.

- [ ] **AC-01** (required) — condição objetiva conferível.
- [ ] **AC-02** (opcional) — condição objetiva conferível.

## Evidência esperada

Para cada critério: artefato bruto que o comprova e como um papel distinto o conferirá. Evidência nasce `REPORTED` e só vira `VERIFIED` após conferência independente (ver `spec/CONTRACTS.md`).

| Critério | Evidência | Verificação |
|---|---|---|
| AC-01 | arquivo/commit/saída de teste | Controlador/Revisor confere o artefato bruto na baseline |

## Transições

Histórico append-only: de → para, papel (`owner` | `controller_reviewer` | `executor`), instante ISO 8601, motivo.

| De | Para | Papel | Instante | Motivo |
|---|---|---|---|---|
| — | PROPOSED | controller_reviewer | | Missão proposta |

## Resultado

Registrar um único resultado por critério e o agregado pelo gate obrigatório mais fraco (`PASS` | `PARTIAL` | `FAIL` | `NOT_RUN`), com justificativa factual. `PARTIAL` não vira `PASS`; encerrar (`CLOSED` + `closure_reason`: partial/failed/cancelled/superseded) não é aprovar (`ACCEPTED`).
