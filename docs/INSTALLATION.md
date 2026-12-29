# INSTALLATION — Instalação em um projeto

Documento **autocontido**: tudo o que é necessário para instalar está aqui.
Copiar `starter/.pcm/` é um atalho opcional; os modelos em `templates/` são
espelhos convenientes, não pré-requisito. Não sobrescreva estado sem backup.

## Objetivo

Instalar o PCM é criar, dentro do repositório do projeto, os registros mínimos
de continuidade: papéis, estado, missão vigente e lugar para evidência e
decisões. Não há serviço para subir nem dependência para instalar: o método é
documental e vive junto do código, sob o mesmo versionamento.

Instalar **não** é ativar operação: é preparar os registros. Qualquer uso
operacional posterior depende de decisão do Proprietário e dos gates da missão.

## Pré-requisitos

- Repositório versionado (o histórico é parte do mecanismo de recuperação).
- Um Proprietário identificado, com autoridade para definir escopo e aceitar entregas.
- Acordo sobre onde ficam registros e evidência, acessível a quem executa e a quem revisa.
- Regra clara de que segredos e dados privados não entram nos registros.

## Procedimento

1. **Backup primeiro**: se o projeto já tem registros próprios (estado,
   decisões, instruções a agentes), copie-os para fora da área de instalação
   antes de tocar em qualquer arquivo. Nunca sobrescreva estado existente sem
   backup verificável.
2. **Criar a estrutura**: crie `.pcm/` na raiz do projeto (ou copie
   `starter/.pcm/`, se tiver este repositório à mão, mantendo os nomes).
3. **Preencher papéis**: em `.pcm/ROLES.md`, nomeie Proprietário,
   Controller/Revisor e Executor (podem ser pessoas, agentes ou combinação,
   desde que quem executa não seja o único a revisar o próprio trabalho).
4. **Registrar o estado inicial** em `.pcm/STATE.json` — a **fonte canônica**
   do estado (`pcm-state/1.0`). `STATUS.md` e `.pcm/STATE.md`, se existirem,
   são apenas resumos derivados; em divergência, vale o `STATE.json`.
   Modelo mínimo, suficiente sem nenhum outro arquivo:

   ```json
   {
     "schema": "pcm-state/1.0",
     "project": "nome-do-projeto",
     "status": "READY",
     "checkpoint": "pcm-000000",
     "baseline": { "branch": "main", "commit": null },
     "active_mission": null,
     "blocked": [],
     "next": "DEFINE_MISSION",
     "updated_at": "2026-01-01T00:00:00Z",
     "updated_by_role": "controller_reviewer"
   }
   ```

   Descreva o que já existe, o que está quebrado ou desconhecido (`NOT_RUN`
   onde não houver verificação) e qual é o próximo passo. Estado `BLOCKED`
   exige `blocked` não vazio e `next: "UNBLOCK"` (ver `spec/CONFORMANCE.md`).
5. **Abrir a primeira missão** como documento JSON `pcm-mission/1.0`
   (ex.: `.pcm/missions/mission-MIS-0001.json`), com objetivo, escopo, fora
   de escopo, critérios de aceite (`AC-*`), evidência esperada, limites,
   autorização do Proprietário, `status` e `transitions`. Missão `ACCEPTED`
   exige histórico de transições; sem histórico, não é aceita. O modelo em
   `templates/` é opcional.
6. **Commitar a instalação** como mudança identificável, para que a adoção do
   método tenha ponto de partida no histórico.

## Gates de instalação

| Gate | Pergunta | Evidência |
|---|---|---|
| Sem perda | Nenhum estado prévio foi sobrescrito sem backup? | Backup localizado ou declaração de que não havia estado prévio |
| Papéis nomeados | Proprietário, Controller/Revisor e Executor estão escritos? | `.pcm/ROLES.md` preenchido |
| Estado honesto | O estado inicial distingue fato, suposição e `NOT_RUN`? | `.pcm/STATE.json` válido contra `schemas/state.schema.json`; resumos conferem com ele |
| Missão aberta | Existe missão com escopo, fora de escopo e gates? | Arquivo de missão commitado |
| Sem vazamento | Nenhum segredo ou dado privado entrou nos registros? | Revisão do diff da instalação |

Resultado na escala `PASS`/`PARTIAL`/`FAIL`/`NOT_RUN`. Gate `BLOCKED` nunca é
`PASS`. Instalação com gate `FAIL` deve ser corrigida antes da primeira missão.

## Atualizar uma instalação existente

Trate como mudança formal (ver `docs/CHANGE-MANAGEMENT.md`): compare a
estrutura nova com a instalada, migre o estado para `.pcm/STATE.json` se ainda
estiver em formato narrativo (`migrated_from` registra a origem) e só então
atualize os resumos derivados.

## Recuperação

- **Sobrescreveu estado sem backup**: recupere do histórico versionado; o que
  não estiver no histórico deve ser registrado como desconhecido (`NOT_RUN`),
  não reconstruído de memória como fato.
- **Instalação parcial** (estrutura criada, papéis/estado vazios): não inicie
  missão; complete os gates acima primeiro.
- **Conflito com instruções existentes do projeto**: registre o conflito e
  peça decisão ao Proprietário; não resolva silenciosamente.
- **Sem este repositório à mão**: os modelos embutidos acima bastam para
  instalar; schemas e especificação só são necessários para validar.

## Limites

- Instalar os arquivos não valida o método no projeto; validação vem do uso
  registrado e dos gates (ver `docs/VALIDATION-STATUS.md`).
- Este documento não autoriza ativação operacional nem define governança
  entre múltiplos agentes.
- Projetos sem versionamento ou sem Proprietário identificável não têm onde
  ancorar continuidade; resolva isso antes de instalar.
