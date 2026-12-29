# Checklist de release

Use este checklist antes de publicar uma nova versão do PCM. Nenhum item deve ser marcado sem evidência verificável no repositório.

## Escopo e status

- [ ] `STATUS.md` reflete o que está disponível e o que está fora do escopo.
- [ ] Nenhum recurso fora do escopo (ativação operacional, Regression Guard, governança multiagêntica, reprodução independente) é apresentado como disponível.
- [ ] A versão e os itens de publicação estão registrados no `CHANGELOG.md`.

## Conteúdo

- [ ] Protocolo e especificação (spec) estão coerentes entre si.
- [ ] Gates e templates estão coerentes com o protocolo vigente.
- [ ] O starter em `starter/.pcm/` corresponde à versão publicada.
- [ ] As instruções de instalação orientam copiar somente `starter/.pcm/`.
- [ ] Os exemplos em `examples/` são sintéticos, sem dados reais ou credenciais.
- [ ] Resultados ilustrativos estão identificados como ilustrativos, não como evidência de execução real.

## Documentação de apoio

- [ ] `README.md` atualizado.
- [ ] `CONTRIBUTING.md` atualizado.
- [ ] `SECURITY.md` atualizado.
- [ ] Links internos conferidos.

## Publicação

- [ ] Commits publicados na branch `main`.
- [ ] Arquivos publicados conferidos no repositório após o commit.
- [ ] Tag e release criadas somente quando explicitamente decididas — não são consequência automática deste checklist.
- [ ] Licença definida somente quando explicitamente decidida.
