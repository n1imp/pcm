# Changelog

Todas as alterações relevantes deste projeto serão registradas neste arquivo.

## Não publicado — PUB-09 (fechamento, sem nova tag)

- Harmonização de contratos/schemas/transições: `READY` sem missão ativa exige `DEFINE_MISSION` (sem `READY` + `EXECUTE`); pares de transição de missão restritos ao ciclo de vida (sem `PROPOSED` → `ACCEPTED` direto).
- Resumos de estado, README, starter e instalação uniformizados; rastreabilidade dos exemplos conferida.
- Sem novas funcionalidades, sem dados privados, sem exclusões e sem tag `v0.2.0`: a versão publicada continua `v0.1.0` e o protocolo/schemas continuam `pcm/1.0`.

## Não publicado — PUB-08 (consolidação, sem nova tag)

Consolidação de contratos, schemas e versionamento sobre a `main`, mantendo
`v0.1.0` como versão publicada e os schemas em `pcm-*/1.0`:

- **Invariantes semânticas impostas pelos schemas** (`spec/CONFORMANCE.md`, C1–C7): missão `ACCEPTED` exige histórico de transições; evidência `VERIFIED` exige verificador distinto do produtor; gate `BLOCKED`/`NOT_ACTIVATED`/`NOT_ESTABLISHED` nunca resulta `PASS`; handoff `ACCEPTED` nunca tem `acceptance.result: FAIL`; estado `BLOCKED` exige `blocked` não vazio e `next: UNBLOCK`, com `updated_at`/`updated_by_role` obrigatórios.
- **Estado canônico único**: criado `.pcm/STATE.json`; `STATUS.md` e `.pcm/STATE.md` passam a ser apenas resumos derivados. Referências harmonizadas em instalação, recuperação, quickstart, portabilidade e papéis.
- **Instalação/recuperação autocontidas**: modelos mínimos embutidos; `templates/state.json` criado; `starter/.pcm/STATE.json` atualizado.
- **Rastreabilidade dos exemplos**: `examples/README.md` com matriz missão → critérios → evidência → checkpoint → estado; exemplo interrompido ganha missão e estado.
- **Versionamento**: `spec/VERSIONING.md` §7 esclarece que as invariantes já eram normativas; nenhum major ou tag novo.
- Fora do escopo, não avançado: ativação operacional, Regression Guard, governança multiagêntica e reprodução independente.

## v0.1.0

Primeira publicação pública do PCM, reunindo os itens de publicação PUB-01 a PUB-06:

- **PUB-01** — Publicação do protocolo e da especificação (spec) do PCM.
- **PUB-02** — Publicação dos gates de verificação.
- **PUB-03** — Publicação dos templates.
- **PUB-04** — Publicação do starter em `starter/.pcm/`.
- **PUB-05** — Publicação dos exemplos em `examples/`.
- **PUB-06** — Publicação da documentação de apoio, incluindo status, contribuição, segurança e checklist de release.

### Fora do escopo da v0.1.0

- Ativação operacional.
- Regression Guard.
- Governança multiagêntica.
- Reprodução independente.
