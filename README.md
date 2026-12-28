# PCM — Project Continuity Mechanism

Método replicável para desenvolver software com agentes de IA sem perder continuidade, evidência nem autoridade.

## Instalação

Clone este repositório:

```bash
git clone https://github.com/n1imp/pcm.git
```

Copie as pastas `.pcm/` e `templates/` para a raiz do seu projeto e siga as instruções contidas nelas para registrar estado, decisões e evidências.

## Princípios

- O proprietário autoriza: nenhuma ação relevante acontece sem autorização explícita do proprietário.
- Ninguém aprova o próprio trabalho: quem executa não é quem revisa e aprova.
- `PARTIAL` nunca vira `PASS` sem evidência: resultado parcial só é promovido com evidência verificável.
- Estado recuperável: o estado do projeto deve poder ser retomado a qualquer momento, por qualquer agente ou pessoa.
- Spec/ADR antes do código: especificações e decisões de arquitetura (ADRs) precedem a implementação.
- Segredos fora do repositório: credenciais e segredos nunca são versionados.

## Fluxo

Veja [WORKFLOW.md](WORKFLOW.md) para o fluxo completo: autorização → spec → execução → evidência → revisão → decisão.
