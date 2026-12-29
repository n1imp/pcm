# EVIDENCE — Evidência

Guarde saída bruta, hashes e manifesto; distinga evidência reportada de verificada.

## Objetivo

No PCM, nenhuma entrega é aceita por afirmação. Evidência é o conjunto de artefatos verificáveis que permite a outra pessoa — em outra sessão, com outra ferramenta — conferir **o que foi feito, em que estado, com qual resultado** e decidir um gate sem confiar na palavra de quem executou.

## Reportada × verificada

| Tipo | O que é | Quanto vale |
|---|---|---|
| Reportada | O executor declara o que fez e o resultado que observou | Ponto de partida da revisão; nunca fecha um gate sozinha |
| Verificada | O Controller/Revisor conferiu o artefato contra o critério, ou o artefato é reproduzível por terceiros | Sustenta `PASS` |

Toda evidência nasce reportada. Ela só vira verificada após conferência por papel distinto de quem a produziu, registrada com quem verificou, quando (commit/registro) e contra qual critério.

## O que guardar

- **Saída bruta**: resultados de testes, comandos e verificações como foram produzidos, sem edição cosmética. Resumo pode acompanhar, nunca substituir.
- **Hashes e identificadores**: commit, versão, checksum de artefatos — o que amarra a evidência a um estado exato do projeto.
- **Manifesto**: inventário da evidência usando `templates/evidence-manifest.json`, ligando cada critério de aceite ao artefato que o sustenta.
- **Contexto de produção**: quem executou (papel), em qual missão, com quais entradas e limitações conhecidas.
- **Resultados negativos**: falhas, `PARTIAL` e `NOT_RUN` também são evidência. Apagar falha é falsificar o histórico.

## O que não guardar

- Segredos, credenciais, tokens ou dados privados — nem "temporariamente". Se a saída bruta os contém, saneie antes de registrar e anote que houve saneamento.
- Capturas ou cópias sem origem identificável: artefato sem procedência não verifica nada.
- Evidência de estado anterior apresentada como se fosse do estado atual.

## Gates e evidência

Cada gate declara, na missão: critério, evidência exigida e quem verifica. O resultado usa a escala do PCM:

- `PASS` — evidência verificada atende ao critério;
- `PARTIAL` — evidência cobre parte do critério; lacunas, dono e próximo passo registrados;
- `FAIL` — evidência mostra que o critério não foi atendido;
- `NOT_RUN` — verificação não executada; nenhuma conclusão pode ser tirada.

Evidência tem **prazo de validade lógico**: mudança posterior no que foi verificado invalida a evidência anterior até revalidação (ver `docs/CHANGE-MANAGEMENT.md`). O manifesto deve permitir saber, para cada item, a qual estado ele se refere.

## Papéis

- **Executor**: produz e organiza a evidência, declara limitações e `NOT_RUN` com honestidade, não edita saída bruta para "melhorar" o resultado.
- **Controller/Revisor**: confere procedência, atualidade e suficiência; promove reportada → verificada ou devolve com o que falta.
- **Proprietário**: decide se evidência `PARTIAL` é aceitável para o risco em questão; essa aceitação fica registrada, não presumida.

## Recuperação

- **Evidência perdida ou corrompida**: o gate correspondente volta a `NOT_RUN`; reexecute a verificação em vez de reconstruir o resultado de memória.
- **Evidência contraditória**: congele o fechamento, registre a contradição no checkpoint e investigue a partir dos artefatos brutos, não dos resumos.
- **Procedência duvidosa**: trate como reportada até que a origem seja restabelecida. Ver `docs/RECOVERY.md`.

## Limites

- Evidência prova o que foi verificado, nas condições registradas — não prova ausência de problemas fora do critério.
- Hash garante integridade do artefato, não correção do conteúdo.
- Volume não é qualidade: manifesto enxuto e rastreável vale mais que despejo de saídas sem ligação com critérios.
