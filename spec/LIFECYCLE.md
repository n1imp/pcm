# LIFECYCLE — Ciclo de vida

> Documento normativo. **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT** e **MAY** têm o sentido de RFC 2119.

## 1. Ciclo de vida da missão

```text
PROPOSED -> AUTHORIZED -> IN_PROGRESS -> UNDER_REVIEW -> ACCEPTED
     |            |             |              |    \-> CLOSED (partial | failed | cancelled | superseded)
     +------------+-------------+--------------+----> BLOCKED -> (retorno ao estado anterior)
```

**Encerrar não é aprovar.** `CLOSED` registra o fim administrativo da missão; só `ACCEPTED` afirma que os critérios foram atendidos e verificados.

| Estado | Significado | Quem pode colocar neste estado |
|---|---|---|
| `PROPOSED` | Missão descrita, aguardando autorização | Qualquer papel propõe; registro é do Executor ou Controlador |
| `AUTHORIZED` | Proprietário autorizou escopo, limites e critérios como escritos | Somente `owner` |
| `IN_PROGRESS` | Execução em curso dentro do escopo autorizado | `executor`, após autorização |
| `BLOCKED` | Impedimento registrado impede avanço legítimo | `executor` ou `controller_reviewer`, com motivo |
| `UNDER_REVIEW` | Entrega apresentada com evidência, aguardando conferência | `executor` apresenta; não aprova |
| `ACCEPTED` | Critérios atendidos com evidência `VERIFIED` e gates exigidos sem `FAIL`/`NOT_RUN` indevidos | `controller_reviewer` ou `owner`, nunca o autor da entrega |
| `CLOSED` | Encerrada sem aceitação plena; exige `closure_reason` | `owner` ou `controller_reviewer` com registro |

### 1.1 Transições permitidas e pré-condições

- `PROPOSED -> AUTHORIZED`: **MUST** haver objetivo, escopo incluído/excluído, critérios de aceitação verificáveis, limites de autoridade e registro de autorização do Proprietário referenciando a versão do texto autorizado. Mudança material posterior **MUST** gerar nova autorização ou nova missão.
- `AUTHORIZED -> IN_PROGRESS`: **MUST** haver baseline registrada (branch/commit ou equivalente) e `STATE.json` atualizado apontando a missão ativa.
- `IN_PROGRESS -> BLOCKED`: **MUST** registrar bloqueio com causa, impacto, o que é necessário para desbloquear e quem pode desbloquear. Bloqueio sem dono **MUST NOT** ser registrado como resolvido por passagem de tempo.
- `BLOCKED -> IN_PROGRESS` (ou retorno ao estado anterior): **MUST** registrar como o bloqueio foi removido e por quem; se a remoção mudou escopo, exige nova autorização.
- `IN_PROGRESS -> UNDER_REVIEW`: **MUST** haver manifesto de evidência cobrindo cada critério com item `REPORTED` ou registro explícito `PARTIAL`/`NOT_RUN` com motivo. Entrega sem manifesto **MUST NOT** entrar em revisão como se estivesse completa.
- `UNDER_REVIEW -> ACCEPTED`: **MUST** haver conferência independente promovendo a evidência necessária a `VERIFIED`, gates obrigatórios em `PASS` (ou exceção registrada do Proprietário) e nenhum critério em `FAIL`. `PARTIAL` em critério obrigatório impede `ACCEPTED`.
- `UNDER_REVIEW -> IN_PROGRESS`: revisão devolve com achados registrados; o Executor corrige e reapresenta. Achado **MUST NOT** ser apagado ao ser corrigido; registra-se a correção.
- `* -> CLOSED`: exige `closure_reason` em {`partial`, `failed`, `cancelled`, `superseded`} e, para `superseded`, referência à missão substituta. Missão `CLOSED` com `partial` **MUST** listar o que ficou pendente e onde isso foi registrado (nova missão, backlog ou decisão de não fazer).
- Transições fora desta lista **MUST NOT** ocorrer. Em especial: `PROPOSED -> IN_PROGRESS` (executar sem autorização), `IN_PROGRESS -> ACCEPTED` (aceitar sem revisão) e `CLOSED -> ACCEPTED` (aprovar retroativamente) são proibidas; reabertura exige nova missão referenciando a anterior.

### 1.2 Registro de transição

