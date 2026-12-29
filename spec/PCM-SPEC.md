# PCM-SPEC — Project Continuity Mechanism

> Documento normativo principal do PCM `pcm/1.0`. **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT** e **MAY** têm o sentido de RFC 2119. Em conflito entre este documento e um guia em `docs/`, prevalece a spec; em conflito entre documentos de `spec/`, prevalece o mais específico para o tema, e o conflito **MUST** ser registrado como defeito de spec.

## 1. Definição e escopo

O PCM é um subsistema portátil de continuidade, governança e execução assistida por IA, instalável em qualquer projeto por meio de arquivos versionados (`.pcm/`), sem depender de memória de sessão, de fornecedor de modelo ou de ferramenta específica.

O PCM define: entidades e seus artefatos, ciclo de vida, autoridade por papel, contratos entre papéis, gates de verificação, evidência e versionamento. O PCM **MUST NOT** ser confundido com: gerenciador de tarefas, sistema de CI, cofre de segredos ou substituto da revisão humana. Ele registra e condiciona o trabalho; não executa o trabalho do projeto hospedeiro.

Fora de escopo desta versão (e **MUST NOT** ser inferido como existente): ativação operacional automática, Regression Guard, governança multiagêntica e reprodução independente. Esses temas só entram por spec própria aprovada pelo Proprietário.

## 2. Princípios normativos

1. **Proprietário autoriza.** Nenhuma missão começa, muda de escopo de forma material ou é encerrada sem autorização do Proprietário registrada em artefato. Executor **MUST NOT** presumir autorização a partir de silêncio, de missão anterior ou de semelhança de escopo.
2. **Ninguém aprova o próprio trabalho.** Quem produziu um artefato **MUST NOT** ser quem o marca como verificado ou aprovado. Verificação exige papel distinto (Controlador/Revisor) ou o Proprietário.
3. **PARTIAL não vira PASS.** Resultado parcial, evidência incompleta ou gate não executado **MUST NOT** ser reescrito, resumido ou agregado como sucesso. Os resultados possíveis são apenas `PASS`, `PARTIAL`, `FAIL` e `NOT_RUN` (ver `spec/GATES.md`).
4. **Estado recuperável.** A qualquer momento, um agente novo, lendo apenas os artefatos versionados, **MUST** conseguir determinar: onde o projeto está, qual é a missão ativa, o que já foi verificado, o que está bloqueado e qual é o próximo passo autorizado. Se isso não for possível, o estado está defeituoso e **MUST** ser corrigido antes de nova execução.
5. **Evidência bruta.** Toda afirmação de conclusão **MUST** apontar para evidência inspecionável (artefato, commit, saída de teste, registro de revisão), não para relato. Relato sem evidência é `REPORTED`; só após conferência independente vira `VERIFIED` (ver `spec/CONTRACTS.md`).
6. **Segredos fora do repo.** Credenciais, tokens, dados pessoais e dados privados de terceiros **MUST NOT** entrar em nenhum artefato PCM. Artefato contaminado **MUST** ser tratado como incidente: remover, rotacionar o segredo e registrar o ocorrido sem reproduzir o valor.
7. **Histórico não se reescreve.** Checkpoint, evidência e handoff emitidos são imutáveis; correção gera novo artefato referenciando o anterior.

## 3. Entidades

| Entidade | Artefato canônico | Schema | Função |
|---|---|---|---|
| Projeto | `.pcm/PROJECT.md` + `.pcm/STATE.json` | `pcm-state/1.0` | Identidade, objetivo e estado vigente |
| Missão | arquivo de missão (template `templates/mission.json` / `MISSION.md`) | `pcm-mission/1.0` | Unidade autorizada de trabalho com escopo e critérios |
| Spec | documentos em `spec/` do projeto hospedeiro ou ADR | — | Regras e decisões que a missão deve obedecer |
| ADR | `templates/ADR.md` instanciado | — | Decisão arquitetural com alternativas e consequências |
| Checkpoint | `templates/checkpoint.json` instanciado | `pcm-checkpoint/1.0` | Ponto verificável de estado em um instante |
| Evidência | manifesto `templates/evidence-manifest.json` | `pcm-evidence/1.0` | Itens que sustentam cada critério, com status e resultado |
| Handoff | `templates/handoff.json` instanciado | `pcm-handoff/1.0` | Transferência de contexto entre sessões ou agentes |
| Gate | registro dentro de checkpoint/evidência | — | Verificação nomeada com resultado `PASS`/`PARTIAL`/`FAIL`/`NOT_RUN` |

