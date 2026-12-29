# Exemplo: missão interrompida

Este é um exemplo **sintético** de como registrar uma missão do PCM que foi interrompida antes de atingir seu critério de aceitação. Nomes e situações são fictícios.

## Cenário

Uma missão fictícia deveria produzir e verificar um artefato, mas foi interrompida por falta de uma entrada necessária para concluir a verificação.

## Registro ilustrativo

- **Objetivo:** produzir o artefato e verificar o resultado contra o critério de aceitação.
- **Progresso:** artefato parcialmente preparado; verificação não concluída.
- **Bloqueio:** entrada necessária indisponível no momento da execução.
- **Status:** `BLOCKED`
- **Resultado parcial:** `PARTIAL` — o trabalho feito até a interrupção é registrado como parcial, sem presumir o restante.

## Sem promoção

Uma missão `BLOCKED` ou com resultado `PARTIAL` **não é promovida** a concluída:

- o status não é convertido em `PASS`;
- o progresso parcial não é tratado como entrega completa;
- a retomada exige resolver o bloqueio e verificar novamente o critério de aceitação;
- até lá, qualquer relatório deve manter explicitamente `BLOCKED`/`PARTIAL` e a causa da interrupção.

> Este exemplo ilustra o registro esperado. Ele não é evidência de uma execução real nem de ativação operacional do PCM.