Toda transição **MUST** registrar: estado anterior, estado novo, papel responsável, instante (ISO 8601 com fuso ou UTC), motivo e referência à evidência ou autorização que a sustenta. O histórico de transições é append-only.

Os schemas impõem mecanicamente os pares permitidos da seção 1: não há `PROPOSED` → `ACCEPTED` direto. No estado do projeto, `READY` (sem missão ativa) exige `next: DEFINE_MISSION`; `EXECUTE`/`REVIEW` só com missão ativa.

## 2. Ciclo de vida do estado (`STATE.json`)

Estados do projeto: `READY` (sem missão ativa, pronto para definir/autorizar), `ACTIVE` (missão `IN_PROGRESS` ou `UNDER_REVIEW`), `BLOCKED` (missão ativa bloqueada ou bloqueio de projeto), `PAUSED` (pausa deliberada registrada pelo Proprietário) e `ARCHIVED` (projeto encerrado; somente leitura).

- `STATE.json` **MUST** ser atualizado na mesma operação que muda a missão ativa, o checkpoint vigente ou os bloqueios — nunca "depois".
- `next` **MUST** indicar a próxima ação legítima (ex.: `DEFINE_MISSION`, `AWAIT_AUTHORIZATION`, `EXECUTE`, `REVIEW`, `UNBLOCK`), nunca uma ação que exija autorização ainda não concedida como se ela existisse.
- Projeto `ARCHIVED` **MUST NOT** receber novas missões sem decisão registrada de reativação do Proprietário.

## 3. Checkpoint

Checkpoint é fotografia verificável do estado em um instante. Nasce `VALID` quando registrado com baseline e evidência; torna-se `SUPERSEDED` quando um checkpoint mais novo o substitui como vigente; torna-se `INVALID` se for descoberto que sua baseline ou evidência não corresponde à realidade. Checkpoint `INVALID` **MUST** gerar registro de impacto: o que foi decidido com base nele e o que precisa ser reverificado. Checkpoint nunca é editado; corrige-se com novo checkpoint.

## 4. Evidência

Item de evidência nasce `REPORTED` (relatado por quem produziu) e só vira `VERIFIED` após conferência por papel distinto do produtor, sobre o artefato bruto, nas condições registradas. Se a conferência reprova, o resultado é `FAIL` e o item permanece `REPORTED` com o achado registrado — **MUST NOT** ser promovido nem apagado. Evidência tem validade: mudança na baseline, no ambiente ou no critério pode torná-la obsoleta; evidência obsoleta **MUST** ser marcada e substituída, não reutilizada silenciosamente. Semântica completa em `spec/CONTRACTS.md`.

## 5. Handoff

Handoff nasce `PREPARED`, é `SENT` ao destinatário (sessão ou agente seguinte) e só se completa com `ACCEPTED` por quem recebe, após conferir que consegue retomar o trabalho só com os artefatos. Se quem recebe não consegue retomar, registra `REJECTED` com as lacunas; o emissor (ou o Controlador) corrige com novo handoff. Handoff substituído vira `SUPERSEDED`; handoff cuja baseline mudou materialmente antes do aceite **MUST** ser tratado como expirado e refeito.

## 6. Interrupção e retomada

Interrupção (fim de sessão, troca de agente, falha de ferramenta) **MUST NOT** mudar o estado da missão por si só: missão `IN_PROGRESS` interrompida continua `IN_PROGRESS`, com checkpoint e handoff registrando onde parou, o que está verificado, o que está apenas relatado e qual é o próximo passo autorizado. Retomada **MUST** começar pela leitura de `STATE.json`, do último checkpoint válido e do handoff vigente, e pela conferência de que a baseline continua a mesma; divergência de baseline **MUST** ser registrada antes de qualquer nova alteração.

## 7. Invariantes

1. Nenhuma missão executa sem passar por `AUTHORIZED`.
2. Nenhuma missão é `ACCEPTED` pelo próprio autor da entrega.
3. `PARTIAL`, `FAIL` e `NOT_RUN` nunca são reescritos como `PASS` em nenhuma transição ou resumo.
4. Estado terminal (`ACCEPTED`/`CLOSED`) é final; continuação é nova missão.
5. Toda transição é atribuível (papel + instante + motivo) e o histórico é append-only.
