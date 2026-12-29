# Como contribuir

Obrigado pelo interesse em contribuir com o PCM (Project Continuity Mechanism).

## Antes de começar

- Leia o `README.md`, o `STATUS.md` e a documentação em `docs/`.
- Verifique se a sua proposta está dentro do escopo atual descrito em `STATUS.md`. Itens fora do escopo — ativação operacional, Regression Guard, governança multiagêntica e reprodução independente — devem ser discutidos antes de qualquer implementação.
- Para relatar uma vulnerabilidade, siga `SECURITY.md` em vez de abrir uma issue pública.

## Propondo mudanças

1. Abra uma issue descrevendo o problema, o contexto e o resultado esperado.
2. Para mudanças de protocolo, especificação ou gates, descreva o impacto sobre projetos que já adotam o PCM e sobre os exemplos.
3. Faça a alteração em uma branch própria e abra um pull request referenciando a issue.
4. Mantenha o pull request focado: uma mudança coerente por vez.
5. Atualize a documentação e os exemplos afetados e registre a mudança no `CHANGELOG.md` quando ela for relevante para quem usa o PCM.

## Critérios de revisão

- A mudança é consistente com o protocolo e com a especificação vigentes, ou propõe explicitamente alterá-los.
- Gates e templates continuam coerentes entre si.
- Exemplos permanecem sintéticos e não contêm dados reais de projetos, pessoas ou credenciais.
- Nenhum resultado ilustrativo é apresentado como evidência de execução real.

## Estilo

- Escreva de forma clara e direta.
- Use Markdown simples e links relativos para arquivos do repositório.
- Evite afirmar disponibilidade de recursos que estejam fora do escopo atual.
