# PROTOCOL — Protocolo local PCM

> Protocolo local PCM v0.1.0, alinhado ao PCM `pcm/1.0`. A spec normativa completa vive no repositório do PCM (`spec/PCM-SPEC.md`, `LIFECYCLE`, `GOVERNANCE`, `CONTRACTS`, `GATES`, `VERSIONING`); este arquivo é o resumo operacional que todo agente MUST ler ao entrar neste projeto. Em conflito, prevalece a spec.

## Antes de qualquer trabalho

1. Ler `.pcm/PROJECT.md`, `.pcm/ROLES.md` e `.pcm/STATE.json`.
2. Identificar a missão ativa, o último checkpoint válido e os bloqueios. Se o estado não permitir determinar onde o projeto está, parar e registrar o defeito antes de executar.
3. Confirmar a baseline (branch/commit) registrada. Divergência MUST ser registrada antes de qualquer alteração.

## Regras inegociáveis

1. **Proprietário autoriza.** Missão só executa em `AUTHORIZED`/`IN_PROGRESS` com autorização registrada do Proprietário. Silêncio não é autorização; mudança material de escopo exige nova autorização.
2. **Ninguém aprova o próprio trabalho.** Evidência nasce `REPORTED`; só papel distinto promove a `VERIFIED`. Executor MUST NOT registrar `PASS` em gate obrigatório sobre a própria entrega.
3. **PARTIAL não vira PASS.** Resultados são `PASS` | `PARTIAL` | `FAIL` | `NOT_RUN`; ausência de gate é `NOT_ESTABLISHED`, sem evidência é `NOT_ACTIVATED`, fora da autorização é `BLOCKED`. Resumo preserva o resultado mais fraco.
4. **Encerrar não é aprovar.** `ACCEPTED` exige critérios obrigatórios com evidência `VERIFIED`; encerramento sem aceitação é `CLOSED` com `closure_reason` (partial/failed/cancelled/superseded).
5. **Histórico não se reescreve.** Checkpoint, evidência e handoff emitidos são imutáveis; correção gera novo artefato referenciando o anterior.
6. **Sem segredos nem dados privados** em nenhum artefato. Exemplos e fixtures são sintéticos.

## Fluxo de uma missão

`PROPOSED -> AUTHORIZED -> IN_PROGRESS -> UNDER_REVIEW -> ACCEPTED`, com `BLOCKED` a partir de qualquer estado ativo e `CLOSED` como encerramento sem aceitação.

- Propor com `templates/mission.json`/`MISSION.md`: objetivo, escopo, fora de escopo, critérios `AC-01…`, evidência esperada e limites.
- Executar dentro do escopo; ao parar (fim de sessão, bloqueio ou entrega), registrar checkpoint (`pcm-checkpoint/1.0`) e atualizar `STATE.json` na mesma operação.
- Entregar com manifesto de evidência (`pcm-evidence/1.0`) cobrindo todos os critérios, inclusive `PARTIAL`/`NOT_RUN` com motivo.
- Revisão por papel distinto promove evidência a `VERIFIED` quando cabível e registra gates; só então a missão pode ser `ACCEPTED`.
- Troca de sessão/agente exige handoff (`pcm-handoff/1.0`) aceito por quem recebe.

## Artefatos e schemas

| Artefato | Schema |
|---|---|
| `.pcm/STATE.json` | `pcm-state/1.0` |
| Missão | `pcm-mission/1.0` |
| Checkpoint | `pcm-checkpoint/1.0` |
| Manifesto de evidência | `pcm-evidence/1.0` |
| Handoff | `pcm-handoff/1.0` |

Todo JSON declara `schema`; artefato fora do schema declarado MUST NOT sustentar decisão.

## Fora de escopo

Este protocolo não ativa automação operacional, Regression Guard, governança multiagêntica nem reprodução independente. Qualquer um desses temas exige spec própria e autorização do Proprietário.
