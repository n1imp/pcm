# Spec — Especificação

> Como usar: a especificação define **o que** será entregue e **como se saberá** que foi entregue, antes da execução. Ela é a régua da revisão (`templates/review.md`): critério que não está aqui não pode ser cobrado depois, e critério vago aqui vira disputa depois. Mudança nesta spec durante a execução segue `docs/CHANGE-MANAGEMENT.md`.

## Identificação

- **Título**: <nome curto>
- **Missão relacionada**: <referência>
- **Autor (papel)**: <quem especificou>
- **Aprovador (papel)**: <Proprietário ou Controller/Revisor, conforme impacto>
- **Estado**: <rascunho | aprovada | em execução | entregue | substituída>

## Problema e objetivo

<Qual problema existe, para quem, com que evidência. Qual resultado observável esta spec busca.>

## Escopo

<O que está dentro, item a item, em linguagem verificável.>

## Fora de escopo

<O que explicitamente não será feito, mesmo que pareça relacionado. Fora de escopo vazio é sinal de spec imatura.>

## Requisitos

| ID | Requisito | Tipo | Como verificar |
|---|---|---|---|
| R1 | <comportamento ou propriedade exigida> | <funcional/não funcional/restrição> | <teste, inspeção, artefato> |

Requisito bom é observável: "rápido" não é requisito; "responde em até X nas condições Y, medido por Z" é.

## Contratos e interfaces

<Formatos, entradas, saídas, compatibilidade esperada e o que acontece em erro. Se não houver contrato, registre "nenhum" em vez de omitir.>

## Restrições e limites

- **Papéis e autoridade**: <quem pode decidir o quê durante a execução>
- **Dados**: <o que pode/não pode ser usado, registrado ou exposto; segredos e dados privados fora dos registros>
- **Ambiente/dependências**: <ferramentas, acessos e versões pressupostos>


## Conformidade PCM

- Papéis canônicos: `owner` | `controller_reviewer` | `executor`; missão relacionada como `MIS-0000` e critérios como `AC-01`, `AC-02`, …
- Requisitos normativos usam MUST / MUST NOT / SHOULD / SHOULD NOT / MAY (RFC 2119). Resultado de verificação: `PASS` | `PARTIAL` | `FAIL` | `NOT_RUN`; evidência: `REPORTED` → `VERIFIED` por papel distinto.
- Estado da spec não substitui o estado da missão (`PROPOSED` → `AUTHORIZED` → `IN_PROGRESS` → `UNDER_REVIEW` → `ACCEPTED`/`CLOSED`): spec aprovada não é autorização de execução (ver `spec/LIFECYCLE.md`).
- **Limites do método**: <o que esta entrega não prova nem autoriza — ver `docs/LIMITATIONS.md`>

## Critérios de aceite e gates

| Gate | Critério | Evidência exigida | Quem verifica |
|---|---|---|---|
| G1 | <ligado a requisito R*> | <saída bruta, artefato, hash/commit> | <papel distinto do executor> |

Resultados na escala `PASS`/`PARTIAL`/`FAIL`/`NOT_RUN` (ver `docs/EVIDENCE.md`). Defina aqui, antes, o que conta como `PARTIAL` aceitável — não depois do resultado.

## Riscos e desconhecidos

| Risco/desconhecido | Impacto se ocorrer | Como será detectado | Plano |
|---|---|---|---|
| | | | |

## Alternativas consideradas

<Abordagens rejeitadas e por quê. Decisão estrutural relevante merece ADR próprio (`templates/ADR.md`).>

## Recuperação

<Se a execução falhar ou divergir: qual é o ponto de retorno, o que é descartado, o que é preservado e quem decide. Ver `docs/RECOVERY.md`.>

## Questões abertas

| Questão | Quem decide | Bloqueia o início? |
|---|---|---|
| | | <sim/não> |

Spec com questão bloqueante aberta não está aprovada, está em rascunho — registre o estado com honestidade.
