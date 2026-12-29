# Conformidade PCM — matriz de invariantes (PUB-08)

Este documento consolida, em um só lugar, as invariantes semânticas que os
contratos ([`CONTRACTS.md`](./CONTRACTS.md)), o ciclo de vida
([`LIFECYCLE.md`](./LIFECYCLE.md)), os gates ([`GATES.md`](./GATES.md)) e os
schemas em [`../schemas/`](../schemas/) devem expressar da mesma forma.
Em caso de divergência entre prosa e schema, trate como defeito: corrija um
dos dois na mesma mudança e registre no `CHANGELOG.md`.

## Fonte canônica do estado

| Artefato | Papel |
|---|---|
| `.pcm/STATE.json` (`pcm-state/1.0`) | **Fonte canônica** do estado vigente. |
| `STATUS.md` | Apenas resumo público derivado do `STATE.json`. |
| `.pcm/STATE.md` | Apenas resumo legível derivado do `STATE.json`. |

Em divergência, vale o `STATE.json`; corrija o resumo, nunca o contrário.
Nenhum documento deve instruir a editar `STATUS.md`/`STATE.md` como fonte.

## Invariantes obrigatórias

| # | Invariante | Onde é imposta |
|---|---|---|
| C1 | Missão `ACCEPTED` exige histórico: `transitions` não vazio contendo transição `to: ACCEPTED` por `owner` ou `controller_reviewer`, `authorization` presente e `closure_reason: null`. | `schemas/mission.schema.json` (`allOf`) |
| C2 | Missão `CLOSED` exige `closure_reason` e transição `to: CLOSED`; `superseded` exige `superseded_by`. | `schemas/mission.schema.json` |
| C3 | Evidência `VERIFIED` exige `verified_by_role` **distinto** de `produced_by_role`, `result` em `PASS`/`PARTIAL`/`FAIL` e `reference` inspecionável. Quem produz não verifica a própria evidência. | `schemas/evidence.schema.json` (combinações por papel) |
| C4 | Evidência `REPORTED` tem `verified_by_role: null`; `NOT_RUN` é sempre `REPORTED`, com `reference`/`hash` nulos e `not_run_reason` preenchido. | `schemas/evidence.schema.json` |
| C5 | Gate `BLOCKED`, `NOT_ACTIVATED` ou `NOT_ESTABLISHED` nunca tem `result: PASS` (somente `NOT_RUN` ou `null`). `PASS`/`PARTIAL`/`FAIL` exigem `establishment: ESTABLISHED` e `evidence_reference`. | `schemas/checkpoint.schema.json` (item de `gates`) |
| C6 | Handoff `ACCEPTED` nunca tem `acceptance.result: FAIL` (nem `NOT_RUN`); `REJECTED` nunca tem `PASS`; `PREPARED`/`SENT` têm `acceptance: null`. | `schemas/handoff.schema.json` (`allOf`) |
| C7 | Estado `BLOCKED` exige `blocked` não vazio e `next: UNBLOCK`; `READY`/`ACTIVE` exigem `blocked: []`; `READY`/`ARCHIVED` têm `active_mission: null`; `updated_at` e `updated_by_role` são obrigatórios. | `schemas/state.schema.json` (`allOf`) |
| C8 | `PARTIAL` nunca é reescrito como `PASS`; `NOT_RUN` nunca é omitido; ausência de evidência não é evidência de ausência nem de sucesso. | `CONTRACTS.md`, `GATES.md`, exemplos |

## Versionamento

- Os cinco schemas permanecem em `pcm-*/1.0`: a consolidação PUB-08 apenas
  **restringe documentos que já eram semanticamente inválidos**; nenhum
  documento conforme anterior muda de significado. Ver
  [`VERSIONING.md`](./VERSIONING.md).
- Apertar uma invariante desta matriz, remover campo ou mudar enumeração é
  mudança incompatível e exige nova versão maior do schema afetado.
- A versão publicada do método continua `v0.1.0`; a PUB-08 não cria tag.

## Rastreabilidade mínima dos exemplos

Cada exemplo em [`../examples/`](../examples/) deve permitir seguir, sem
adivinhação: missão (`MIS-*`) → critérios (`AC-*`) → evidência (`EV-*`) →
checkpoint (`pcm-*`) → estado (`.pcm/STATE.json`) → próximo passo autorizado.
Quando um elo não se aplica, o `README.md` do exemplo diz isso explicitamente.

## Verificação

Valide qualquer documento JSON contra o schema correspondente (JSON Schema
2020-12) e confira manualmente C1–C8. Um documento que passa no schema mas
viola C8, ou cujos resumos divergem do `STATE.json`, **não** é conforme.
