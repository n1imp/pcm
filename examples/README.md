# Exemplos PCM — rastreabilidade

Exemplos fictícios, sem dados privados. Cada um deve permitir seguir, sem
adivinhação: missão (`MIS-*`) → critérios (`AC-*`) → evidência (`EV-*`) →
checkpoint (`pcm-*`) → estado (`.pcm/STATE.json`, fonte canônica) → próximo
passo autorizado. Invariantes em [`../spec/CONFORMANCE.md`](../spec/CONFORMANCE.md).

| Exemplo | Missão | Critérios | Evidência | Checkpoint | Estado | Handoff | Desfecho |
|---|---|---|---|---|---|---|---|
| [`minimal-project/`](./minimal-project/) | `MIS-0001` | `AC-01..` | `evidence-MIS-0001.json` | `pcm-000002` | `.pcm/STATE.json` | — (não se aplica: sem troca de executor) | `ACCEPTED` com histórico de transições |
| [`interrupted-mission/`](./interrupted-mission/) | `MIS-0007` | `AC-01..AC-03` | `evidence-MIS-0007.json` | `pcm-000010` | `.pcm/STATE.json` (`BLOCKED`, `next: UNBLOCK`) | `HO-0007` | Interrompida; `AC-03` `NOT_RUN`, nunca `PASS` |
| [`architectural-change/`](./architectural-change/) | — (mudança formal, sem missão) | — | `impact.md` | — | — | — | `CR-0001` → ADR → impacto; elos de missão não se aplicam |

Regras que os exemplos demonstram:

- Missão `ACCEPTED` exige histórico (`transitions` com `to: ACCEPTED`).
- Evidência `VERIFIED` nunca é verificada pelo próprio produtor.
- Gate `BLOCKED`/`NOT_ACTIVATED` nunca resulta `PASS`.
- Handoff `ACCEPTED` nunca tem `acceptance.result: FAIL`.
- `STATUS.md`/`README.md` são resumos; `.pcm/STATE.json` é a fonte canônica.
