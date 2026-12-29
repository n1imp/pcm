# QUICKSTART — Início rápido

Defina papéis, escreva o estado, autorize missão, execute, colete evidência, revise, registre checkpoint.

## Para quem é

Para quem vai conduzir um projeto com agentes de IA e quer continuidade entre sessões sem depender da memória da conversa. Este roteiro leva do zero à primeira missão fechada com evidência. Instalação detalhada e autocontida em `docs/INSTALLATION.md`; limites do método em `docs/LIMITATIONS.md`; invariantes em `spec/CONFORMANCE.md`.

## Antes de começar

- Um repositório versionado para o projeto.
- Um Proprietário que decide escopo e aceita entregas.
- A estrutura do PCM copiada para o projeto (`starter/.pcm/`) ou criada a partir dos modelos embutidos em `docs/INSTALLATION.md`, sem sobrescrever estado existente sem backup.

## Passo a passo

### 1. Defina papéis

Em `.pcm/ROLES.md`, nomeie:

- **Proprietário** — autoriza escopo, custo e risco; aceita ou rejeita entregas.
- **Controller/Revisor** — confere evidência contra critérios; guarda os gates.
- **Executor** — realiza o trabalho dentro do autorizado e registra o que fez.

Quem executa não deve ser o único a revisar o próprio trabalho.

### 2. Escreva o estado (STATE)

Em `.pcm/STATE.json` — a **fonte canônica** do estado — registre onde o projeto está: o que existe, o que funciona (com evidência), o que está quebrado, o que é desconhecido (`NOT_RUN`) e qual é o próximo passo. `STATUS.md` e `.pcm/STATE.md` são apenas resumos derivados. Estado honesto vale mais que estado bonito.

### 3. Autorize a missão

Escreva objetivo, escopo, **fora de escopo**, critérios de aceite (`AC-*`), evidência esperada, limites e gates. O Proprietário autoriza explicitamente; sem autorização, a missão fica `PROPOSED` e nada executa.

### 4. Execute dentro do escopo

O Executor trabalha apenas no autorizado. Descobriu algo fora do escopo? Registra e pede decisão — não resolve por conta própria.

### 5. Colete evidência

Guarde saída bruta, hashes/commits e manifesto de evidência (`pcm-evidence/1.0`), ligando cada critério à sua prova (`EV-*`). Evidência `VERIFIED` exige verificador distinto de quem a produziu.

### 6. Revise pelos gates

O Controller/Revisor confere a evidência e registra cada gate como `PASS`, `PARTIAL`, `FAIL` ou `NOT_RUN`. Gate `BLOCKED` nunca é `PASS`; `PARTIAL` não vira `PASS` por cansaço.

### 7. Registre checkpoint e próximo passo

Feche com um checkpoint (`pcm-checkpoint/1.0`): o que foi feito, resultado dos gates, decisões tomadas, pendências e o próximo passo autorizado. Atualize `.pcm/STATE.json` e só depois os resumos derivados. Missão `ACCEPTED` exige histórico de transições.

## Ciclo resumido

```text
papéis → estado → missão autorizada → execução → evidência → gates → checkpoint → (repete)
```

## Erros comuns no começo

- **Começar sem fora de escopo**: tudo vira discutível no meio da execução.
- **Estado otimista**: marcar como pronto o que não foi verificado; use `NOT_RUN`.
- **Evidência de memória**: resumir resultado sem guardar a saída bruta.
- **Revisor igual ao executor**: gate sem conferência distinta é formalidade.
- **Editar o resumo**: corrigir `STATUS.md`/`STATE.md` em vez do `STATE.json` canônico.
