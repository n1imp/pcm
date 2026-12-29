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


## Artefatos deste exemplo

Todos sintéticos e válidos contra os schemas indicados:

| Arquivo | Schema | Papel no exemplo |
|---|---|---|
| [`checkpoint-pcm-000010.json`](./checkpoint-pcm-000010.json) | `pcm-checkpoint/1.0` | Ponto de parada: gate `PARTIAL`, gate `BLOCKED`/`NOT_RUN`, bloqueio `BLK-0001` com dono |
| [`evidence-MIS-0007.json`](./evidence-MIS-0007.json) | `pcm-evidence/1.0` | `EV-0010` `PARTIAL`/`VERIFIED` e `EV-0011` `NOT_RUN`/`REPORTED` com motivo |
| [`handoff-HO-0007.json`](./handoff-HO-0007.json) | `pcm-handoff/1.0` | Transferência `SENT` aguardando aceite de quem retoma, com limites citados |

Interrupção não muda o estado da missão nem apaga o que falta: quem retoma começa conferindo baseline e checkpoint, sem depender da conversa anterior.
