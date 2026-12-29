# CONTRACTS — Contratos entre papéis e artefatos

> Documento normativo. **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT** e **MAY** têm o sentido de RFC 2119.

Missão exige id, objetivo, escopo, fora de escopo, critérios de aceite, evidência esperada e autorização registrada. Este documento detalha esse contrato e os demais contratos do PCM.

## 1. Contrato da missão

Uma missão válida (`pcm-mission/1.0`, ver `schemas/mission.schema.json` e `templates/mission.json`) **MUST** conter:

- `id` estável e único; `title`; `objective` em termos de resultado observável;
- `scope.included` e `scope.excluded` explícitos — o que não está listado como incluído **MUST NOT** ser executado sem nova autorização;
- `acceptance_criteria`: lista de critérios, cada um com `id`, `description` verificável e `required` (obrigatório ou não). Critério não verificável ("melhorar a qualidade") **MUST** ser reescrito até ser conferível ou removido;
- `expected_evidence`: para cada critério, que evidência será produzida e como será conferida;
- `authorization`: registro do Proprietário (papel, instante, referência) ou `null` enquanto `PROPOSED`;
- `limits`: ações proibidas sem nova autorização, dados que **MUST NOT** ser acessados e efeitos externos permitidos;
- `status` conforme `spec/LIFECYCLE.md` e histórico de transições.

O Executor, ao receber a missão, **MUST** confirmar que entendeu escopo, critérios e limites ou registrar as dúvidas antes de executar. Dúvida material não resolvida é bloqueio, não licença para interpretar.

## 2. Contrato de entrega (Executor → Controlador/Revisor)

A entrega **MUST** conter:

1. referência à missão e à baseline final (branch/commit ou equivalente);
2. manifesto de evidência (`pcm-evidence/1.0`) cobrindo **todos** os critérios, inclusive os não atendidos;
3. lista do que foi feito, do que não foi feito e do que ficou parcial — sem omitir itens do escopo;
4. riscos, efeitos colaterais e itens `NOT_RUN` com motivo;
5. checkpoint atualizado e `STATE.json` consistente.

Entrega que omite critério não atendido, apresenta `PARTIAL` como concluído ou esconde `NOT_RUN` viola este contrato e **MUST** ser devolvida, com o fato registrado.

## 3. Evidência: `REPORTED` × `VERIFIED`

| Status | Quem atribui | Significado |
|---|---|---|
| `REPORTED` | Quem produziu a evidência | "Eu afirmo que isto sustenta o critério, nestas condições." Ainda não conferido de forma independente |
| `VERIFIED` | Papel distinto do produtor | "Eu conferi o artefato bruto, nas condições registradas, e ele sustenta o critério no resultado indicado." |

Regras:

- Todo item de evidência nasce `REPORTED`. Promoção a `VERIFIED` **MUST** registrar `verified_by_role`, instante e o que foi conferido (referência/hash/condições).
- O produtor **MUST NOT** promover a própria evidência, nem por meio de outro agente sob seu comando direto na mesma missão.
- `VERIFIED` não significa "verdade eterna": significa conferido naquela baseline, naquele ambiente e contra aquele critério. Mudança relevante de baseline/ambiente/critério invalida a verificação para fins de nova decisão; o item **MUST** ser marcado como obsoleto e substituído ou reverificado.
- Evidência **MUST** apontar para artefato inspecionável (`reference`), com `kind` (ex.: `artifact`, `test_report`, `commit`, `review_record`, `screenshot`, `log`, `document`), condições de produção (`conditions`) e, quando cabível, `hash`. Relato em prosa, sem referência, **MUST NOT** sustentar critério obrigatório.
- Evidência **MUST** estar sanitizada (`sanitized: true` somente após conferência real de ausência de segredos/dados privados). Declarar sanitizado sem conferir é violação de contrato.
- Resultado do item é um de `PASS`, `PARTIAL`, `FAIL`, `NOT_RUN` (ver `spec/GATES.md`). `NOT_RUN` exige motivo; item `NOT_RUN` **MUST NOT** ser omitido do manifesto.

## 4. Contrato do checkpoint

Checkpoint (`pcm-checkpoint/1.0`) **MUST** registrar: `id`, missão associada (ou `null`), baseline, estado resumido factual, o que está verificado, o que está apenas relatado, bloqueios, próximo passo autorizado, papel e instante de registro. Checkpoint é o ponto a partir do qual um agente novo retoma; se ele exige conhecimento de sessão para ser entendido, está defeituoso.

## 5. Contrato do handoff

Handoff (`pcm-handoff/1.0`) **MUST** conter: origem e destino (papéis/sessões, sem dados pessoais desnecessários), missão e estado, baseline, o que foi feito e verificado, o que falta, bloqueios, riscos, próximo passo autorizado e referências aos artefatos. Quem recebe **MUST** confirmar aceite (`ACCEPTED`) somente após conseguir reconstruir o contexto apenas com os artefatos; caso contrário registra `REJECTED` com as lacunas. Handoff não transfere autorização: limites e autorizações vigentes **MUST** ser citados, não presumidos.

## 6. Contrato do estado (`STATE.json`)

`STATE.json` (`pcm-state/1.0`) é o índice vigente do projeto: projeto, status, checkpoint vigente, baseline, missão ativa, bloqueios e próximo passo. Ele **MUST** ser consistente com os artefatos que referencia; em divergência, os artefatos detalhados prevalecem como fonte de investigação, mas nenhuma nova execução **SHOULD** começar até a reconciliação ser registrada.

## 7. Mudanças e contratos derivados

- Mudança de escopo, spec ou arquitetura durante a missão **MUST** seguir o processo de mudança do projeto (change request + impact map + ADR quando aplicável, ver `templates/`), e mudança material exige nova autorização (ver `spec/GOVERNANCE.md`).
- Contrato novo ou alterado entre papéis **MUST** ser registrado no artefato da missão ou em ADR; acordo apenas conversacional não vincula sessões futuras.

## 8. Invariantes

1. Nenhum critério obrigatório é atendido sem evidência `VERIFIED` ou exceção registrada do Proprietário.
2. Nenhuma evidência é `VERIFIED` pelo próprio produtor.
3. Nenhum item `PARTIAL`/`FAIL`/`NOT_RUN` é omitido, renomeado ou agregado como `PASS`.
4. Todo contrato é escrito, versionado e atribuível a papéis e instantes.