- Toda entidade JSON **MUST** declarar `schema` com nome e versão (ver `spec/VERSIONING.md`).
- Identificadores **MUST** ser estáveis, únicos no projeto e nunca reutilizados. Formatos recomendados: missão `MIS-0001`, checkpoint `pcm-000001`, evidência `EV-0001`, handoff `HO-0001`.
- Referências entre entidades **MUST** usar o identificador, não apenas o nome do arquivo, e **SHOULD** incluir a referência de estado (branch/commit) quando a precisão importar.

## 4. Papéis e autoridade (resumo)

Papéis canônicos: `owner` (Proprietário), `controller_reviewer` (Controlador/Revisor) e `executor` (Executor). A matriz completa de autoridade está em `spec/GOVERNANCE.md`. Regras mínimas:

- Só o Proprietário autoriza missão, mudança material de escopo, release/tag e exceção a MUST.
- O Executor produz artefatos e evidência `REPORTED`; **MUST NOT** verificar o próprio trabalho nem declarar gate `PASS` sobre ele.
- O Controlador/Revisor confere evidência, promove `REPORTED` → `VERIFIED` quando cabível e registra resultado de gate; **MUST NOT** alterar o artefato revisado para fazê-lo passar.
- Uma mesma pessoa ou agente **MAY** acumular papéis em missões diferentes, mas **MUST NOT** acumular Executor e verificador na mesma missão sobre o mesmo artefato.

## 5. Ciclo de vida (resumo)

Estados e transições completos estão em `spec/LIFECYCLE.md`. Em resumo: missão nasce `PROPOSED`, só vira `AUTHORIZED` com autorização registrada do Proprietário sobre escopo e critérios completos, executa em `IN_PROGRESS`, pode ir a `BLOCKED` ou `UNDER_REVIEW`, e só chega a `ACCEPTED` com critérios atendidos por evidência `VERIFIED` e gates obrigatórios sem `FAIL`/`NOT_RUN`/`PARTIAL` indevidos. Encerrar sem aceitação plena é `CLOSED` com `closure_reason` — encerrar não é aprovar, e `PARTIAL` nunca é reescrito como concluído.

## 6. Invariantes globais

1. No máximo uma missão `IN_PROGRESS` por projeto, salvo autorização expressa registrada indicando missões paralelas e seus limites.
2. `STATE.json` **MUST** refletir a missão ativa, o último checkpoint válido e os bloqueios vigentes; divergência entre STATE e artefatos é defeito e bloqueia nova execução até reconciliação.
3. Todo critério de aceitação **MUST** ter pelo menos um item de evidência ou um registro explícito `NOT_RUN`/`PARTIAL` com motivo.
4. Nenhum gate obrigatório pode estar `FAIL`, `NOT_RUN` ou `PARTIAL` em missão declarada `ACCEPTED`, salvo exceção registrada do Proprietário.
5. Toda transição de estado **MUST** ser atribuível a um papel e a um instante (data/hora com fuso ou UTC).
6. Artefato sem `schema` válido ou fora do schema declarado **MUST NOT** ser usado como base de decisão.
7. Exceção a qualquer MUST **MUST** ser registrada com autor (Proprietário), escopo, motivo e validade; exceção não registrada não existe.

## 7. Conformidade

Um projeto declara conformidade com `pcm/1.0` quando: possui `.pcm/PROJECT.md`, `.pcm/PROTOCOL.md`, `.pcm/ROLES.md` e `.pcm/STATE.json` válidos; suas missões seguem `pcm-mission/1.0`; checkpoints, evidências e handoffs seguem os schemas correspondentes; e as invariantes da seção 6 são respeitadas. Conformidade parcial **MUST** ser declarada como parcial, listando o que falta — nunca como conformidade plena.

## 8. Documentos normativos relacionados

- `spec/LIFECYCLE.md` — estados e transições.
- `spec/GOVERNANCE.md` — papéis, autoridade e exceções.
- `spec/CONTRACTS.md` — contratos entre papéis e semântica da evidência.
- `spec/GATES.md` — gates, resultados e agregação.
- `spec/VERSIONING.md` — versões, compatibilidade e tags.
- `schemas/` — schemas JSON das entidades; `templates/` — modelos instanciáveis; `starter/.pcm/` — ponto de partida; `examples/` — exemplos sintéticos.
