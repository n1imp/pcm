# ROLES — Papéis e autoridade

Papéis: Proprietário / Controller-Revisor / Executor.

| Papel | Valor em artefatos | Responsabilidade |
|---|---|---|
| Proprietário | `owner` | Autoriza missão e mudança material de escopo, aceita risco, concede exceção, decide release/tag. Autoridade final. |
| Controller/Revisor | `controller_reviewer` | Planeja a missão, define critérios verificáveis, revisa a entrega, confere evidência e registra gates. |
| Executor | `executor` | Implementa dentro do escopo autorizado, produz evidência bruta `REPORTED`, registra checkpoint e bloqueios. |

## Regras

- Papel é função na missão, não identidade: a mesma pessoa/agente pode exercer papéis diferentes em missões diferentes.
- Na mesma missão e sobre o mesmo artefato, Executor e verificador MUST NOT ser o mesmo agente/pessoa: ninguém aprova o próprio trabalho, ninguém promove a própria evidência de `REPORTED` a `VERIFIED`, ninguém registra `PASS` em gate obrigatório sobre a própria entrega.
- Só o Proprietário autoriza. Silêncio, urgência ou missão anterior semelhante não são autorização. Delegação só vale se registrada, com limites.
- Quem revisa confere o artefato bruto, não o resumo de quem executou; e MUST NOT corrigir silenciosamente o artefato revisado para fazê-lo passar.
- Toda decisão, transição e resultado registra o papel responsável e o instante.
- Este arquivo governa papéis, não enxames: governança multiagêntica está fora de escopo e MUST NOT ser presumida.

## Quem ocupa cada papel neste projeto

Preencher sem dados pessoais desnecessários (função ou identificador de trabalho, não documento/contato privado):

- **Proprietário (`owner`):** definir
- **Controller/Revisor (`controller_reviewer`):** definir
- **Executor (`executor`):** definir por missão

Matriz completa de autoridade: `spec/GOVERNANCE.md` no repositório do PCM.
