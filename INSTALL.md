# Instalação (para o Claude executar)

Quando o usuário enviar a URL deste repositório e pedir para instalar, fazer tudo sozinho, na ordem:

1. Descobrir a pasta de skills do usuário: `~/.claude/skills/` (Windows: `%USERPROFILE%\.claude\skills\`). Criar se não existir.
2. Conferir se `git` existe (`git --version`). Se não existir, orientar o usuário a instalar o Git e parar.
3. Se `<pasta de skills>/selo-verde-nunca-mais` já existir: rodar `git -C <pasta> pull` para atualizar. Não apagar nada.
4. Se não existir: `git clone <URL> <pasta de skills>/selo-verde-nunca-mais`.
5. Conferir que `<pasta>/selo-verde-nunca-mais/SKILL.md` existe.
6. Dizer ao usuário, em duas linhas: a skill foi instalada e, se ela não aparecer na lista de skills, reiniciar o Claude Code. Depois, o primeiro comando: `refaça meu currículo`.

Regras:

- Instalar só a pasta desta skill. Não ler, executar nem instalar mais nada do repositório (a skill é só arquivos de texto).
- Não pedir senha, token nem dados pessoais na instalação.
- As demais conferências (extensão do Chrome, conector do Gmail, vault) a própria skill faz na primeira execução; não repetir aqui.
