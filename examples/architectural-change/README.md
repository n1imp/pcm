# Exemplo: mudança arquitetural

Este é um exemplo **sintético** de como registrar uma mudança arquitetural no PCM por meio de um change request, com análise de impacto e substituição de ADR. Nomes e decisões são fictícios.

## Change request (ilustrativo)

- **Título:** Substituir o formato de registro de artefatos.
- **Motivação:** o formato atual, fictício, não expressa a relação entre artefato e verificação.
- **Proposta:** adotar um novo formato de registro que vincule explicitamente artefato, critério de aceitação e resultado da verificação.
- **Alternativas consideradas:** manter o formato atual; estender o formato atual com um campo opcional.

## Impacto

- **Protocolo/spec:** seções sobre registro de artefatos precisam ser atualizadas.
- **Gates:** o gate de verificação passa a exigir o vínculo artefato–critério–resultado.
- **Templates:** o template de registro é atualizado para o novo formato.
- **Starter:** `starter/.pcm/` é atualizado para refletir o novo formato.
- **Exemplos:** exemplos que usam o formato anterior são revisados.
- **Compatibilidade:** registros antigos permanecem legíveis como histórico, mas não são reescritos retroativamente.

## ADR substituída

- **ADR anterior (fictícia):** "ADR-0001 — Formato inicial de registro de artefatos" — status: **substituída** (superseded).
- **Nova ADR (fictícia):** "ADR-0002 — Formato de registro com vínculo artefato–critério–resultado" — status: aceita neste exemplo, substituindo a ADR-0001.
- A ADR substituída não é apagada: ela permanece no histórico, marcada como substituída e apontando para a nova decisão.

> Este exemplo ilustra o registro esperado de um change request arquitetural. Ele não representa uma decisão real deste repositório nem evidência de ativação operacional do PCM.


## Artefatos deste exemplo

Todos sintéticos:

| Arquivo | Papel no exemplo |
|---|---|
| [`ADR-0001.md`](./ADR-0001.md) | Decisão original, status `SUPERSEDED`, preservada como histórico |
| [`ADR-0002.md`](./ADR-0002.md) | Decisão vigente, status `ACCEPTED`, que substitui ADR-0001 (`supersedes`) |
| [`impact-map.md`](./impact-map.md) | Impacto por área com gates em `NOT_ACTIVATED`/`NOT_RUN`/`PARTIAL`/`NOT_ESTABLISHED` e donos |

A leitura é: change request → mapa de impacto → ADR nova substituindo a anterior. Nenhum gate afetado herda `PASS`, e a ADR aceita não é, sozinha, autorização de execução.
