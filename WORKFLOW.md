# Fluxo de trabalho — PCM

Fluxo obrigatório para cada unidade de trabalho:

**autorização → spec → execução → evidência → revisão → decisão**

1. **Autorização** — o proprietário autoriza explicitamente o escopo antes de qualquer execução.
2. **Spec** — especificação e, quando aplicável, ADR são registrados antes do código.
3. **Execução** — o agente executa apenas o que foi autorizado e especificado.
4. **Evidência** — resultados são comprovados com evidência verificável (testes, saídas, registros).
5. **Revisão** — outra pessoa ou agente revisa; ninguém aprova o próprio trabalho.
6. **Decisão** — o proprietário decide com base na evidência e na revisão, e o estado é atualizado de forma recuperável.

## Gates

Estados possíveis de um gate:

- `NOT_ESTABLISHED` — ainda não foi estabelecido; não há base para avaliar.
- `PARTIAL` — parcialmente atendido; nunca vira `PASS` sem evidência completa.
- `NOT_ACTIVATED` — definido, mas ainda não ativado.
- `BLOCKED` — bloqueado; exige resolução do impedimento antes de avançar.

Um gate só avança com evidência registrada e revisão independente. Segredos nunca entram no repositório.
