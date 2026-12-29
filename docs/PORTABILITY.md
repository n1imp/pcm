# PORTABILITY — Portabilidade entre agentes, sessões e ferramentas

## Objetivo

Portabilidade é a capacidade de interromper o trabalho em uma sessão, agente ou ferramenta e retomá-lo em outra **sem depender da memória da conversa anterior**. No PCM, quem carrega a continuidade é o repositório: missão, estado, decisões, evidência e próximo passo vivem em arquivos versionados, legíveis por qualquer executor que receba acesso ao projeto.

Este documento descreve o que precisa viajar, quem faz o quê na transferência, quais gates confirmam que a retomada é segura e o que fazer quando algo não confere. Ele **não** declara reprodução independente validada nem ativa operação alguma: descreve o mecanismo e seus critérios de verificação.

## Princípio

> Se a informação só existe na conversa, ela não existe para o próximo executor.

Toda decisão que afeta escopo, custo, risco ou aceitação precisa estar registrada em arquivo antes de a sessão terminar. Resumos de conversa podem ajudar a navegar, mas nunca substituem os registros do repositório.

## O que viaja (e onde mora)

| Informação | Registro canônico | Por que precisa viajar |
|---|---|---|
| Objetivo, escopo e fora de escopo | Missão (`templates/MISSION.md`) | Impede reabrir o que já foi decidido |
| Estado atual e próximo passo | `STATUS.md` / `.pcm/STATE.md` | Permite retomar sem redescobrir o ponto de parada |
| Decisões e alternativas rejeitadas | ADR (`templates/ADR.md`) | Evita repetir discussões encerradas |
| Papéis e autoridade | `.pcm/ROLES.md` | Define quem decide, quem executa, quem revisa |
| Evidência de cada entrega | Manifesto de evidência (`templates/evidence-manifest.json`) | Sustenta gates sem confiar em afirmações |
| Riscos, bloqueios e pendências | Checkpoint (`templates/checkpoint.json`) / handoff (`templates/handoff.json`) | Torna visível o que pode travar a retomada |
| Critérios de aceite e gates | Missão e `docs/EVIDENCE.md` | Dá ao revisor uma régua estável |

## O que não viaja

- **Segredos e dados privados**: credenciais, tokens, dados pessoais e conteúdo confidencial nunca entram nos registros de continuidade. Referencie onde o acesso é concedido, sem copiar o segredo.
- **Contexto implícito**: "como combinamos" sem registro não é portável. Se importa, escreva.
- **Estado de ferramenta**: abas abertas, caches e sessões locais não são estado do projeto.
- **Afirmações sem evidência**: "está pronto" sem artefato verificável não transfere confiança, só opinião.

## Papéis na transferência

- **Proprietário**: autoriza a troca de executor/ferramenta, confirma escopo e resolve decisões que só ele pode tomar.
- **Controller/Revisor**: confere se o pacote de continuidade está completo e íntegro antes da retomada; registra o resultado do gate.
- **Executor que sai**: atualiza estado, evidência e próximo passo; registra bloqueios e o que **não** foi feito.
- **Executor que entra**: lê os registros canônicos antes de agir, confirma entendimento do próximo passo e só então executa. Divergência entre registros é bloqueio, não licença para improvisar.

## Procedimento

1. **Congelar**: o executor que sai para de alterar o projeto e registra o ponto exato de parada (commit, arquivos tocados, testes executados ou `NOT_RUN`).
2. **Inventariar**: listar missão vigente, estado, decisões abertas, evidências e pendências, usando `templates/handoff.json`.
3. **Sanear**: remover segredos/dados privados dos registros; substituir afirmações por referências a evidência.
4. **Transferir**: entregar acesso ao repositório e ao handoff. Nada essencial pode depender de canal fora do repositório.
5. **Retomar**: o executor que entra lê missão → estado → último checkpoint → evidência, nessa ordem, e declara o próximo passo que entendeu.
6. **Verificar**: o Controller/Revisor aplica os gates abaixo antes de autorizar trabalho novo.

## Gates de portabilidade

| Gate | Pergunta | Evidência mínima |
|---|---|---|
| Estado legível | Um recém-chegado sabe onde parou e qual é o próximo passo? | `STATUS.md`/estado atualizados no último commit |
| Decisões rastreáveis | Toda decisão vigente aponta para missão ou ADR? | Links/IDs nos registros |
| Evidência presente | Cada entrega declarada tem artefato verificável? | Manifesto de evidência completo |
| Sem vazamento | Nenhum segredo ou dado privado nos registros? | Revisão do diff do handoff |
| Autoridade clara | Papéis e limites do novo executor estão escritos? | `.pcm/ROLES.md` + missão |

Resultados seguem a escala do PCM: `PASS`, `PARTIAL`, `FAIL`, `NOT_RUN`. `PARTIAL` exige registrar o que falta e quem resolve; `FAIL` bloqueia a retomada até correção; `NOT_RUN` nunca conta como aprovação.

## Recuperação quando algo não confere

- **Registros divergentes** (estado diz uma coisa, evidência outra): pare, registre a divergência no checkpoint e peça decisão ao Controller/Revisor ou Proprietário. Não escolha silenciosamente uma versão.
- **Contexto perdido** (sessão caiu sem handoff): reconstrua a partir do último commit e da evidência; marque como `NOT_RUN` tudo o que não puder ser confirmado e revalide antes de avançar. Ver `docs/RECOVERY.md`.
- **Acesso faltando**: registre o bloqueio com o que falta e de quem depende; não contorne com cópias informais de dados.
- **Escopo ambíguo na retomada**: volte à missão; se ela não responde, é decisão do Proprietário, não do executor.

## Limites

- Portabilidade de registros **não** é garantia de resultado idêntico entre agentes ou ferramentas; ela garante que o ponto de partida, as regras e a evidência são os mesmos.
- Este documento não valida reprodução independente por terceiros nem autoriza ativação operacional; esses marcos têm critérios próprios e permanecem fora do escopo aqui.
- Arquivos desatualizados degradam a portabilidade silenciosamente: estado velho é pior que estado ausente, porque induz confiança indevida.
