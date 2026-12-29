# Fluxo de trabalho — PCM

Fluxo obrigatório para cada unidade de trabalho:

**autorização → spec → execução → evidência → revisão → decisão**

1. **Autorização** — o proprietário autoriza explicitamente o escopo antes de qualquer execução.
2. **Spec** — especificação e, quando aplicável, ADR são registrados antes do código.
3. **Execução** — o agente executa apenas o que foi autorizado e especificado.
4. **Evidência** — resultados são comprovados com evidência verificável (testes, saídas, registros).
5. **Revisão** — outra pessoa ou agente revisa; ninguém aprova o próprio trabalho.
6. **Decisão** — o proprietário decide com base na evidência e na revisão, e o estado é atualizado de forma recuperável.

## Gates

Estados possíveis de um gate:

- `NOT_ESTABLISHED` — ainda não foi estabelecido; não há base para avaliar.
- `PARTIAL` — parcialmente atendido; nunca vira `PASS` sem evidência completa.
- `NOT_ACTIVATED` — definido, mas ainda não ativado.
- `BLOCKED` — bloqueado; exige resolução do impedimento antes de avançar.

Um gate só avança com evidência registrada e revisão independente. Segredos nunca entram no repositório.


## Ciclo de vida da missão

`PROPOSED -> AUTHORIZED -> IN_PROGRESS -> UNDER_REVIEW -> ACCEPTED`, com `BLOCKED` a partir de estado ativo e `CLOSED` (com `closure_reason`: partial/failed/cancelled/superseded) como encerramento sem aceitação. Encerrar não é aprovar. Transições, pré-condições e registro estão em [`spec/LIFECYCLE.md`](./spec/LIFECYCLE.md).

## Artefatos por etapa

| Etapa | Artefato | Schema/template |
|---|---|---|
| Propor/autorizar | Missão com escopo, critérios `AC-01…`, limites e autorização do Proprietário | `pcm-mission/1.0`, `templates/mission.json` |
| Executar/parar | Checkpoint + `STATE.json` atualizado na mesma operação | `pcm-checkpoint/1.0`, `pcm-state/1.0` |
| Entregar | Manifesto de evidência cobrindo todos os critérios | `pcm-evidence/1.0`, `templates/evidence-manifest.json` |
| Revisar | Revisão por papel distinto; evidência `REPORTED` → `VERIFIED` quando cabível | `templates/review.md` |
| Transferir | Handoff aceito por quem retoma | `pcm-handoff/1.0`, `templates/handoff.json` |
| Mudar escopo/arquitetura | Change request + mapa de impacto + ADR quando aplicável | `templates/change-request.md`, `impact-map.md`, `ADR.md` |

## Resultados e agregação

Resultado de critério/gate: `PASS` | `PARTIAL` | `FAIL` | `NOT_RUN`. Estabelecimento do gate: `NOT_ESTABLISHED` (ausente), `NOT_ACTIVATED` (sem evidência), `BLOCKED` (fora da autorização ou impedido). O agregado obrigatório é o mais fraco; `PARTIAL` não vira `PASS` e ausência de gate não é aprovação. Detalhes em [`spec/GATES.md`](./spec/GATES.md) e [`spec/CONTRACTS.md`](./spec/CONTRACTS.md).

## Autoridade

Papéis `owner` | `controller_reviewer` | `executor`; só o Proprietário autoriza, concede exceção e decide release/tag. Matriz completa em [`spec/GOVERNANCE.md`](./spec/GOVERNANCE.md). Este fluxo não ativa automação operacional, Regression Guard, governança multiagêntica nem reprodução independente.
