# LIMITATIONS — Limitações

Ativação operacional, Regression Guard efetivo, governança multiagêntica operacional e reprodução independente fora do escopo atual.

## Objetivo

Este documento delimita o que o PCM **não** faz, não prova e não autoriza no estado atual. Limitações explícitas protegem o método de ser citado além do que a evidência sustenta e protegem quem adota de confiar em garantias que ninguém deu.

## Fora do escopo atual

| Tema | Estado | O que isso significa na prática |
|---|---|---|
| Ativação operacional | Fora do escopo | Nenhum documento autoriza colocar o método — ou um projeto que o adota — em operação; essa decisão é do Proprietário, com critérios próprios |
| Regression Guard efetivo | Não implementado | Não existe mecanismo ativo que detecte regressões automaticamente; proteção contra regressão depende de gates e evidência executados por pessoas/agentes |
| Governança multiagêntica operacional | Não validada | Os papéis definidos são Proprietário, Controller/Revisor e Executor; coordenação, arbitragem e autoridade entre múltiplos agentes simultâneos não estão especificadas nem testadas |
| Reprodução independente | Não realizada | Nenhum terceiro reproduziu o método apenas a partir dos registros; portabilidade documentada não equivale a reprodução demonstrada |

O estado de validação de cada área está em `docs/VALIDATION-STATUS.md`. Se houver divergência entre uma afirmação em outro lugar e este documento, vale o registro mais restritivo até correção.

## Limitações do mecanismo

- **Documentos não executam**: missão, estado e gates só funcionam se os papéis os mantiverem. Registro desatualizado produz confiança indevida — pior que registro ausente.
- **Evidência tem alcance limitado**: ela sustenta o critério verificado, nas condições registradas; não prova ausência de defeitos fora do critério (ver `docs/EVIDENCE.md`).
- **Gates dependem de revisão real**: se quem executa também aprova, sem conferência distinta, o gate vira formalidade. O método exige separação de papéis, mas não consegue impô-la tecnicamente.
- **Continuidade não é qualidade**: retomar exatamente de onde parou não garante que o rumo estava certo; escopo e critérios continuam sendo decisão do Proprietário.
- **Custo de registro**: manter missão, estado, checkpoints e manifesto consome tempo. Em tarefas triviais e descartáveis, o custo pode superar o benefício; a decisão de aplicar o método é proporcional ao risco e à duração do trabalho.
- **Dependência de versionamento**: sem histórico confiável, recuperação e auditoria degradam para reconstrução de memória.

## Riscos conhecidos

- **Burocracia vazia**: preencher templates sem decisão real por trás. Mitigação: revisão que devolve registro sem conteúdo.
- **Falsa precisão**: `PASS` registrado sem evidência verificada. Mitigação: escala com `NOT_RUN` explícito e promoção de evidência por papel distinto.
- **Vazamento em registros**: segredos ou dados privados copiados para estado/evidência. Mitigação: saneamento antes do commit e gate de vazamento nas transferências.
- **Duas fontes de verdade**: instruções fora do repositório competindo com os registros. Mitigação: regra de que o repositório é a fonte canônica (ver `docs/PORTABILITY.md`).

## Papéis diante dos limites

- **Proprietário**: decide operar — ou não — dentro destas limitações e autoriza qualquer ampliação de escopo via `docs/CHANGE-MANAGEMENT.md`.
- **Controller/Revisor**: impede que entregas e apresentações afirmem além do validado; aponta para este documento quando necessário.
- **Executor**: declara `NOT_RUN` onde não executou, não promete proteção inexistente e registra quando um limite afeta a missão.

## Recuperação quando um limite é ultrapassado

Se algo foi operado, prometido ou publicado como se um limite não existisse: congele a afirmação ou a operação, registre a divergência no checkpoint, corrija a origem e submeta as decisões afetadas ao Proprietário. Ver `docs/RECOVERY.md`.

## Como um limite deixa de ser limite

Somente por mudança formal: critério definido antes, evidência produzida, revisão por papel distinto e atualização de `docs/VALIDATION-STATUS.md` e deste documento no mesmo movimento. Nenhum limite cai por uso repetido, entusiasmo ou passagem do tempo.
