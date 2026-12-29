# Papéis — PCM

## Proprietário

É a autoridade final do projeto.

- Define o objetivo e as prioridades.
- Autoriza cada missão antes de sua execução.
- Aprova mudanças de escopo, decisões relevantes e a conclusão de checkpoints.
- Pode interromper, redirecionar ou cancelar uma missão a qualquer momento.

## Controller/Revisor

Coordena o fluxo e revisa o trabalho antes de apresentá-lo ao Proprietário.

- Transforma o objetivo autorizado em uma missão com escopo, limites e critérios de aceite claros.
- Acompanha o estado do projeto em `.pcm/STATE.json` (fonte canônica; `STATUS.md` e `.pcm/STATE.md` são apenas resumos derivados).
- Revisa evidências e classifica o resultado como `PASS`, `PARTIAL`, `FAIL` ou `NOT_RUN`; não verifica evidência que ele próprio produziu.
- Não amplia o escopo nem autoriza a própria missão: a autorização é do Proprietário.

## Executor

Executa somente a missão autorizada, dentro do escopo definido.

- Segue os critérios de aceite e respeita o que está fora de escopo.
- Produz as evidências esperadas e relata bloqueios assim que surgirem.
- Não toma decisões reservadas ao Proprietário e não inicia a próxima missão sem nova autorização.
- Registra o resultado de forma factual, incluindo o que não foi concluído.
