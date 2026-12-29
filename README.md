# PCM — Project Continuity Mechanism

Método replicável para desenvolver software com agentes de IA sem perder continuidade, evidência nem autoridade.

## Instalação

Clone este repositório:

```bash
git clone https://github.com/n1imp/pcm.git
```

Copie somente `starter/.pcm/` para a raiz do seu projeto.

## Princípios

- O proprietário autoriza: nenhuma ação relevante acontece sem autorização explícita do proprietário.
- Ninguém aprova o próprio trabalho: quem executa não é quem revisa e aprova.
- `PARTIAL` nunca vira `PASS` sem evidência: resultado parcial só é promovido com evidência verificável.
- Estado recuperável: o estado do projeto deve poder ser retomado a qualquer momento, por qualquer agente ou pessoa.
- Spec/ADR antes do código: especificações e decisões de arquitetura (ADRs) precedem a implementação.
- Segredos fora do repositório: credenciais e segredos nunca são versionados.

## Fluxo

Veja [WORKFLOW.md](WORKFLOW.md) para o fluxo completo: autorização → spec → execução → evidência → revisão → decisão.


## Mapa do repositório

| Pasta/arquivo | Conteúdo |
|---|---|
| [`spec/`](./spec/PCM-SPEC.md) | Spec normativa `pcm/1.0`: PCM-SPEC, LIFECYCLE, GOVERNANCE, CONTRACTS, GATES, VERSIONING (MUST/MUST NOT, entidades, transições, autoridade, evidência e resultados) |
| [`schemas/`](./schemas/) | Schemas JSON completos: `state`, `mission`, `checkpoint`, `evidence`, `handoff` (`pcm-*/1.0`, tipos, obrigatórios e enums) |
| [`templates/`](./templates/) | Templates alinhados aos schemas, incluindo `mission.json`, `checkpoint.json`, `evidence-manifest.json`, `handoff.json`, `MISSION.md`, ADR, change-request, impact-map, review e spec |
| [`starter/.pcm/`](./starter/.pcm/) | Ponto de partida instalável: `PROJECT.md`, `PROTOCOL.md`, `ROLES.md`, `STATE.json` |
| [`examples/`](./examples/) | Exemplos sintéticos com artefatos: projeto mínimo aceito, missão interrompida (`PARTIAL`/`NOT_RUN`) e mudança arquitetural (ADR substituída + mapa de impacto) |
| [`docs/`](./docs/README.md) | Guias práticos e índice consolidado; em conflito com a spec, prevalece a spec |
| [`WORKFLOW.md`](./WORKFLOW.md) | Fluxo de trabalho e gates deste repositório |
| [`STATUS.md`](./STATUS.md) | Estado atual, o que está verificado, parcial ou não executado |

## Vocabulário

Papéis `owner` | `controller_reviewer` | `executor`; missão `PROPOSED -> AUTHORIZED -> IN_PROGRESS -> UNDER_REVIEW -> ACCEPTED` (com `BLOCKED`/`CLOSED`); evidência `REPORTED` → `VERIFIED` por papel distinto; resultado `PASS` | `PARTIAL` | `FAIL` | `NOT_RUN`. Encerrar não é aprovar e `PARTIAL` não vira `PASS`.

Versões em eixos distintos e compatíveis: a release publicada é `v0.1.0`; o protocolo e os schemas são `pcm/1.0` (`pcm-*/1.0`). Para adotar, copie somente `starter/.pcm/` para a raiz do projeto adotante (mesmo caminho de `docs/INSTALLATION.md`).

## Fora de escopo atual

Ativação operacional automática, Regression Guard, governança multiagêntica e reprodução independente não fazem parte desta versão. Nenhuma tag nova é criada por aprofundamento de conteúdo; release é decisão do Proprietário (ver `spec/VERSIONING.md`).
