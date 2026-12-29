# GATES — Gates de verificação

> Documento normativo. **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT** e **MAY** têm o sentido de RFC 2119.

`PASS` / `PARTIAL` / `FAIL` / `NOT_RUN`; ausente = `NOT_ESTABLISHED`, conflitante = `PARTIAL`, sem evidência = `NOT_ACTIVATED`, fora da autorização = `BLOCKED`.

## 1. O que é um gate

Gate é uma verificação nomeada, com critério de aprovação definido **antes** da execução, cuja função é impedir que uma transição (aceitar missão, fechar checkpoint, publicar release, aceitar handoff) ocorra sem a evidência exigida. Gate sem critério prévio **MUST NOT** ser declarado `PASS` retroativamente: primeiro define-se o critério, depois verifica-se.

Todo gate registrado **MUST** conter: `id`/nome, o que verifica, critério de aprovação, se é obrigatório (`required`), resultado, evidência que o sustenta, papel que registrou o resultado e instante.

## 2. Resultados

| Resultado | Significado | Efeito |
|---|---|---|
| `PASS` | Critério atendido integralmente, com evidência conferida por papel distinto do produtor quando o gate é obrigatório | Permite a transição que ele guarda |
| `PARTIAL` | Critério atendido em parte, ou evidência conflitante/incompleta | **Não** permite a transição como se fosse `PASS`; exige registro do que falta e decisão explícita (corrigir, fechar como parcial ou exceção do Proprietário) |
| `FAIL` | Critério verificado e não atendido | Bloqueia a transição; exige correção e nova verificação |
| `NOT_RUN` | Verificação não executada, com motivo registrado | Equivale a ausência de prova: bloqueia transição que exige o gate, salvo exceção registrada |

Regras:

- **PARTIAL não vira PASS** em resumo, agregação, apresentação ou transição. Quem resume **MUST** preservar o resultado mais fraco relevante.
- `NOT_RUN` sem motivo é registro defeituoso. Motivos típicos: ambiente indisponível, dependência externa, fora do escopo autorizado, aguardando autorização.
- Resultado **MUST** ser atribuível: papel + instante + evidência. Resultado anônimo ou sem evidência não sustenta transição.
- Executor **MUST NOT** registrar `PASS` em gate obrigatório sobre o próprio trabalho; pode registrar `PARTIAL`, `FAIL` ou `NOT_RUN` e apresentar a evidência para conferência.

## 3. Estados de estabelecimento do gate

Além do resultado, um gate pode estar em um estado de estabelecimento que explica por que ainda não há resultado válido:

| Estado | Significado |
|---|---|
| `NOT_ESTABLISHED` | Gate ausente: a verificação sequer foi definida para este projeto/missão. Ausência **MUST NOT** ser tratada como aprovação |
| `NOT_ACTIVATED` | Gate definido, mas sem evidência produzida: ainda não pode ser julgado |
| `BLOCKED` | Gate fora da autorização vigente ou impedido por bloqueio registrado; executá-lo exigiria nova autorização ou remoção do bloqueio |
| (com resultado) | Gate estabelecido, ativado e julgado: vale `PASS`/`PARTIAL`/`FAIL`/`NOT_RUN` |

Evidência conflitante sobre o mesmo critério **MUST** resultar em `PARTIAL` (nunca em escolha silenciosa da evidência favorável), até que o conflito seja resolvido e registrado.

## 4. Agregação

- O resultado agregado de um conjunto de gates obrigatórios é o **mais fraco** deles, na ordem de gravidade: `FAIL` > `NOT_RUN`/`NOT_ACTIVATED`/`NOT_ESTABLISHED`/`BLOCKED` > `PARTIAL` > `PASS`. Ou seja: qualquer `FAIL` torna o conjunto `FAIL`; sem `FAIL`, qualquer ausência de prova impede `PASS`; sem ausência, qualquer `PARTIAL` torna o conjunto `PARTIAL`; `PASS` agregado exige todos os obrigatórios em `PASS`.
- Gates opcionais (`required: false`) **MUST** ser reportados, mas não bloqueiam a transição; seu `FAIL`/`PARTIAL` **MUST** aparecer no resumo, não ser omitido.
- Média, percentual ou "maioria aprovou" **MUST NOT** substituir a agregação pelo mais fraco para gates obrigatórios.

## 5. Gates mínimos por transição

| Transição | Gates obrigatórios mínimos |
|---|---|
| `PROPOSED -> AUTHORIZED` | Missão completa (escopo, critérios verificáveis, limites) e autorização registrada do Proprietário |
| `IN_PROGRESS -> UNDER_REVIEW` | Manifesto de evidência cobrindo todos os critérios; checkpoint e `STATE.json` consistentes |
| `UNDER_REVIEW -> ACCEPTED` | Critérios obrigatórios com evidência `VERIFIED` e resultado `PASS`; nenhum gate obrigatório em `FAIL`/`NOT_RUN`/`PARTIAL` sem exceção registrada |
| Aceite de handoff | Destinatário reconstrói o contexto só com os artefatos; baseline conferida |
| Tag/release | Spec, schemas, templates, starter e exemplos consistentes; changelog atualizado; autorização do Proprietário |

Projetos **MAY** definir gates adicionais (testes, segurança, acessibilidade, desempenho), desde que definidos antes da execução e registrados com critério. Este documento **MUST NOT** ser lido como ativação de automação: gate é registro e decisão; ferramenta que o executa é escolha do projeto hospedeiro. Em especial, nenhum gate desta spec ativa, por si só, Regression Guard ou ativação operacional automática.

## 6. Reexecução e validade

- Gate reexecutado gera novo registro; o anterior **MUST NOT** ser apagado. O vigente é o mais recente válido para aquela baseline.
- Mudança de baseline, ambiente ou critério invalida `PASS` anterior para nova decisão: o gate volta a `NOT_ACTIVATED` até nova evidência, ou é registrado `NOT_RUN` com o motivo.
- `FAIL` corrigido exige nova evidência e nova conferência; declarar "corrigido" sem reverificação mantém o gate em `FAIL` para fins de transição.

## 7. Invariantes

1. Sem critério prévio, sem `PASS`.
2. Sem evidência conferida, sem `PASS` em gate obrigatório.
3. Agregado nunca é mais forte que o gate obrigatório mais fraco.
4. Ausência de gate (`NOT_ESTABLISHED`) nunca é aprovação.
