# VALIDATION-STATUS — Estado de validação do PCM

## Objetivo

Este documento é o registro honesto do que já foi validado no PCM, do que foi validado parcialmente e do que **ainda não foi executado**. Ele existe para impedir que documentação bem escrita seja confundida com validação: descrever um mecanismo não prova que ele funciona, e intenção não é evidência.

Regra de leitura: na ausência de evidência apontada aqui, o estado é `NOT_RUN`, mesmo que o texto do método pareça completo.

## Escala de resultados

| Resultado | Significado | O que exige |
|---|---|---|
| `PASS` | Critério verificado e atendido | Evidência apontada e reproduzível |
| `PARTIAL` | Verificado em parte, com lacunas conhecidas | Lacunas, dono e próximo passo registrados |
| `FAIL` | Verificado e não atendido | Registro da falha e da decisão tomada |
| `NOT_RUN` | Não verificado | Nenhuma afirmação de conformidade pode derivar daqui |

`NOT_RUN` nunca conta como aprovação, e `PARTIAL` nunca deve ser resumido como "validado" sem as lacunas.

## Estado atual por área

| Área | Estado | Base / observação |
|---|---|---|
| Estrutura documental do método (missão, estado, papéis, gates, evidência, recuperação) | `PARTIAL` | Documentos e templates em expansão; cobertura ainda desigual entre áreas |
| Portabilidade entre sessões/agentes | `PARTIAL` | Mecanismo descrito em `docs/PORTABILITY.md`; falta exercício registrado de retomada por executor distinto |
| Gestão de mudanças | `PARTIAL` | Fluxo descrito em `docs/CHANGE-MANAGEMENT.md`; falta histórico de solicitações reais avaliadas |
| Evidência e gates | `PARTIAL` | Escala e critérios descritos em `docs/EVIDENCE.md`; aplicação sistemática ainda não demonstrada |
| Recuperação de contexto | `PARTIAL` | Procedimentos descritos em `docs/RECOVERY.md`; falta simulação registrada de perda e reconstrução |
| Ativação operacional | `NOT_RUN` | Fora do escopo atual; nenhuma ativação foi executada ou autorizada por este documento |
| Regression Guard | `NOT_RUN` | Não implementado nem exercitado; não deve ser citado como proteção existente |
| Governança multiagêntica | `NOT_RUN` | Papéis atuais são Proprietário, Controller/Revisor e Executor; coordenação entre múltiplos agentes não foi validada |
| Reprodução independente | `NOT_RUN` | Nenhum terceiro reproduziu o método apenas a partir dos registros públicos até aqui |

## Como um estado muda

1. **Definir o critério antes**: o que será verificado, em que condições e o que conta como `PASS` — registrado na missão ou na solicitação de mudança.
2. **Executar e coletar evidência**: artefatos verificáveis (commits, registros, saídas, revisões), reunidos conforme `docs/EVIDENCE.md` e `templates/evidence-manifest.json`.
3. **Revisar por papel distinto**: quem executou não declara o próprio `PASS`; o Controller/Revisor confere a evidência contra o critério.
4. **Atualizar este documento** no mesmo movimento: novo estado, data lógica do registro (commit), evidência apontada e lacunas restantes.
5. **Rebaixar quando invalidado**: mudança posterior que afete a área devolve o estado a `PARTIAL` ou `NOT_RUN` até revalidação (ver `docs/CHANGE-MANAGEMENT.md`).

## Papéis

- **Proprietário**: decide quais validações importam e aceita — ou não — operar com lacunas conhecidas.
- **Controller/Revisor**: guarda a régua; impede promoção de estado sem evidência e registra divergências.
- **Executor**: produz evidência, declara `NOT_RUN` onde não executou e nunca arredonda `PARTIAL` para cima.

## Recuperação de afirmações indevidas

Se algum documento, resumo ou apresentação afirmar validação que este registro não sustenta:

1. corrija a afirmação na origem, apontando para este documento;
2. registre a divergência no checkpoint, sem apagar o histórico;
3. trate decisões tomadas com base na afirmação como pendentes de revisão pelo Proprietário.

## Limites

- Este é um registro de estado, não um selo: ele não certifica qualidade, segurança ou aptidão para uso operacional.
- Estados `PARTIAL` refletem documentação e prática interna em construção; não equivalem a auditoria externa.
- As áreas em `NOT_RUN` permanecem fora do escopo até decisão expressa do Proprietário e validação própria; nada neste documento as antecipa.
