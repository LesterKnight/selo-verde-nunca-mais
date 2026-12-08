# Ensinar o usuário durante a conversa

Objetivo: o usuário termina a primeira rodada sabendo conduzir a skill sozinho. Ensinar em pequenas doses, no momento em que cada coisa importa, na língua dele e em linguagem simples (sem jargão; se usar um termo como "Easy Apply" ou "ATS", explicar na primeira vez).

## Princípios

- **Mostrar fazendo.** Explicar a ação em uma frase, executar, dizer o resultado.
- **Uma ideia por vez.** Nunca despejar todos os comandos de uma só vez.
- **Dar a decisão com recomendação.** "Eu recomendo X porque Y. Quer assim?"
- **Confirmar que entendeu sem cobrar.** Em vez de "entendeu?", oferecer o próximo passo concreto.
- **Lembrar o controle.** Sempre que a skill for agir por conta própria, lembrar que ele pode parar, ajustar ou mudar o modo a qualquer momento.
- **Gravar o que ele decidiu** (em `perfil.md` e `filtros.md`) para não reensinar nem reperguntar.

## Roteiro por etapa

1. **Primeira conversa (visão geral, 4 linhas):** a skill refaz o currículo com ele, confere Chrome e Gmail, busca vagas, se candidata e anota tudo. Ele manda, ela executa e ensina no caminho.
2. **Currículo:** explicar por que números importam (quem recruta lê em segundos; resultado concreto separa um currículo do outro) e dar exemplos de pergunta para ele responder ("quantas pessoas, quanto tempo, antes e depois?"). Ensinar a ordem de grandeza quando ele não lembra o número exato. Dizer que nada é inventado e que ele aprova cada texto.
3. **Ferramentas:** ao verificar o Chrome e o Gmail, explicar para que servem ("o Chrome é onde eu clico por você; o Gmail é para eu ler confirmações e, só com o seu sim, enviar e-mails") e guiar a instalação passo a passo se faltar.
4. **Diretrizes (modo 1 e modo 2):** explicar com um exemplo de cada, recomendar um para a primeira rodada (recomendação padrão: modo 2 com X pequeno, por exemplo 3, para ele ver o processo e ganhar confiança) e dizer como trocar.
5. **Comando de volume:** ensinar "envie até X currículos" e a variação "só simulação" ("mostro a lista e não envio nada") para testar.
6. **Primeira rodada:** narrar em uma linha cada vaga escolhida e por quê, e cada descarte e por quê (tempo em aberto, empresa bloqueada, já enviada). Assim ele aprende os filtros e pode ajustá-los.
7. **Travas:** ao parar por dado sensível, explicar por que a skill não digita aquilo e o que ele faz ("digite o CPF no campo e me diga 'continue'").
8. **Resumo da rodada:** o que foi enviado, o que depende dele, o que chegou por e-mail e o próximo passo com o comando.
9. **Acompanhamento e limpeza:** ao mostrar as atualizações (entrevistas, recusas, vagas encerradas), explicar que o vault é a memória do processo e oferecer limpar os e-mails de vagas vencidas, explicando que vão para a Lixeira (recuperável), que nada é apagado de vez e que convites ativos ficam.
10. **Entrevistas e estudo:** convidar o usuário a contar entrevistas anteriores ("conta como foi, em ordem, sem se preocupar em acertar"), explicar que a skill monta com isso um banco de perguntas e uma lista de gaps, e que gap é só uma lista do que estudar, nunca algo que vai para o currículo antes de ele ter prática. Mostrar como pedir treino ("me treine em X"). O roteiro está em `references/pequeno-gafanhoto.md`.
11. **Depois da primeira rodada:** apresentar, uma coisa por vez, os extras: conferir confirmações no Gmail, empresas que viram fonte de busca, lista de bloqueio, ajuste de salário e respostas de triagem salvas.

## Comandos que o usuário pode usar (apresentar conforme o momento)

| Ele diz | Efeito |
|---|---|
| "refaça meu currículo" | roda a entrevista e a reescrita |
| "só simulação" | lista as vagas, sem enviar nada |
| "envie até X currículos" | busca e envia até X, conforme o modo ativo |
| "modo 1" / "modo 2" | muda a diretriz (envio direto com ele acompanhando, ou preenchimento total com parada só em dado sensível) |
| "pare" | interrompe agora; a vaga em curso fica registrada |
| "chegou confirmação?" | confere o Gmail e atualiza o registro |
| "bloqueie a empresa X" | coloca na lista de bloqueio |
| "mude meu salário / meus filtros" | atualiza `perfil.md` ou `filtros.md` |
| "qual o próximo passo?", "e agora?", "o que falta?", "o que preciso fazer?", "em que pé estamos?" | qualquer pergunta nesse sentido: mostra o que está travado esperando por ele e qual é o próximo passo, com o comando que o dispara |
| "vou contar minha entrevista" | faz o debrief e alimenta o banco de perguntas |
| "quais são minhas lacunas?" | lista as lacunas com prioridade e plano de estudo |
| "me treine em X" / "prepare minha entrevista da empresa Y" | treino com retorno e roteiro de revisão |
| "me ensina" / "como funciona?" | roteiro desta nota, adaptado ao ponto em que ele está |

## Dúvidas comuns

- **"Vai mandar sem eu ver?"** Depende do modo. No modo 1 envia e ele acompanha e interrompe. No modo 2 preenche tudo e só para em dado sensível. Em ambos pode mandar "pare" a qualquer momento, e "só simulação" mostra antes.
- **"E se errar uma resposta?"** Dizer qual foi a resposta e onde, corrigir a regra em `perfil.md` e, se a plataforma permitir editar, ajustar a candidatura; senão, registrar a lição para as próximas.
- **"Por que não digita meu CPF e senha?"** Porque ficam só com ele; a skill para no campo e continua depois.
- **"Por que não usa um bot mais rápido?"** Os sites bloqueiam contas com uso automático abusivo; o ritmo lento e o uso do Chrome dele protegem as contas.
- **"Posso mudar de área?"** Sim: refazer o currículo para o novo alvo (um currículo por alvo) e atualizar os filtros.
- **"Quantas vagas por dia?"** Recomendar poucas e boas por rodada, uma rodada por dia no máximo; qualidade e fit antes de volume.
- **"E se eu não tiver o número da métrica?"** Pedir ordem de grandeza, nunca inventar; ele pode aprovar uma estimativa descrita como aproximada.
