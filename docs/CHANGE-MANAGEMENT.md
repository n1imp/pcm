# CHANGE-MANAGEMENT — Gestão de mudanças

## Objetivo

Toda mudança relevante no PCM — de escopo, de método, de contrato ou de estado — precisa ser **proposta, avaliada, autorizada, executada e verificada** de forma rastreável. Gestão de mudanças existe para que nenhum executor altere silenciosamente as regras do jogo no meio da partida, e para que qualquer pessoa consiga reconstruir depois o que mudou, por quê, com que impacto e com qual evidência.

## O que conta como mudança

Exige registro formal (ver `templates/CHANGE-REQUEST.md`):

- alteração de objetivo, escopo ou fora de escopo de uma missão;
- alteração de papéis, autoridade ou limites de um executor;
- alteração de gates, critérios de aceite ou escala de resultados;
- alteração de contratos, schemas ou formatos de registros;
- inclusão/remoção de dependência, ferramenta ou acesso;
- qualquer mudança que invalide evidência já produzida.

Não exige solicitação formal, mas exige registro no checkpoint: correções pontuais dentro do escopo já autorizado, ajustes de redação sem efeito semântico e atualizações rotineiras de estado.

Na dúvida, trate como mudança formal. O custo de registrar é baixo; o custo de descobrir tarde que o escopo mudou é alto.

## Papéis

- **Solicitante** (qualquer papel): descreve a mudança, motivação e impacto esperado. Quem propõe não aprova a própria proposta.
- **Proprietário**: aprova mudanças de escopo, custo, risco e autoridade. É a única fonte de autorização para ampliar o que foi combinado.
- **Controller/Revisor**: avalia impacto sobre gates, evidência e registros; confirma que a mudança não quebra continuidade nem invalida entregas sem revalidação.
- **Executor**: implementa somente o que foi aprovado, na extensão aprovada; desvio durante a execução vira nova solicitação, não improviso.

## Fluxo

1. **Propor**: preencher `templates/CHANGE-REQUEST.md` com motivação, descrição, alternativas consideradas e o que acontece se nada mudar.
2. **Mapear impacto**: usar `templates/IMPACT-MAP.md` para listar arquivos, missões, gates, evidências e dependências afetados — incluindo o que **deixa** de valer.
3. **Decidir**: Proprietário aprova, rejeita ou pede ajuste; a decisão e seu fundamento ficam registrados na solicitação. Silêncio não é aprovação.
4. **Executar**: aplicar a mudança em commits identificáveis, atualizando missão/estado/decisões afetados no mesmo movimento.
5. **Revalidar**: rodar novamente os gates impactados. Evidência anterior à mudança não cobre o estado posterior a ela.
6. **Fechar**: registrar resultado, evidência nova e pendências; atualizar `STATUS.md`/estado se a mudança altera o próximo passo.

## Classificação de impacto

| Classe | Exemplo | Tratamento |
|---|---|---|
| Baixo | Redação, exemplo, link | Checkpoint; revisão leve |
| Médio | Novo template, ajuste de gate sem afrouxar critério | Solicitação + aprovação do Controller/Revisor |
| Alto | Escopo, autoridade, critério de aceite, contrato/schema | Solicitação + mapa de impacto + aprovação do Proprietário |
| Crítico | Mudança que invalida evidência ou expõe dados | Parar, registrar, decidir antes de executar; considerar reversão |

Afrouxar um gate para fazer uma entrega passar é sempre impacto alto, mesmo que a edição seja de uma linha.

## Gates da mudança

- **Autorização**: existe decisão registrada de quem tem autoridade para aquela classe de impacto?
- **Impacto mapeado**: arquivos, gates e evidências afetados estão listados, inclusive invalidações?
- **Evidência renovada**: os gates afetados foram reexecutados após a mudança, com resultado `PASS`/`PARTIAL`/`FAIL`/`NOT_RUN` registrado?
- **Continuidade preservada**: missão, estado e próximo passo continuam coerentes para o próximo executor (ver `docs/PORTABILITY.md`)?
- **Sem vazamento**: a mudança não introduziu segredos ou dados privados nos registros?

`FAIL` em autorização ou vazamento bloqueia o fechamento. `PARTIAL` exige dono e prazo registrados; `NOT_RUN` mantém a mudança aberta.

## Recuperação e reversão

- Se a mudança se mostrar errada, reverta pelo histórico versionado e registre o motivo na solicitação original; não apague o rastro da tentativa.
- Se a mudança já invalidou evidência, marque as entregas afetadas como pendentes de revalidação em vez de presumir que continuam válidas.
- Se uma mudança foi executada sem autorização, trate como incidente de processo: congele, registre, e o Proprietário decide entre ratificar, ajustar ou reverter. Ver `docs/RECOVERY.md`.

## Limites

- Este documento regula mudanças **dentro** do método e dos projetos que o adotam; ele não cria governança multiagêntica nem autoriza ativação operacional, que têm critérios próprios fora deste escopo.
- Registro formal não substitui julgamento: uma solicitação bem preenchida ainda pode ser uma má mudança, e cabe à revisão dizer isso.
- Mudanças urgentes seguem o mesmo fluxo, apenas mais rápido; urgência não dispensa autorização nem evidência.
