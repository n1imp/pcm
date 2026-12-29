# RECOVERY — Recuperação de contexto e de estado

Identifique o último checkpoint válido, compare o estado, reporte divergência sem resolver em silêncio.

## Objetivo

Recuperação é o procedimento para voltar a um ponto confiável quando algo se perde ou deixa de conferir: sessão interrompida, contexto esquecido, registros divergentes, evidência inválida ou mudança indevida. O PCM assume que interrupções acontecem; o que não pode acontecer é retomar sobre uma base inventada.

Princípio central: **divergência se reporta, não se resolve em silêncio.** Quem encontra a divergência registra; quem tem autoridade decide.

## Sinais de que é hora de recuperar

- A sessão caiu ou o agente foi trocado sem handoff.
- Estado, missão e evidência contam histórias diferentes.
- Um gate consta `PASS` sem evidência apontada ou verificada.
- Arquivos foram alterados fora de missão autorizada.
- Ninguém sabe dizer qual é o próximo passo nem por quê.

## Procedimento

1. **Congelar**: pare de alterar o projeto. Recuperação sobre alvo móvel produz nova divergência.
2. **Achar o último checkpoint válido**: o registro mais recente (`templates/checkpoint.json`) cujo estado, gates e evidência conferem entre si e com o histórico versionado. Checkpoint sem evidência correspondente não é válido, é apenas recente.
3. **Comparar**: confronte missão vigente, `.pcm/STATE.md`/`STATUS.md`, último checkpoint válido, evidência (`templates/evidence-manifest.json`) e o estado real dos arquivos/commits. Liste cada divergência separadamente.
4. **Classificar**: para cada divergência, anote impacto — afeta escopo, gate, evidência, autoridade ou só redação?
5. **Reportar**: registre as divergências no checkpoint de recuperação, sem corrigir por conta própria o que exige decisão.
6. **Decidir**: Controller/Revisor resolve o que é de processo; Proprietário decide escopo, aceitação e qualquer ratificação de mudança não autorizada.
7. **Reconstruir**: a partir do checkpoint válido e das decisões registradas, reescreva estado e próximo passo. O que não puder ser confirmado volta como `NOT_RUN` e precisa de revalidação antes de sustentar qualquer gate.
8. **Retomar**: só com estado coerente e próximo passo declarado, seguindo `docs/PORTABILITY.md` se houve troca de executor.

## Cenários frequentes

| Cenário | Tratamento |
|---|---|
| Sessão perdida sem handoff | Reconstruir do último commit + checkpoint válido; marcar lacunas como `NOT_RUN` |
| Estado à frente da evidência | Rebaixar gates afetados até revalidação; não "completar" evidência de memória |
| Mudança sem autorização | Congelar, registrar, Proprietário ratifica, ajusta ou reverte (ver `docs/CHANGE-MANAGEMENT.md`) |
| Evidência perdida/corrompida | Gate volta a `NOT_RUN`; reexecutar a verificação (ver `docs/EVIDENCE.md`) |
| Estado sobrescrito na instalação/atualização | Restaurar do backup ou do histórico; reconstruído deve ser marcado como reconstruído |
| Segredo ou dado privado em registro | Remover do registro vigente, registrar o incidente sem reproduzir o segredo e tratar a exposição conforme decisão do Proprietário |

## Papéis

- **Executor**: detecta, congela, compara e reporta; não decide sozinho sobre divergência que afeta escopo ou aceitação.
- **Controller/Revisor**: valida o checkpoint de referência, classifica impacto e confirma que a reconstrução é fiel às fontes.
- **Proprietário**: decide ratificações, aceitação de lacunas (`PARTIAL`) e qualquer mudança de rumo decorrente da recuperação.

## Gates de recuperação

- **Base identificada**: existe checkpoint válido nomeado, com commit/estado correspondente?
- **Divergências listadas**: todas as diferenças encontradas estão registradas, nenhuma resolvida em silêncio?
- **Decisões registradas**: cada divergência tem decisão de quem tem autoridade, ou pendência explícita?
- **Estado reconstruído honesto**: fato, suposição e `NOT_RUN` estão distinguidos?
- **Próximo passo claro**: um recém-chegado saberia continuar a partir daqui?

Resultados em `PASS`/`PARTIAL`/`FAIL`/`NOT_RUN`. Retomada com gate de recuperação em `FAIL` é proibida; `PARTIAL` exige lacunas, dono e prazo registrados.

## Limites

- Recuperação restaura coerência dos registros; não desfaz efeitos externos já produzidos nem garante que o trabalho refeito será idêntico.
- Sem histórico versionado e sem checkpoints, a recuperação degrada para reconstrução parcial — e deve ser declarada assim.
- Este procedimento não substitui backup, controle de acesso nem resposta a incidentes de segurança; ele trata da continuidade do método.
