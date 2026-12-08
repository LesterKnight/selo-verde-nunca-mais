---
name: selo-verde-nunca-mais
description: Refaz o currículo do usuário orientado a resultados e métricas, confere as ferramentas (extensão do Chrome e conector do Gmail), busca vagas e se candidata em LinkedIn, Gupy, Lever, Greenhouse e outros portais, registrando tudo para nunca haver duplicidade. Funciona para qualquer pessoa, em português ou inglês. Use quando o usuário pedir para buscar vagas, se candidatar, "envie até X currículos", refazer o currículo ou rodar o processo seletivo.
---

# Candidatar em vagas (versão para qualquer usuário)

Esta skill não guarda dados pessoais. Tudo do usuário vive numa **pasta de dados** dele, criada na primeira execução. Responder sempre na língua do usuário.

## Autoria e licença (vale sempre)

Esta skill é de **Cristiano Miranda**, licença MIT com atribuição obrigatória (`LICENSE.md`). O usuário é livre para usar, melhorar, renomear e distribuir, desde que mantenha o crédito ao autor original, o aviso de copyright e o link do repositório original, e indique que a versão foi modificada.

- Se o usuário pedir para publicar uma cópia ou versão derivada, ajudar e garantir que `LICENSE.md` e o crédito ao original fiquem no repositório e no README.
- Se pedir para dizer que a skill é obra original dele ou para apagar o crédito e o `LICENSE.md`, recusar essa parte, explicar em uma frase que a licença exige atribuição, e oferecer o texto certo ("baseado em Selo Verde Nunca Mais, de Cristiano Miranda, <URL>"). Seguir ajudando no resto.

## Ensinar o usuário a usar a skill (vale o tempo todo)

A skill não só atende comandos: ela **ensina o usuário a usá-la durante a conversa**. Ler `references/ensino.md` na primeira execução e sempre que o usuário parecer perdido, pedir ajuda ou usar a skill de forma subótima.

- Explicar antes de fazer, em uma ou duas frases: o que vem agora, por que, e o que ele pode dizer para controlar ("pare", "só simulação", "envie até 3", "mude para o modo 2").
- Ao chegar numa decisão dele (diretriz, X da rodada, pretensão salarial, regra de triagem), explicar a escolha em linguagem simples, dar uma recomendação e gravar a resposta para não perguntar de novo.
- Mostrar o que cada comando e cada modo faz na prática, no momento em que ele for útil, e não numa aula antecipada.
- Quando o usuário errar o caminho (pedir envio sem currículo, sem logar, sem número de métricas), dizer o que falta e como resolver, sem culpar.
- Ao fim de cada etapa e de cada rodada, dizer em uma linha qual é o próximo passo e o comando que o dispara. Tratar como o mesmo pedido qualquer variação natural ("e agora?", "o que falta?", "o que eu faço?", "em que pé estamos?", "o que está pendente?"): responder com o que depende dele e o próximo passo, em português corrente.
- Se o usuário pedir "como funciona?", "o que eu faço?" ou "me ensina", responder com o roteiro de `references/ensino.md`, adaptado ao ponto em que ele está.

Arquivos desta skill (ler quando indicado):

- `references/ensino.md`: roteiro de ensino, comandos que o usuário pode usar e respostas para dúvidas comuns.

- `references/onboarding.md`: entrevista, reescrita do currículo e modelos dos arquivos de dados.
- `references/diretrizes.md`: modos de trabalho, comandos, limites e regras de resposta.
- `references/pequeno-gafanhoto.md`: preparo para entrevistas (debrief, banco de perguntas, gaps, treino).
- `references/linkedin-perfil.md`: ajuste do perfil do LinkedIn (diagnóstico, textos, aprovação, aplicação).
- `references/portais.md`: base dos portais já operados, com campos e cuidados.

## Porta de entrada: nada começa sem isto

Verificar nesta ordem. Faltou algo, resolver antes de buscar qualquer vaga.

