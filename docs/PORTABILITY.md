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
| Objetivo, escopo e fora de escopo | Missão (`pcm-mission/1.0`) | Impede reabrir o que já foi decidido |
| Estado atual e próximo passo | `.pcm/STATE.json` (fonte canônica; `STATUS.md`/`.pcm/STATE.md` são só resumos derivados) | Permite retomar sem redescobrir o ponto de parada |
| Decisões e alternativas rejeitadas | ADR | Evita repetir discussões encerradas |
| Papéis e autoridade | `.pcm/ROLES.md` | Define quem decide, quem executa, quem revisa |
| Evidência de cada entrega | Manifesto de evidência (`pcm-evidence/1.0`) | Sustenta gates sem confiar em afirmações |
| Riscos, bloqueios e pendências | Checkpoint (`pcm-checkpoint/1.0`) / handoff (`pcm-handoff/1.0`) | Torna visível o que pode travar a retomada |
| Critérios de aceite e gates | Missão e `docs/EVIDENCE.md` | Dá ao revisor uma régua estável |

## O que não viaja

- **Segredos e dados privados**: credenciais, tokens, dados pessoais e conteúdo confidencial nunca entram nos registros de continuidade. Referencie onde o acesso é concedido, sem copiar o segredo.
- **Contexto implícito**: "como combinamos" sem registro não é portável. Se importa, escreva.
- **Estado de ferramenta**: abas abertas, caches e sessões locais não são estado do projeto.
- **Afirmações sem evidência**: "está pronto" sem artefato verificável não transfere confiança, só opinião.

## Papéis na transferência

- **Proprietário**: autoriza a troca de executor/ferramenta, confirma escopo e resolve decisões que só ele pode tomar.
- **Controller/Revisor**: confere se o pacote de continuidade está completo e íntegro antes da retomada; não verifica evidência que ele próprio produziu.
- **Executor que sai**: atualiza `.pcm/STATE.json`, evidência e próximo passo; registra bloqueios e o que **não** foi feito (`NOT_RUN`).
- **Executor que entra**: lê os registros canônicos antes de agir, confirma entendimento do próximo passo e reporta divergências em vez de resolvê-las em silêncio. Handoff `ACCEPTED` nunca tem `acceptance.result: FAIL`.

## Procedimento

1. **Congelar**: o executor que sai para de alterar o projeto e registra o ponto exato de parada (commit/branch).
2. **Inventariar**: listar missão vigente, estado, decisões abertas, evidências e pendências.
3. **Sanear**: remover segredos/dados privados dos registros; substituir afirmações por referências a artefatos.
4. **Transferir**: entregar acesso ao repositório e ao handoff. Nada essencial pode depender de canal lateral.
5. **Retomar**: o executor que entra lê missão → `.pcm/STATE.json` → último checkpoint → evidência, nessa ordem.
6. **Verificar**: o Controller/Revisor aplica os gates abaixo antes de autorizar trabalho novo.

## Gates de portabilidade

| Gate | Pergunta | Evidência mínima |
|---|---|---|
| Estado legível | Um recém-chegado sabe onde parou e qual é o próximo passo? | `.pcm/STATE.json` atualizado e resumos derivados conferindo com ele |
| Decisões rastreáveis | Toda decisão vigente aponta para missão ou ADR? | Links/IDs nos registros |
| Evidência presente | Cada entrega declarada tem artefato verificável? | Manifesto de evidência completo |
| Sem vazamento | Nenhum segredo ou dado privado nos registros? | Revisão do diff do handoff |
| Autoridade clara | Papéis e limites do novo executor estão escritos? | `.pcm/ROLES.md` + missão |

Resultados seguem a escala do PCM: `PASS`, `PARTIAL`, `FAIL`, `NOT_RUN`. Gate `BLOCKED` nunca é `PASS`. `PARTIAL` exige registrar o que falta e quem aceitou a lacuna.

## Recuperação quando algo não confere

Se estado, missão e evidência divergirem, não retome sobre a divergência: siga `docs/RECOVERY.md` — congele, ache o último checkpoint válido, compare, reporte e só reconstrua o estado com decisão de quem tem autoridade. Resumo divergente do `STATE.json` se corrige no resumo.

## Limites

- Portabilidade de registros não garante equivalência de comportamento entre agentes ou ferramentas.
- Este documento não declara reprodução independente validada nem governança multiagêntica; essas validações estão fora do escopo atual (ver `STATUS.md`).
