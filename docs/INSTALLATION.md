# INSTALLATION — Instalação em um projeto

Clone e copie `starter/.pcm/` para a raiz do projeto; não sobrescreva estado sem backup.

## Objetivo

Instalar o PCM é criar, dentro do repositório do projeto, os registros mínimos de continuidade: papéis, estado, missão vigente e lugar para evidência e decisões. Não há serviço para subir nem dependência para instalar: o método é documental e vive junto do código, sob o mesmo versionamento.

Instalar **não** é ativar operação: é preparar os registros. Qualquer uso operacional posterior depende de decisão do Proprietário e dos gates da missão.

## Pré-requisitos

- Repositório versionado (o histórico é parte do mecanismo de recuperação).
- Um Proprietário identificado, com autoridade para definir escopo e aceitar entregas.
- Acordo sobre onde ficam registros e evidência, acessível a quem executa e a quem revisa.
- Regra clara de que segredos e dados privados não entram nos registros.

## Procedimento

1. **Backup primeiro**: se o projeto já tem registros próprios (estado, decisões, instruções a agentes), copie-os para fora da área de instalação antes de tocar em qualquer arquivo. Nunca sobrescreva estado existente sem backup verificável.
2. **Copiar a estrutura**: clone este repositório e copie `starter/.pcm/` para a raiz do projeto adotante, mantendo os nomes.
3. **Preencher papéis**: em `.pcm/ROLES.md`, nomeie Proprietário, Controller/Revisor e Executor (podem ser pessoas, agentes ou combinação, desde que quem executa não seja o único a revisar o próprio trabalho).
4. **Registrar o estado inicial**: em `.pcm/STATE.md`/`STATUS.md`, descreva onde o projeto está, o que já existe, o que está quebrado ou desconhecido (`NOT_RUN` onde não houver verificação) e qual é o próximo passo.
5. **Abrir a primeira missão**: a partir de `templates/MISSION.md`, com objetivo, escopo, fora de escopo, critérios de aceite e gates.
6. **Commitar a instalação** como mudança identificável, para que a adoção do método tenha ponto de partida no histórico.

## Gates de instalação

| Gate | Pergunta | Evidência |
|---|---|---|
| Sem perda | Nenhum estado prévio foi sobrescrito sem backup? | Backup localizado ou declaração de que não havia estado prévio |
| Papéis nomeados | Proprietário, Controller/Revisor e Executor estão escritos? | `.pcm/ROLES.md` preenchido |
| Estado honesto | O estado inicial distingue fato, suposição e `NOT_RUN`? | `.pcm/STATE.md`/`STATUS.md` revisados |
| Missão aberta | Existe missão com escopo, fora de escopo e gates? | Arquivo de missão commitado |
| Sem vazamento | Nenhum segredo ou dado privado entrou nos registros? | Revisão do diff da instalação |

Resultado na escala `PASS`/`PARTIAL`/`FAIL`/`NOT_RUN`. Instalação com gate `FAIL` deve ser corrigida antes da primeira missão; `PARTIAL` exige lacunas e dono registrados.

## Atualizar uma instalação existente

Trate como mudança formal (ver `docs/CHANGE-MANAGEMENT.md`): compare a estrutura nova com a instalada, mapeie impacto sobre registros vigentes, faça backup do estado e só então substitua arquivos de estrutura. Registros de estado, decisões e evidência do projeto **não** são substituídos pela atualização do método.

## Recuperação

- **Sobrescreveu estado sem backup**: recupere do histórico versionado; o que não estiver no histórico deve ser reconstruído e marcado como reconstruído, com verificações refeitas (`NOT_RUN` até lá). Ver `docs/RECOVERY.md`.
- **Instalação parcial** (estrutura copiada, papéis/estado vazios): não inicie missão; complete os gates ou remova a estrutura para não criar falsa sensação de método adotado.
- **Conflito com instruções existentes do projeto**: registre o conflito e peça decisão ao Proprietário sobre qual fonte prevalece; não mantenha duas fontes de verdade.

## Limites

- Instalar os arquivos não valida o método no projeto; validação vem do uso registrado e dos gates (ver `docs/VALIDATION-STATUS.md`).
- Este documento não autoriza ativação operacional nem define governança entre múltiplos agentes.
- Projetos sem versionamento ou sem Proprietário identificável não têm onde ancorar continuidade; resolva isso antes.
