# Change Request — Solicitação de mudança

> Como usar: copie este template para o registro da mudança, preencha todos os campos e não execute antes da decisão registrada. Fluxo completo em `docs/CHANGE-MANAGEMENT.md`. Quem propõe não aprova a própria proposta; silêncio não é aprovação.

## Identificação

- **ID**: CR-AAAA-NNN
- **Título**: <resumo em uma linha>
- **Solicitante (papel)**: <Proprietário | Controller/Revisor | Executor>
- **Missão/área afetada**: <referência à missão ou documento>
- **Classe de impacto**: <baixo | médio | alto | crítico — ver tabela em `docs/CHANGE-MANAGEMENT.md`>
- **Estado**: <proposta | em avaliação | aprovada | rejeitada | executada | fechada>

## Motivação

<Qual problema esta mudança resolve? Que evidência mostra que ele existe? O que acontece se nada mudar?>

## Mudança proposta

<Descreva exatamente o que muda: arquivos, escopo, papéis, gates, contratos ou critérios. Seja específico o bastante para outra pessoa executar sem reinterpretar.>

### Fora desta mudança

<O que explicitamente **não** muda, mesmo parecendo relacionado.>

## Alternativas consideradas

| Alternativa | Vantagens | Desvantagens | Por que não foi escolhida |
|---|---|---|---|
| Não fazer nada | | | |
| <alternativa 1> | | | |

## Impacto

- **Mapa de impacto**: <referência a `templates/impact-map.md` preenchido; obrigatório para impacto alto/crítico>
- **Gates afetados**: <quais gates precisam ser reexecutados após a mudança>
- **Evidência invalidada**: <o que deixa de valer e precisa de revalidação>
- **Registros a atualizar**: <missão, estado, decisões, documentos>
- **Riscos**: <o que pode dar errado e como será percebido>

## Decisão

- **Decisor (papel)**: <Proprietário para escopo/custo/risco/autoridade; Controller/Revisor nos demais casos previstos>
- **Decisão**: <aprovada | aprovada com ajustes | rejeitada>
- **Fundamento**: <por quê, em termos de evidência e risco>


## Conformidade PCM

- Papéis em artefatos: `owner` | `controller_reviewer` | `executor` (Proprietário | Controller/Revisor | Executor). Quem propõe não aprova a própria proposta; silêncio não é aprovação.
- Mudança material de escopo, critério, custo/risco, dados ou efeito externo exige nova autorização do Proprietário antes da execução (ver `spec/GOVERNANCE.md`); a missão afetada volta a `BLOCKED` ou aguarda em `PROPOSED` até a decisão.
- Após a mudança, gates afetados são reexecutados e registrados como `PASS` | `PARTIAL` | `FAIL` | `NOT_RUN`; evidência invalidada volta a `REPORTED` até nova conferência `VERIFIED` (ver `spec/GATES.md` e `spec/CONTRACTS.md`).
- **Condições**: <limites, prazo ou revalidações exigidas>

## Execução e verificação

- **Commits/artefatos**: <referências>
- **Gates reexecutados**: <gate — `PASS`/`PARTIAL`/`FAIL`/`NOT_RUN` — evidência>
- **Evidência nova**: <referência ao manifesto, ver `templates/evidence-manifest.json`>
- **Estado e próximo passo atualizados?**: <sim/não + referência>
- **Pendências**: <lacunas com dono; `PARTIAL` sem dono não fecha a solicitação>

## Reversão (se aplicável)

<Como desfazer, o que a reversão invalida e quem decide. Se a mudança foi executada sem autorização, registre aqui o incidente e a decisão do Proprietário: ratificar, ajustar ou reverter.>

## Regras rápidas

- Afrouxar gate para uma entrega passar é sempre impacto alto.
- Mudança urgente segue o mesmo fluxo, apenas mais rápido.
- Nenhum segredo ou dado privado neste registro.
