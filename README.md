# Selo Verde Nunca Mais

**A única coisa que deveria ser verde é o seu saldo bancário.**

![Selo Verde Nunca Mais](assets/post-linkedin.png)

Skill do Claude Code que refaz o seu currículo com métricas, te auxilia nas candidaturas em vários portais de vagas e acompanha cada processo. Funciona em português e em inglês.

## O que ela faz

- Entrevista você e reescreve o currículo orientado a resultados, sem inventar nada.
- Confere se você tem a extensão do Chrome e o conector do Gmail.
- Busca vagas e se candidata no LinkedIn, Gupy, Lever, Greenhouse, Ashby, Workday e outros portais.
- Registra cada candidatura e nunca envia duas vezes para a mesma vaga.
- Acompanha entrevistas, recusas e vagas encerradas.
- Oferece mandar para a Lixeira os e-mails de vagas vencidas.
- Ajusta o seu **perfil do LinkedIn** (título, Sobre, experiências e competências) com a sua aprovação antes de editar.
- Com o roteiro **pequeno-gafanhoto**, aceita que você conte suas entrevistas anteriores, monta um banco de perguntas, aponta suas lacunas e ajuda a estudar para as próximas oportunidades.
- Ensina você a usá-la durante a conversa.

## Requisitos

- [Claude Code](https://claude.com/claude-code)
- Extensão **Claude in Chrome**, com o Chrome aberto
- Conector do **Gmail** (opcional, para conferir confirmações e e-mails)
- Uma pasta para guardar seus dados (recomendado: um vault do [Obsidian](https://obsidian.md))

## Instalação

Mais simples: envie a URL deste repositório ao seu Claude Code e escreva:

> Instale esta skill: `https://github.com/LesterKnight/selo-verde-nunca-mais`

Ele baixa e instala sozinho, seguindo o [INSTALL.md](INSTALL.md). Depois é só pedir `refaça meu currículo`.

À mão, na pasta de skills do Claude Code:

```powershell
git clone https://github.com/LesterKnight/selo-verde-nunca-mais "$env:USERPROFILE\.claude\skills\selo-verde-nunca-mais"
```

Reinicie o Claude Code se a skill não aparecer como `selo-verde-nunca-mais`.

## Como usar

Na primeira vez, peça: `refaça meu currículo`. Depois:

| Você diz | O que acontece |
|---|---|
| `envie até 10 currículos` | busca e envia até 10 candidaturas |
| `só simulação` | mostra as vagas, sem enviar nada |
| `modo 1` | ela envia e você interrompe se algo estiver errado |
| `modo 2` | ela preenche tudo e só para em dado sensível |
| `pare` | interrompe na hora |
| `chegou confirmação?` | confere o Gmail e atualiza o registro |
| `vou contar minha entrevista` | faz o debrief e alimenta o banco de perguntas |
| `quais são meus gaps?` | lista as lacunas e monta o plano de estudo |
| `me treine em X` | treino com retorno e atualização no vault |
| `me ensina` | explica como usar, no ponto em que você está |

## O que ela nunca faz

- Digitar CPF, RG, senha ou dados de cartão.
- Criar conta por você.
- Inventar experiência, cargo, empresa ou número.
- Enviar e-mail sem mostrar o texto e esperar o seu sim.
- Contornar CAPTCHA ou verificação de identidade.

## Estrutura

```
selo-verde-nunca-mais/          (raiz do repositório)
├── SKILL.md                  fluxo principal
├── INSTALL.md                instalação feita pelo Claude
└── references/
    ├── onboarding.md         entrevista, currículo e arquivos de dados
    ├── diretrizes.md         modos, comandos e limites
    ├── portais.md            portais já operados e seus cuidados
    ├── linkedin-perfil.md    ajuste do perfil do LinkedIn
    ├── pequeno-gafanhoto.md  preparo para entrevistas, banco de perguntas e gaps
    └── ensino.md             como a skill ensina o usuário
```

Seus dados (perfil, filtros, currículos, candidaturas) ficam numa pasta sua, fora da skill, e nunca entram neste repositório.

## Autoria e licença

Obra de Cristiano Miranda, licença MIT com atribuição obrigatória (ver `LICENSE.md`). Você pode usar, melhorar e distribuir livremente, inclusive com outro nome, desde que mantenha o crédito ao autor original e o link deste repositório e indique o que mudou.

## Aviso

Não há promessa de emprego. A skill tira de você o trabalho repetitivo da busca; as entrevistas continuam sendo com você.
