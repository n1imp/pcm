# QUICKSTART — Início rápido

Defina papéis, escreva STATE, autorize missão, execute, colete evidência, revise, registre checkpoint.

## Para quem é

Para quem vai conduzir um projeto com agentes de IA e quer continuidade entre sessões sem depender da memória da conversa. Este roteiro leva do zero à primeira missão fechada com evidência. Instalação detalhada em `docs/INSTALLATION.md`; limites do método em `docs/LIMITATIONS.md`.

## Antes de começar

- Um repositório versionado para o projeto.
- Um Proprietário que decide escopo e aceita entregas.
- A estrutura do PCM copiada para o projeto (`starter/.pcm/`), sem sobrescrever estado existente sem backup.

## Passo a passo

### 1. Defina papéis

Em `.pcm/ROLES.md`, nomeie:

- **Proprietário** — autoriza escopo, custo e risco; aceita ou rejeita entregas.
- **Controller/Revisor** — confere evidência contra critérios; guarda os gates.
- **Executor** — realiza o trabalho dentro do autorizado e registra o que fez.

Quem executa não deve ser o único a revisar o próprio trabalho.

### 2. Escreva o estado (STATE)

Em `.pcm/STATE.md`/`STATUS.md`, registre onde o projeto está: o que existe, o que funciona (com evidência), o que está quebrado, o que é desconhecido (`NOT_RUN`) e qual é o próximo passo. Estado honesto vale mais que estado bonito.

### 3. Autorize a missão

A partir de `templates/MISSION.md`, escreva objetivo, escopo, **fora de escopo**, critérios de aceite, gates e limites do executor. A missão só começa com autorização registrada do Proprietário; silêncio não autoriza.

### 4. Execute dentro do escopo

O Executor trabalha apenas no autorizado. Descobriu algo fora do escopo? Registra e pede decisão — não amplia a missão por conta própria (ver `docs/CHANGE-MANAGEMENT.md`).

### 5. Colete evidência

Guarde saída bruta, hashes/commits e manifesto (`templates/evidence-manifest.json`), ligando cada critério de aceite ao artefato que o sustenta. Sem segredos nem dados privados nos registros. Ver `docs/EVIDENCE.md`.

### 6. Revise pelos gates

O Controller/Revisor confere a evidência e registra cada gate como `PASS`, `PARTIAL`, `FAIL` ou `NOT_RUN`. `PARTIAL` exige lacunas e dono; `NOT_RUN` não aprova nada; `FAIL` devolve para correção ou decisão do Proprietário.

### 7. Registre checkpoint e próximo passo

Feche com `templates/checkpoint.json`: o que foi feito, resultado dos gates, decisões tomadas, pendências, bloqueios e o próximo passo exato. Atualize o estado. É esse registro que permite a outra sessão — ou outro agente — retomar sem redescobrir o projeto (ver `docs/PORTABILITY.md`).

## Ciclo resumido

```text
papéis → estado → missão autorizada → execução → evidência → gates → checkpoint → (repete)
```

## Erros comuns no começo

- **Começar sem fora de escopo**: tudo vira discutível no meio da execução.
- **Estado otimista**: marcar como pronto o que não foi verificado; use `NOT_RUN`.
- **Evidência de memória**: resumir resultado sem guardar a saída bruta.
- **Revisor igual ao executor**: gate sem conferência distinta é formalidade.
- **Segredo no registro**: credencial copiada para estado ou evidência contamina o histórico.

## Se algo travar

Sessão caiu, registros divergem ou o contexto se perdeu: pare, não improvise sobre a divergência e siga `docs/RECOVERY.md`. Bloqueio registrado é progresso; bloqueio escondido vira retrabalho.

## Limites deste roteiro

Seguir o início rápido instala o ciclo básico; não ativa operação, não cria Regression Guard, não estabelece governança multiagêntica e não demonstra reprodução independente. Estado de validação em `docs/VALIDATION-STATUS.md`.
