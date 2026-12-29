# Mapa de impacto — ADR-0002 (exemplo sintético)

- **Missão:** MIS-0012 (sintética)
- **Autor:** controller_reviewer · **Revisor:** owner (papéis distintos)
- **Instante:** 2026-01-04T10:30:00Z

| Área afetada | Impacto | Gate/evidência após a mudança | Dono |
|---|---|---|---|
| Formato dos artefatos | Migração de formato livre para JSON com schema | `NOT_ACTIVATED` até artefatos migrados serem validados | executor |
| Leitores existentes | Precisam parar diante de major desconhecido | `NOT_RUN` — teste de compatibilidade pendente | controller_reviewer |
| Evidência histórica | Registros antigos permanecem como histórico, sem reescrita | `PARTIAL` — parte sem referência conferível | controller_reviewer |
| Plano de retorno | Voltar ao formato anterior exige novo ADR | `NOT_ESTABLISHED` — gate de retorno ainda não definido | owner |

## Leitura do mapa

Nenhum gate afetado herda `PASS` anterior. O agregado obrigatório é o mais fraco: com `NOT_RUN`/`NOT_ACTIVATED` presentes, a mudança não pode ser declarada concluída — no máximo `PARTIAL` registrado, até nova evidência `VERIFIED` por papel distinto (ver `spec/GATES.md`).