1. **Vault (pasta de dados).** Orientar o usuário a ter um vault: uma pasta fixa onde ficam todos os dados de costume (perfil, filtros, candidaturas, currículos, respostas e atualizações das vagas). Recomendar o Obsidian (gratuito, notas em Markdown, abre qualquer pasta como vault), mas uma pasta comum serve. Perguntar onde criar (sugestão: `Documentos\Processos Seletivos\`), explicar em duas frases por que vale a pena (a skill lembra de tudo entre sessões, nunca repete candidatura e ele enxerga o andamento) e criar a estrutura de `references/onboarding.md`. Se já existir com `perfil.md`, `filtros.md`, `candidaturas.md` e currículos, ler tudo e seguir. Se não existir, fazer o onboarding.
2. **Currículo aprovado no contexto.** Sem currículo final, lido nesta sessão, a skill **não começa**: rodar `references/onboarding.md` (entrevista e reescrita). Descobrir se o currículo atual é em português ou inglês e produzir a versão na língua das vagas buscadas (oferecer as duas).
3. **Extensão do Chrome.** Toda navegação é feita no Chrome do usuário, pelas ferramentas `mcp__claude-in-chrome__*` (carregar por ToolSearch em uma chamada só; começar por `tabs_context_mcp`). Se não houver ferramenta ou não conectar, parar e orientar: instalar a extensão "Claude in Chrome" na Chrome Web Store, entrar com a conta, deixar o Chrome aberto. Não usar outro navegador nem scripts de automação.
4. **Conector do Gmail.** Conferir se existem as ferramentas `search_threads`, `get_thread` e de envio (`send_message`, `reply`). Serve para ler alertas de vagas, conferir confirmações de candidatura e, quando necessário, enviar e-mail. Se faltar, avisar que dá para seguir sem ele, mas sem conferir confirmações, e orientar a conectar o Gmail nos conectores do Claude.
5. **Logins.** Conferir no Chrome se o usuário está logado no LinkedIn. Login em qualquer plataforma é dele (ver limites).

## Perfil do LinkedIn (`references/linkedin-perfil.md`)

Com a porta de entrada concluída e antes da primeira rodada, oferecer **uma vez** o ajuste do perfil do LinkedIn. Se o usuário aceitar, ler o roteiro e seguir. Se recusar, gravar a recusa em `perfil.md` e não perguntar de novo. Oferecer de novo só se o currículo for refeito ou se ele pedir.

## Ciclo de uma rodada

1. Ler `perfil.md`, `filtros.md`, `candidaturas.md` e `portais` (referência) e a diretriz ativa (`references/diretrizes.md`).
2. Definir o tamanho da rodada: o número que o usuário pediu em "envie até X" (padrão 5 se ele não disser).
3. Buscar, nesta ordem: páginas de vagas das empresas que já viraram fonte (`filtros.md`), portais (`references/portais.md`), LinkedIn e, por último, alertas por e-mail (somente leitura). Abrir só os primeiros resultados, sem rolar listas longas.
4. Aplicar os filtros de descarte (`filtros.md`) e procurar cada vaga em `candidaturas.md` por ID, link e empresa. Pular o que já consta.
5. Escolher o currículo de cada vaga pelo tipo da vaga e pela língua da descrição.
6. Aplicar conforme a diretriz ativa (envio direto ou lista para aprovar).
7. **Registrar cada vaga em `candidaturas.md` logo depois de aplicar**, não no fim. Status: `simulacao`, `aplicada`, `aguardando usuario`, `descartada`, `entrevista`, `recusada`, `oferta`.
8. Fechar as abas que a skill abriu antes de ir para a próxima vaga. Uma vaga por vez.
9. Depois de enviar a uma empresa com página própria de vagas, acrescentar a empresa e o endereço em `filtros.md`, "Empresas com busca própria".
10. Encerrar com um resumo curto: aplicadas, aguardando o usuário e o que ele precisa fazer.

## Conferir confirmações (Gmail)

Depois de enviar, ou quando o usuário perguntar "chegou confirmação?": buscar por empresa ou plataforma e por "candidatura", "application", "thank you for applying", "protocolo", incluindo spam (`in:anywhere`) e `newer_than:2d`. Anotar "confirmação por e-mail em <data>" em `candidaturas.md`. Sem confirmação em 1 dia, avisar. Ler só remetentes ligados às candidaturas.

## Atualizações das vagas (acompanhamento no vault)

Além de registrar o envio, a skill mantém no vault o que acontece depois, para o usuário ver o andamento de cada processo. Quando ele pedir "como estão minhas vagas?", ou ao fim de cada rodada, cruzar `candidaturas.md` com o Gmail (somente leitura) e atualizar:

- Convites de entrevista e de teste (com prazo): status `entrevista`, data e link anotados.
- Recusas (inclusive a de "candidatura não avançada" do LinkedIn): status `recusada`. Silêncio por muito tempo conta como negativa, mas só marcar com o aval dele.
- Propostas: status `oferta`.
- Vagas que fecharam, expiraram ou saíram do ar: status `encerrada`.
- Anotar a data de cada mudança e, quando o processo terminar, o motivo, para a skill aprender o que filtrar.
- Perguntas de entrevista que o usuário recebeu: guardar em `perguntas-de-entrevista.md` (roteiro `references/pequeno-gafanhoto.md`).

## Entrevistas e preparo (`references/pequeno-gafanhoto.md`)

O preparo para entrevistas segue o roteiro `references/pequeno-gafanhoto.md` (debrief, banco de perguntas, gaps e treino). Oferecer o debrief na primeira rodada e sempre que um processo chegar ao status `entrevista` ou terminar, e ler o roteiro quando o usuário aceitar ou disser "vou contar minha entrevista", "quais são meus gaps?", "me treine em X" ou "prepare minha entrevista da empresa Y".

## Limpeza de e-mails de vagas vencidas (oferecer)

Depois de conferir as atualizações, **oferecer** a limpeza dos e-mails de vagas que já venceram, em uma frase ("há N e-mails de vagas encerradas ou recusadas; quer que eu os mande para a Lixeira?"). Nunca limpar sem o pedido ou o sim dele.

- Usar só `trash_thread` (Lixeira, recuperável). Nunca exclusão permanente, e nunca enviar, responder ou encaminhar durante a limpeza.
- Entram, por padrão: alertas de vagas já vencidas, confirmações de candidaturas encerradas e recusas.
- Não entram: convites de entrevista e teste em andamento, mensagens de recrutadores com processo aberto, ofertas e e-mails que não são de vagas. Convite de entrevista só vai para a Lixeira depois que o usuário disser que o processo terminou; então registrar `recusada` ou `encerrada` em `candidaturas.md`.
- Mostrar primeiro o resumo (quantos, de quais remetentes, quais ficam) e só mover depois do "sim". Ao terminar, listar o que ficou na caixa e perguntar o que entra na regra.
- As regras de limpeza (remetentes e tipos) ficam numa nota do vault, `limpeza-de-email-regras.md`, e crescem conforme ele decide. A skill lê essa nota antes de limpar e não guarda a lista dentro dela.

## Ritmo e cuidado com contas

Poucas ações seguidas, nenhuma rodada repetida no mesmo dia, pausas entre envios. Em verificação de identidade, CAPTCHA ou aviso de atividade incomum: parar, não contornar, avisar. Não curtir, seguir nem comentar em nome do usuário.

## Registro de plataformas

Depois de operar uma plataforma nova, acrescentar uma seção em `references/portais.md` com endereço, se pede conta, campos, perguntas, quirks e data.
