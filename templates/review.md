# Review — Revisão de entrega

> Como usar: o Controller/Revisor preenche esta revisão conferindo a entrega contra a missão e a evidência — não contra a descrição que o Executor fez dela. Quem executou não revisa o próprio trabalho. Ver `docs/EVIDENCE.md`.

## Identificação

- **Missão/entrega revisada**: <referência>
- **Executor (papel)**: <quem produziu>
- **Revisor (papel)**: <Controller/Revisor; distinto do executor>
- **Estado revisado**: <commit/versão/artefatos exatos conferidos>
- **Critérios de referência**: <missão, spec ou solicitação com os critérios de aceite>

## Conferência de escopo

- [ ] A entrega está dentro do escopo autorizado.
- [ ] Nada do fora de escopo foi executado sem decisão registrada.
- [ ] Mudanças de escopo, se houve, têm solicitação aprovada (`templates/change-request.md`).
- [ ] Nenhum segredo ou dado privado entrou nos registros ou artefatos.

## Gates

| Gate/critério | Evidência conferida | Resultado | Observações |
|---|---|---|---|
| <critério da missão> | <artefato/commit/saída bruta> | `PASS`/`PARTIAL`/`FAIL`/`NOT_RUN` | |

Regras da escala:

- `PASS` exige evidência **verificada** pelo revisor, não apenas reportada.
- `PARTIAL` exige lacunas, dono e próximo passo abaixo.
- `FAIL` devolve para correção ou decisão do Proprietário.
- `NOT_RUN` não aprova nada e mantém o item aberto.

## Achados

| # | Severidade | Achado | Evidência | Ação exigida | Dono |
|---|---|---|---|---|---|
| 1 | <bloqueante/maior/menor> | | | | |

## Divergências

<Diferenças entre missão, estado, evidência e artefatos. Divergência se reporta; não se resolve em silêncio. Se não houver, registre "nenhuma encontrada" — seção omitida não prova conferência.>

## Continuidade

- [ ] Estado e próximo passo atualizados e coerentes com a entrega.
- [ ] Checkpoint registrado (`templates/checkpoint.json`).
- [ ] Decisões novas registradas (ADR quando aplicável).


## Conformidade PCM

- Papéis canônicos: revisor `controller_reviewer` (ou `owner`), distinto do `executor` que produziu a entrega. Ninguém aprova o próprio trabalho.
- Promoção de evidência `REPORTED` → `VERIFIED` só após conferência do artefato bruto, registrando `verified_by_role` e instante no manifesto (`templates/evidence-manifest.json`).
- Decisão da revisão sobre a missão: `ACCEPTED` somente com gates obrigatórios em `PASS`; caso contrário, devolver a `IN_PROGRESS` com achados ou encerrar `CLOSED` com `closure_reason` — `PARTIAL` não vira `PASS` (ver `spec/GATES.md` e `spec/LIFECYCLE.md`).
- [ ] Um próximo executor conseguiria retomar só pelos registros (ver `docs/PORTABILITY.md`).

## Conclusão

- **Resultado geral**: <aceita | aceita com pendências (`PARTIAL`) | devolvida (`FAIL`) | aguardando verificação (`NOT_RUN`)>
- **Pendências e donos**: <lista; pendência sem dono não fecha a revisão>
- **Decisão necessária do Proprietário?**: <não | sim — qual>
- **Próximo passo**: <ação exata, responsável e onde será registrada>
