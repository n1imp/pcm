# VERSIONING — Versionamento do PCM

> Documento normativo. As palavras **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT** e **MAY** têm o sentido de RFC 2119: MUST/MUST NOT são requisitos para conformidade; SHOULD/SHOULD NOT admitem exceção apenas registrada e justificada; MAY é opcional.

## 1. Objetos versionados

São versionados independentemente, mas de forma coordenada:

| Objeto | Identificador | Exemplo |
|---|---|---|
| Protocolo PCM | `pcm/<major>.<minor>` | `pcm/1.0` |
| Schema de entidade | `pcm-<entidade>/<major>.<minor>` | `pcm-state/1.0`, `pcm-mission/1.0` |
| Template | versão do schema que ele instancia | `templates/mission.json` → `pcm-mission/1.0` |
| Starter | versão do protocolo que ele implementa | `starter/.pcm/` → `pcm/1.0` |

- Todo artefato JSON do PCM **MUST** declarar seu schema no campo `schema` (ex.: `"schema": "pcm-state/1.0"`).
- Um artefato **MUST NOT** declarar uma versão de schema cujos campos ele não satisfaz.
- Documentos em Markdown **SHOULD** indicar a versão do protocolo a que se referem quando houver ambiguidade.

## 2. Semântica de versão

- **Major** (`X.0`): mudança incompatível — remoção ou renomeação de campo obrigatório, estreitamento de enum, mudança de significado de um estado ou de uma transição, ou novo requisito MUST sobre artefatos já válidos.
- **Minor** (`1.X`): mudança compatível — novo campo opcional, novo valor de enum que consumidores antigos podem ignorar com segurança, novo documento normativo que não altera requisitos existentes, ou esclarecimento sem mudança de conformidade.
- Correções editoriais que não alteram conformidade **MUST NOT** incrementar versão; elas são registradas apenas no histórico do repositório.
- Um consumidor **MUST** aceitar qualquer minor maior ou igual à que ele conhece dentro do mesmo major, ignorando campos desconhecidos, e **MUST NOT** aceitar silenciosamente um major diferente: nesse caso ele **MUST** parar e registrar o bloqueio.

## 3. Compatibilidade e migração

- Migração entre majors **MUST** ter spec própria, com: mapeamento campo a campo, tratamento de valores sem equivalente, critério de verificação pós-migração e plano de retorno.
- A migração **MUST** preservar o histórico: artefatos antigos **MUST NOT** ser reescritos retroativamente para parecer que sempre estiveram na nova versão; o artefato migrado **MUST** registrar `migrated_from` com schema e referência de origem.
- Checkpoints, evidências e handoffs já emitidos são registros históricos: eles **MUST NOT** ser editados para acompanhar uma nova versão. Correções geram um novo artefato que referencia o anterior (ver `spec/CONTRACTS.md`).
- Durante uma janela de migração declarada, um projeto **MAY** manter artefatos em dois majors, desde que o `STATE` declare qual major é o vigente para novas missões.

## 4. Tags e releases

- Uma tag de release do PCM **MUST** apontar para um commit em que spec, schemas, templates, starter e exemplos estejam mutuamente consistentes e em que os gates aplicáveis tenham resultado registrado (ver `spec/GATES.md`).
- Uma tag **MUST NOT** ser movida ou reutilizada. Correção de release gera nova versão.
- O aprofundamento de conteúdo normativo dentro do mesmo major **MUST NOT**, por si só, criar nova tag: tag é decisão do Proprietário (ver `spec/GOVERNANCE.md`).
- `CHANGELOG.md` **MUST** registrar, por versão: adições, mudanças de conformidade, deprecações e remoções.

## 5. Deprecação

- Um campo, enum ou documento deprecado **MUST** ser marcado como tal na spec, com o substituto indicado, e **SHOULD** permanecer aceito por pelo menos um minor antes de qualquer remoção em major seguinte.
- Consumidores **SHOULD** registrar aviso ao ler artefato deprecado, sem bloquear a leitura.

## 6. Invariantes

1. Nenhum artefato válido fica inválido por mudança minor.
2. Nenhuma versão publicada muda de significado depois de publicada.
3. Todo artefato declara a versão pela qual deve ser julgado; julgamento retroativo por versão posterior é proibido (MUST NOT).
4. Sem tag nova, o conteúdo da `main` é trabalho em andamento e **MUST NOT** ser apresentado como release.

## 7. Esclarecimento PUB-08 — invariantes já normativas

As invariantes C1–C7 de [`CONFORMANCE.md`](./CONFORMANCE.md) já eram
normativas em `CONTRACTS.md`/`LIFECYCLE.md`/`GATES.md`; a consolidação PUB-08
apenas faz os schemas `pcm-*/1.0` impô-las mecanicamente. Artefato que as
violava (ex.: missão `ACCEPTED` sem histórico, evidência `VERIFIED` pelo
próprio produtor, gate `BLOCKED` com `PASS`, handoff `ACCEPTED` com `FAIL`)
nunca foi conforme, portanto não há major novo nem tag nova. Apertar além
dessas invariantes, remover campo ou mudar significado de enum **MUST**
gerar major novo. `.pcm/STATE.json` é a fonte canônica do estado;
`STATUS.md` e `.pcm/STATE.md` são resumos derivados e **MUST NOT** ser
tratados como fonte.
