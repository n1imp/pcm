# RECOVERY — Recuperação de contexto e de estado

Identifique o último checkpoint válido, compare o estado, reporte divergência
sem resolver em silêncio. Documento **autocontido**: o procedimento e os
modelos mínimos estão aqui; `templates/` é espelho opcional, não pré-requisito.

## Objetivo

Recuperação é o procedimento para voltar a um ponto confiável quando algo se
perde ou deixa de conferir: sessão interrompida, contexto esquecido,
registros divergentes, evidência inválida ou mudança indevida. O PCM assume
que interrupções acontecem; o que não pode acontecer é retomar sobre uma
base inventada.

Princípio central: **divergência se reporta, não se resolve em silêncio.**
Quem encontra a divergência registra; quem tem autoridade decide.

## Sinais de que é hora de recuperar

- A sessão caiu ou o agente foi trocado sem handoff.
- Estado, missão e evidência contam histórias diferentes.
- Um gate consta `PASS` sem evidência apontada ou verificada.
- Arquivos foram alterados fora de missão autorizada.
- Ninguém sabe dizer qual é o próximo passo nem por quê.

## Procedimento

1. **Congelar**: pare de alterar o projeto. Recuperação sobre alvo móvel
   produz nova divergência.
2. **Achar o último checkpoint válido**: o registro `pcm-checkpoint/1.0`
   mais recente cujo estado, gates e evidência conferem entre si e com o
   histórico versionado. Checkpoint sem evidência correspondente não é
   válido, é apenas recente. Gate `BLOCKED`/`NOT_ACTIVATED` com `PASS`
   invalida o checkpoint (ver `spec/CONFORMANCE.md`, C5).
3. **Comparar**: confronte missão vigente, `.pcm/STATE.json` (**fonte
   canônica**; `STATUS.md` e `.pcm/STATE.md` são só resumos derivados),
   último checkpoint válido, evidência e o estado real dos arquivos/commits.
   Liste cada divergência separadamente. Resumo divergente do `STATE.json`
   se corrige no resumo; `STATE.json` divergente da realidade se reporta.
4. **Classificar**: para cada divergência, anote impacto — afeta escopo,
   gate, evidência, autoridade ou só redação?
5. **Reportar**: registre as divergências no checkpoint de recuperação, sem
   corrigir por conta própria o que exige decisão.
6. **Decidir**: Controller/Revisor resolve o que é de processo; Proprietário
   decide escopo, aceitação e qualquer ratificação de mudança não autorizada.
7. **Reconstruir**: a partir do checkpoint válido e das decisões registradas,
   reescreva `.pcm/STATE.json` e o próximo passo, atualizando `updated_at` e
   `updated_by_role`; depois regenere os resumos derivados. O que não puder
   ser confirmado volta como `NOT_RUN` e precisa de revalidação antes de
   sustentar qualquer gate.
8. **Retomar**: só com estado coerente e próximo passo declarado, seguindo
   `docs/PORTABILITY.md` se houve troca de executor.

### Modelo mínimo de checkpoint de recuperação

Suficiente sem nenhum outro arquivo (valide contra
`schemas/checkpoint.schema.json` quando ele estiver à mão):

```json
{
  "schema": "pcm-checkpoint/1.0",
  "id": "pcm-000001",
  "mission": "MIS-0001",
  "status": "VALID",
  "baseline": { "branch": "main", "commit": null },
  "summary": "Recuperação: divergências listadas, nenhuma resolvida em silêncio.",
  "verified": [],
  "reported": [],
  "blockers": [],
  "gates": [],
  "next_authorized_step": "Aguardar decisão do Proprietário sobre as divergências.",
  "recorded_by_role": "controller_reviewer",
  "recorded_at": "2026-01-01T00:00:00Z"
}
```

## Cenários frequentes

| Cenário | Tratamento |
|---|---|
| Sessão perdida sem handoff | Reconstruir do último commit + checkpoint válido; marcar lacunas como `NOT_RUN` |
| Estado à frente da evidência | Rebaixar gates afetados até revalidação; não "completar" evidência de memória |
| Mudança sem autorização | Congelar, registrar, Proprietário ratifica, ajusta ou reverte (ver `docs/CHANGE-MANAGEMENT.md`) |
| Evidência perdida/corrompida | Gate volta a `NOT_RUN`; reexecutar a verificação (ver `docs/EVIDENCE.md`) |
| Estado sobrescrito na instalação/atualização | Restaurar do backup ou do histórico; reconstruído deve ser marcado como tal |
| Resumo divergente do `STATE.json` | Corrigir o resumo; nunca editar o `STATE.json` para combinar com o resumo |
| Segredo ou dado privado em registro | Remover do registro vigente, registrar o incidente sem reproduzir o dado e tratar a exposição fora do PCM |

## Papéis

- **Executor**: detecta, congela, compara e reporta; não decide sozinho sobre
  divergência que afeta escopo, gate ou autoridade.
- **Controller/Revisor**: valida o checkpoint de referência, classifica
  impacto e confirma que a reconstrução não inventou fato.
- **Proprietário**: decide ratificações, aceitação de lacunas (`PARTIAL`) e
  qualquer mudança de rumo.

## Gates de recuperação

- **Base identificada**: existe checkpoint válido nomeado, com commit/estado correspondente?
- **Divergências listadas**: todas as diferenças encontradas estão registradas, nenhuma resolvida em silêncio?
- **Decisões registradas**: cada divergência tem decisão de quem tem autoridade, ou pendência explícita?
- **Estado reconstruído honesto**: fato, suposição e `NOT_RUN` estão distinguidos no `STATE.json` e nos resumos?
- **Próximo passo claro**: um recém-chegado saberia continuar a partir daqui?

Resultados em `PASS`/`PARTIAL`/`FAIL`/`NOT_RUN`. Retomada com gate de
recuperação em `FAIL` é proibida; `PARTIAL` só com aceitação registrada do
Proprietário.

## Limites

- Recuperação restaura coerência dos registros; não desfaz efeitos externos
  já produzidos nem garante que o trabalho perdido era correto.
- Sem histórico versionado e sem checkpoints, a recuperação degrada para
  reconstrução parcial — e deve ser rotulada assim.
- Este procedimento não substitui backup, controle de acesso nem resposta a
  incidentes de segurança; ele organiza o que fazer com os registros depois.
