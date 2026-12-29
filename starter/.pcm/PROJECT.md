# PROJECT — Identidade do projeto

> Copie `starter/.pcm/` para a raiz do projeto hospedeiro e preencha este arquivo antes da primeira missão. Sem segredos, credenciais ou dados privados (ver `spec/GOVERNANCE.md` do PCM).

- **Projeto:** nome curto e estável (o mesmo usado em `STATE.json` → `project`)
- **PCM:** pcm/1.0
- **Baseline inicial:** branch/commit em que o PCM foi instalado

## Objetivo

O que este projeto existe para produzir, em termos observáveis. Uma ou duas frases que um agente novo consiga usar para julgar se uma missão proposta pertence ao projeto.

## Escopo do projeto

### Dentro

-

### Fora

- O que este projeto explicitamente não faz, mesmo que pareça relacionado.

## Restrições permanentes

Regras que valem para todas as missões, salvo exceção registrada do Proprietário:

- Dados que MUST NOT ser acessados ou registrados em artefatos.
- Efeitos externos (publicar, enviar, cobrar, apagar) que exigem autorização caso a caso.
- Padrões obrigatórios do projeto hospedeiro (linguagem, testes, revisão) que os gates devem verificar.

## Onde está o quê

| Artefato | Local |
|---|---|
| Estado vigente | `.pcm/STATE.json` |
| Protocolo adotado | `.pcm/PROTOCOL.md` |
| Papéis e autoridade | `.pcm/ROLES.md` |
| Missões | definir pasta/convenção (ex.: `.pcm/missions/MIS-0001.json`) |
| Checkpoints, evidências e handoffs | definir pasta/convenção usando os templates do PCM |

## Critério de sucesso do projeto

Como saber, com evidência, que o projeto cumpriu seu objetivo — e o que seria apenas `PARTIAL` (ver `spec/GATES.md`).
