# Status do PCM (resumo)

> **Resumo público derivado.** A fonte canônica do estado é
> [`.pcm/STATE.json`](./.pcm/STATE.json) (`pcm-state/1.0`); `.pcm/STATE.md`
> é o resumo legível equivalente. Em divergência, vale o `STATE.json`.

- **Versão publicada:** `v0.1.0`. A `main` contém trabalho posterior
  (PUB-07 e PUB-08) **sem nova tag**.
- **Estado canônico:** `READY`, sem missão ativa, sem bloqueios,
  próximo passo `DEFINE_MISSION` (ver `.pcm/STATE.json`).

## Disponível

Estão disponíveis neste repositório:

- o protocolo do PCM;
- a especificação (spec), incluindo `spec/CONFORMANCE.md`;
- os gates de verificação;
- os schemas `pcm-*/1.0` em `schemas/`;
- os templates em `templates/`;
- o starter em `starter/.pcm/`;
- os exemplos em `examples/`, com matriz de rastreabilidade em `examples/README.md`.

## Consolidação PUB-08 (na `main`, sem nova tag)

- Schemas passam a impor as invariantes já normativas: missão `ACCEPTED`
  exige histórico; evidência `VERIFIED` não é verificada pelo produtor;
  gate `BLOCKED` nunca é `PASS`; handoff `ACCEPTED` nunca é `FAIL`.
- Estado canônico único em `.pcm/STATE.json`; este arquivo é só resumo.
- Instalação e recuperação autocontidas (`docs/INSTALLATION.md`,
  `docs/RECOVERY.md`).
- Rastreabilidade dos exemplos completada; `CHANGELOG.md` atualizado.

## Fora do escopo atual

Não fazem parte do escopo atual e não devem ser presumidos como disponíveis:

- ativação operacional;
- Regression Guard;
- governança multiagêntica;
- reprodução independente.

## Observação

A presença de protocolo, especificação, gates, templates, starter e exemplos
não equivale à ativação operacional do PCM em um projeto. Qualquer adoção
deve ser avaliada e registrada explicitamente pelo projeto adotante.
Validação independente dos artefatos por terceiros continua `NOT_RUN` até ser
executada e registrada com evidência.
