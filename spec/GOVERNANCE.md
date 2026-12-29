# GOVERNANCE — Governança e autoridade

> Documento normativo. **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT** e **MAY** têm o sentido de RFC 2119.

Proprietário é a autoridade final; Controller planeja/revisa; Executor implementa/reporta evidência. Este documento transforma essa frase em regras verificáveis.

## 1. Papéis canônicos

| Papel | Valor em artefatos | Responsabilidade central |
|---|---|---|
| Proprietário | `owner` | Autorizar, priorizar, aceitar risco, decidir exceção e release |
| Controlador/Revisor (Controller) | `controller_reviewer` | Planejar a missão, revisar entrega, conferir evidência e registrar gates |
| Executor | `executor` | Implementar dentro do escopo autorizado e reportar evidência bruta |

- Papel é função na missão, não identidade permanente. Uma mesma pessoa ou agente **MAY** exercer papéis diferentes em missões diferentes.
- Na mesma missão e sobre o mesmo artefato, Executor e verificador **MUST NOT** ser o mesmo agente/pessoa: ninguém aprova o próprio trabalho.
- Todo artefato que registra decisão, transição, verificação ou resultado **MUST** indicar o papel responsável (`*_by_role` ou equivalente).
- Este documento governa papéis, não enxames: governança multiagêntica (coordenação automática entre múltiplos agentes, arbitragem, escalonamento entre agentes) está fora de escopo desta versão e **MUST NOT** ser presumida como existente ou autorizada.

## 2. Matriz de autoridade

| Ação | `owner` | `controller_reviewer` | `executor` |
|---|---|---|---|
| Propor missão | sim | sim | sim |
| Autorizar missão / mudança material de escopo | **sim (exclusivo)** | não | não |
| Definir critérios de aceitação | aprova | propõe/redige | propõe |
| Executar dentro do escopo autorizado | sim | não (salvo acumular Executor em outra missão) | sim |
| Alterar escopo durante a execução | autoriza | registra e pede autorização | **MUST NOT** sem nova autorização |
| Produzir evidência `REPORTED` | sim | sim | sim |
| Promover evidência a `VERIFIED` | sim, se não for o produtor | sim, se não for o produtor | **MUST NOT** sobre a própria evidência |
| Registrar resultado de gate | sim | sim | apenas `NOT_RUN`/`PARTIAL`/`FAIL` sobre o próprio trabalho; `PASS` exige verificador distinto |
| Aceitar missão (`ACCEPTED`) | sim | sim | não sobre a própria entrega |
| Encerrar sem aceitação (`CLOSED`) | sim | sim, com `closure_reason` | não unilateralmente |
| Conceder exceção a MUST | **sim (exclusivo)** | não | não |
| Criar tag/release | **sim (exclusivo)** | recomenda | não |
| Alterar spec/schemas do PCM | aprova | propõe/redige | propõe/redige sob missão autorizada |

## 3. Autorização

- Autorização válida **MUST** referenciar: missão e versão do texto, escopo incluído e excluído, critérios, limites (o que o Executor **MUST NOT** fazer sem voltar ao Proprietário) e validade ou condição de expiração quando aplicável.
- Silêncio, ausência de resposta, missão anterior semelhante ou urgência **MUST NOT** ser interpretados como autorização.
- Mudança material é qualquer alteração de objetivo, escopo, critério, custo/risco relevante, dados acessados ou efeitos externos. Diante de dúvida razoável, o Executor **MUST** tratar como material e parar para pedir autorização, registrando o bloqueio.
- Autorização **MAY** ser delegada pelo Proprietário de forma registrada, com limites explícitos; delegação sem registro não existe para fins de conformidade.

## 4. Revisão e independência

- O revisor confere o artefato bruto e a evidência bruta, não o resumo do Executor. Revisão baseada só em relato **MUST** ser registrada como tal e não promove evidência a `VERIFIED`.
- O revisor **MUST NOT** corrigir silenciosamente o artefato revisado para fazê-lo passar; ou devolve com achados, ou assume a autoria da correção e outro papel revisa.
- Conflito de interesse (revisor é autor, beneficiário direto ou definiu o critério que está julgando sem aprovação do Proprietário) **MUST** ser declarado; nesses casos o Proprietário decide quem revisa ou aceita o risco por escrito.

## 5. Exceções

- Exceção a qualquer MUST **MUST** ser registrada com: regra excepcionada, escopo exato, motivo, risco aceito, validade e assinatura do Proprietário (registro atribuível).
- Exceção **MUST NOT** ser genérica ("vale para tudo"), retroativa para esconder violação já ocorrida sem declarar o fato, nem transferível para outra missão sem novo registro.
- Resultado obtido sob exceção **MUST** ser apresentado com a exceção visível; `PARTIAL` sob exceção continua `PARTIAL`, nunca vira `PASS`.

## 6. Dados, segredos e privacidade

- Artefatos PCM **MUST NOT** conter segredos, credenciais, dados pessoais desnecessários ou dados privados de terceiros. Referências a sistemas externos **SHOULD** usar identificadores não sensíveis.
- Quem detecta contaminação **MUST** parar de propagá-la, avisar o Proprietário e registrar o incidente sem reproduzir o valor sensível. Remoção do histórico e rotação de segredo seguem o procedimento do projeto hospedeiro.
- Exemplos e fixtures **MUST** ser sintéticos. Dado real anonimizado só com autorização registrada do Proprietário e método de anonimização descrito.

## 7. Decisões e ADR

- Decisão arquitetural ou de processo com efeito duradouro **MUST** ser registrada em ADR (contexto, decisão, alternativas consideradas, consequências e status).
- ADR aceito só é revogado por novo ADR que o referencia; ADR **MUST NOT** ser editado para inverter a decisão original.
- Decisão sem registro não vincula missões futuras: agente novo **MAY** questioná-la, e o questionamento **MUST** ser resolvido por registro, não por memória de sessão.

## 8. Conflitos entre documentos

Em conflito: autorização do Proprietário registrada para a missão prevalece sobre preferências de guia; spec prevalece sobre `docs/`; schema prevalece sobre template; artefato mais novo e válido prevalece sobre resumo antigo. Conflito detectado **MUST** ser registrado como defeito e corrigido em missão própria ou na missão corrente se estiver dentro do escopo autorizado.

## 9. Invariantes

1. Sem autorização registrada, não há execução legítima.
2. Sem verificador distinto, não há `VERIFIED` nem `PASS` sobre o próprio trabalho.
3. Sem registro, não há exceção, delegação nem decisão vinculante.
4. Autoridade não se presume: quem não está na matriz para uma ação **MUST NOT** executá-la.
