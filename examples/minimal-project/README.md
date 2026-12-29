# Exemplo: projeto mínimo

Este é um exemplo **sintético** do PCM. Todos os nomes, artefatos e resultados abaixo são fictícios e servem apenas para ilustrar o formato esperado. Nenhum dado real de projeto, pessoa ou credencial é usado.

## Cenário

Um projeto fictício precisa produzir um artefato de texto simples e registrar a verificação desse artefato.

## Artefato

O artefato de exemplo é [`sample-artifact.txt`](./sample-artifact.txt), cujo conteúdo é:

```text
hello pcm
```

## Missão ilustrativa

- **Objetivo:** produzir `sample-artifact.txt` contendo exatamente `hello pcm`.
- **Critério de aceitação:** o conteúdo do arquivo corresponde ao texto esperado.
- **Verificação:** conferência do conteúdo do arquivo contra o critério de aceitação.

## Resultado ilustrativo

- **Status:** `PASS` (ilustrativo)

> O `PASS` acima é apenas ilustrativo: ele mostra como um resultado aprovado seria registrado. Ele não é evidência de uma execução real, de ativação operacional do PCM nem de reprodução independente.


## Artefatos deste exemplo

Todos sintéticos e válidos contra os schemas indicados:

| Arquivo | Schema | Papel no exemplo |
|---|---|---|
| [`.pcm/STATE.json`](./.pcm/STATE.json) | `pcm-state/1.0` | Projeto `READY`, sem missão ativa, próximo passo `DEFINE_MISSION` |
| [`mission-MIS-0001.json`](./mission-MIS-0001.json) | `pcm-mission/1.0` | Missão autorizada, executada, revisada e `ACCEPTED`, com transições registradas |
| [`evidence-MIS-0001.json`](./evidence-MIS-0001.json) | `pcm-evidence/1.0` | `EV-0001` com resultado `PASS` e status `VERIFIED` por papel distinto do produtor |
| [`checkpoint-pcm-000002.json`](./checkpoint-pcm-000002.json) | `pcm-checkpoint/1.0` | Checkpoint `VALID` com gate obrigatório `PASS` e próximo passo autorizado |
| [`sample-artifact.txt`](./sample-artifact.txt) | — | Artefato bruto conferido (`hello pcm`) |

Leitura sugerida: missão → evidência → checkpoint → STATE. Note que quem produziu a evidência (`executor`) não é quem a verificou (`controller_reviewer`), e que o `PASS` só aparece depois dessa conferência.
