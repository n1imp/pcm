# Impact Map — Mapa de impacto

> Como usar: preencha antes de decidir uma mudança de impacto médio, alto ou crítico (ver `docs/CHANGE-MANAGEMENT.md`). O mapa existe para revelar o que a mudança toca **e o que ela invalida** — inclusive o que ninguém lembrou de olhar. Linha vazia com "nada" registrado vale mais que seção omitida.

## Identificação

- **Mudança**: <referência à solicitação, `templates/change-request.md`>
- **Autor do mapa (papel)**: <quem mapeou>
- **Revisor (papel)**: <quem conferiu; distinto do autor quando possível>
- **Classe de impacto resultante**: <baixo | médio | alto | crítico>

## Superfície afetada

| Área | Item | Tipo de efeito | Ação necessária |
|---|---|---|---|
| Arquivos/documentos | <caminho> | <cria/altera/remove> | |
| Missões | <referência> | <escopo/critério muda> | |
| Papéis e autoridade | | | |
| Gates e critérios de aceite | | | |
| Contratos/schemas/formatos | | | |
| Dependências/ferramentas/acessos | | | |
| Estado e próximo passo | | | |
| Pessoas/equipes afetadas | | | |

## Evidência e invalidações

| Evidência/gate atual | Continua válido? | Revalidação necessária | Dono |
|---|---|---|---|
| <gate ou artefato> | <sim/não/parcial> | <o que reexecutar> | |

Regra: evidência produzida antes da mudança não cobre o estado posterior a ela. Na dúvida, invalide e revalide.

## Efeitos de segunda ordem

- **Continuidade**: um próximo executor, lendo só os registros, entenderia o novo estado? O que precisa ser atualizado para isso (ver `docs/PORTABILITY.md`)?
- **Compatibilidade**: registros, templates ou projetos adotantes quebram com a mudança?
- **Dados e privacidade**: a mudança expõe, move ou passa a exigir dados novos? Algum segredo ou dado privado entra nos registros?
- **Custo recorrente**: a mudança cria manutenção, revisão ou registro permanente novo? Quem paga esse custo?

## Riscos e mitigação

| Risco | Probabilidade/impacto | Como será percebido | Mitigação ou contingência |


## Conformidade PCM

- Papéis: `owner` | `controller_reviewer` | `executor`; autor do mapa e revisor devem ser distintos quando o impacto for médio ou maior.
- Para cada gate/evidência afetado, registrar o novo estado esperado: `PASS` | `PARTIAL` | `FAIL` | `NOT_RUN`, ou estabelecimento `NOT_ESTABLISHED` | `NOT_ACTIVATED` | `BLOCKED` (ver `spec/GATES.md`). Evidência `VERIFIED` invalidada pela mudança volta a exigir conferência; não se mantém `VERIFIED` por inércia.
- Se o mapa revelar mudança material de escopo, a execução aguarda nova autorização do Proprietário (ver `spec/GOVERNANCE.md`).
|---|---|---|---|
| | | | |

## Não afetado (verificado)

<Liste o que foi examinado e confirmado como fora do impacto. Isso distingue "olhei e não afeta" de "não olhei".>

## Desconhecidos

<O que não foi possível mapear e por quê. Desconhecido relevante mantém a classe de impacto alta até ser resolvido ou aceito pelo Proprietário com registro.>

## Conclusão do mapa

- **Recomendação**: <prosseguir | prosseguir com condições | não prosseguir>
- **Condições**: <revalidações, atualizações de registro, comunicações>
- **Gates pós-mudança**: <lista com resultado esperado e evidência exigida; escala `PASS`/`PARTIAL`/`FAIL`/`NOT_RUN`>
