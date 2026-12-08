# Base de portais de candidatura

Portais e plataformas por onde já enviamos candidaturas (não são as empresas das vagas, e sim o canal). Cada seção traz o que pede e os cuidados. Regra geral: conta, senha, documentos e CAPTCHA são do usuário. Clicar por referência (`find`) e não por coordenada quando a página se mexe. Campo de upload: o arquivo precisa estar na pasta temporária da sessão.

## Resumo

| Portal | Tipo | Conta | Observação |
|---|---|---|---|
| LinkedIn (Easy Apply) | agregador | login do usuário | maior volume; ver seção |
| Gupy | sistema da empresa | login do usuário | apresentação personalizada |
| Lever | sistema da empresa | não pede | muitas vagas internacionais |
| Greenhouse | sistema da empresa | não pede | selects especiais |
| Ashby | sistema da empresa | não pede | perguntas sobre autorização nos EUA |
| InHire | sistema da empresa | não pede | uma pergunta por tela |
| Workable | sistema da empresa | não pede | formulário simples |
| Workday | sistema da empresa | cria conta | autofill erra muito |
| BambooHR | sistema da empresa | não pede | reCAPTCHA |
| iCIMS | sistema da empresa | cria conta | formulário em iframe |
| Recrutei | sistema da empresa | verificar | visto em candidaturas anteriores |
| Jobbol | agregador | não pede | repostagem de vagas de outras empresas |
| BairesDev | plataforma de alocação | login | home com jobId e fluxo próprio |
| Arc.dev | cadastro de talento | login Google | 7 passos |
| Lemon.io | cadastro de talento | login Google | perfil montado pelo LinkedIn |
| Proxify | cadastro de talento | login | avaliação técnica depois |
| VanHack | cadastro de talento | login LinkedIn | perfil, vídeo e preferências |
| Himalayas | agregador internacional | login Google | leva ao site da empresa |
| We Work Remotely | agregador internacional | não pede | leva a Greenhouse, Lever, Ashby |
| Remotive, Working Nomads, Remote OK, Wellfound | agregadores internacionais | variável | uso menor; ver seção |
| Portal Gupy geral | busca na Gupy | login Gupy | `portal.gupy.io/job-search/term=<termo>` |
| Portais próprios de empresas | site da empresa | cria conta | cada um tem cadastro e fluxo próprios |
| Plataformas de alocação (Toptal, Turing, Andela, Crossover, Deel, Remote.com, Oyster, Jobgether, Revelo) | alocação | conta e testes | marcar `aguardando usuario` |

## LinkedIn (busca e Easy Apply)

- Busca por URL: `linkedin.com/jobs/search/?keywords=<termo>&location=<local>&f_WT=2,3&sortBy=DD` (f_WT: 2 remoto, 3 híbrido). Ler o texto da página para listar; o ID da vaga está em `currentJobId` ou `/jobs/view/<id>`.
- "Candidatura simplificada" é Easy Apply. Sem ela, "Candidatar-se" abre o site da empresa em nova aba (outro portal desta lista).
- Easy Apply tem em geral 4 páginas: contato (vem do perfil), currículo, perguntas da empresa, revisão e envio.
- Currículo: o LinkedIn guarda versões antigas e poucos arquivos. Marcar o certo pelo **nome** (a lista reordena). Para subir, clicar em "Carregar currículo" cria o campo; então usar o upload do navegador no `input type=file`. Excluir a versão antiga em `linkedin.com/jobs/application-settings/`.
- Fechar a janela no meio abre "Salvar esta candidatura?": não escolher Descartar (pelo X volta ao formulário).
- Envio: "Enviar candidatura"; se o clique por coordenada não registrar, clicar pela referência. A janela final oferece Premium: fechar sem ativar.
- Confirmação por e-mail: remetente `jobs-noreply@linkedin.com`, assunto "sua candidatura foi enviada à <empresa>".
- Alertas de vagas por e-mail: `from:(jobs-noreply@linkedin.com OR jobalerts-noreply@linkedin.com OR jobs-listings@linkedin.com) newer_than:14d` (somente leitura; validar cada vaga no LinkedIn).
- "Mais de 100 pessoas clicaram em Candidate-se" conta como 100 ou mais candidaturas.

## Gupy

- Endereço: `<empresa>.gupy.io/jobs/<id>`; "Candidatar-se" leva a `/candidates/signin`. Login do usuário (e-mail ou CPF e senha, Google ou LinkedIn). Depois do login o fluxo segue na mesma aba.
- Fluxo: dados adicionais (indicação, trabalha na empresa, onde achou), perguntas da empresa, pop-up "Apresente-se" (usar "Personalizar candidatura" e escrever a apresentação).
- Perguntas da empresa não se editam depois de enviadas: conferir antes de "Salvar e continuar". Campos sem asterisco são opcionais.
- Quirk: radios e textareas não aparecem inteiros na árvore de acessibilidade; preencher por JavaScript (setter nativo do textarea e clique no radio pelo texto do label).
- Respostas só com perfil e currículo, nunca com respostas de treino de entrevista.

## Lever, Workable, Recrutei

- Páginas de candidatura sem conta: nome, e-mail, telefone, currículo (campo de arquivo), LinkedIn e perguntas da vaga. Lever também aparece como Easy Apply do LinkedIn.
- Conferir a mensagem de sucesso ao final e registrar.

## Greenhouse

- Endereço: `job-boards.greenhouse.io/<empresa>/jobs/<id>`. Sem conta.
- Campos: nome, e-mail, país, telefone, cidade (opcional), currículo (upload), LinkedIn e perguntas da vaga.
- Selects (react-select): `form_input` só digita e não seleciona. Clicar no campo, digitar a opção e apertar Enter. Para país, digitar o nome em inglês.
- Taxa por hora em USD: valor mensal ÷ 160.
- Envio: "Submit application"; confirmação "Thank you for applying" (`/confirmation`).

## Ashby

- Endereço: `jobs.ashbyhq.com/<empresa>/<id>/application`. Sem conta, página única.
- Campos: nome legal completo, e-mail, currículo (upload), telefone, LinkedIn (em geral obrigatório), GitHub e portfólio (opcionais).
- Perguntas sobre autorização de trabalho e patrocínio de visto: responder a verdade, conforme `perfil.md`.
- Botão "Upload file" no topo tenta autofill; preencher à mão é mais seguro.

## InHire

- Endereço: `<empresa>.inhire.app/vagas/<id>/<slug>`. Sem conta.
- Etapa 1: nome, e-mail, celular com DDD, LinkedIn, currículo e pretensão (pode ser só PJ). "Continuar inscrição" fica cinza até o upload terminar.
- Etapa 2: uma pergunta por tela. Texto livre: digitar e Enter (o layout se mexe, preferir Enter a clicar em "OK"). Múltipla escolha: clicar nas opções. O botão "Enviar" no fim é o definitivo.
- Cuidado: no Chrome controlado pela extensão a página pode ficar em tela de carregamento. Se acontecer, pedir ao usuário para abrir o link na aba dele e continuar lá. Overlays não aparecem na árvore de acessibilidade: ler e clicar por captura de tela.

## Workday

- Exige criar conta (e-mail e senha): o usuário cria a senha; a skill preenche o resto depois do login.
- Fluxo: Autofill with Resume, My Information, My Experience, Application Questions, Review, Submit.
- O autofill erra bastante: nome em maiúsculas, CEP misturado com telefone, cidade do currículo, experiências com títulos e empresas trocados e duplicadas. Sempre conferir e corrigir com `perfil.md`.
- Usar `find` e `form_input` por referência; em listas nativas clicar, digitar a opção e Enter. Estado: digitar o nome e Enter.
- Perguntas de IA e consentimentos: escolher a opção que protege os dados. Declaração "atesto cumprir todos os requisitos" é do usuário.

## BambooHR

- Endereço: `<empresa>.bamboohr.com/careers/<id>`. Sem conta; o formulário abre na mesma página.
- País vem com United States por padrão: trocar para o país do usuário pela busca da lista (depois o estado vira texto).
- reCAPTCHA "Não sou um robô": o usuário resolve; depois clicar em "Enviar aplicativo".

## iCIMS

- Cadastro com e-mail, privacidade e senha: do usuário.
- O formulário roda dentro de um iframe que o Chrome controlado não enxerga: sem upload nem busca de campos pela árvore; só captura de tela e clique por coordenada. Trocar o currículo importado pelo certo é feito pelo usuário (botão "Replace Resume"). Se travar, marcar `aguardando usuario`.

## Jobbol

- `jobbol.com.br/candidatura/<id>`. Sem conta. Campos: nome, sobrenome, celular, e-mail (duas vezes), currículo.
- Recusar cookies opcionais; desmarcar "Avise-me quando abrir mais oportunidades" (vem marcado). Layout se mexe após o upload: usar referência. Confirmação "Sim, enviar agora" e protocolo.
- É agregador: repostou vaga de outra empresa; há cópias por cidade, usar a mais próxima do usuário.

## BairesDev

- Plataforma de alocação com site próprio de candidatos; a home abre com `jobId` e o fluxo pode pedir login (sessão expira). Registrar o número da candidatura. Mantém e-mails de testes pendentes: não apagar sem o usuário pedir.

## Cadastros de talento (Arc.dev, Lemon.io, Proxify, VanHack)

- O usuário entra com a conta (Google ou LinkedIn); depois a skill preenche o perfil com `perfil.md` e envia.
- **Arc.dev:** `arc.dev/d/get-started/developer`, 7 passos (função e senioridade, habilidades com anos, preferências, expectativa de vaga fixa, freelance, LinkedIn e currículo, foto). Menus de anos e horário são listas próprias: clicar, esperar 1 segundo e clicar na opção. O botão "Add new" muda de lugar a cada habilidade: conferir antes de clicar.
- **Lemon.io:** `me.lemon.io`; perfil montado pelo LinkedIn, com taxa por hora, horas, início e fuso. Cada experiência pede "Project overview" em texto livre (só fatos do currículo). Tecnologias e anos importados do LinkedIn vêm inflados: conferir.
- **Proxify:** `talent.proxify.io/apply`, 4 passos. O sistema lê o CV e infla anos: corrigir com `perfil.md` e preencher os obrigatórios. Lista de nível pode abrir para cima, exige scroll interno. Depois vêm avaliação técnica e entrevistas por e-mail.
- **VanHack:** entrada pelo LinkedIn (sem senha), `app.vanhack.com/next-steps`. Perfil: cargo, anos, currículo, país, inglês e habilidades com anos. Dropdowns personalizados são instáveis (selecionar por teclado erra); clicar nos itens ou clicar via JavaScript em `[role=menuitemradio]`. Vídeo de apresentação e preferências de salário e mudança ficam para o usuário gravar e decidir.
- Em todos: não aceitar a leitura automática do currículo sem conferir, porque ela infla anos de tecnologia.

## Portais internacionais de vagas remotas

- **Himalayas:** `himalayas.app/jobs?q=<termo>&country=<país>&sort=recent`. Muita vaga antiga: olhar só as dos últimos 7 dias. A candidatura leva ao site da empresa (Teamtailor, Gupy, etc.) ou pede cadastro; o pop-up de IA se pula com "I'm ready to apply".
- **We Work Remotely:** `weworkremotely.com/remote-jobs/search?term=<termo>`; poucas vagas, bom filtro "Anywhere in the World"; leva a Greenhouse, Lever e Ashby.
- **Remotive:** `remotive.com/api/remote-jobs?search=<termo>`. **Working Nomads:** `workingnomads.com/api/exposed_jobs/`. Uso ocasional.
- **Remote OK:** pouco útil (salário só no Premium). **Wellfound:** a navegação pode ser barrada; só com o usuário.
- Melhor rendimento: vagas da própria empresa em Greenhouse, Lever e Ashby, que abrem sem conta.
- Buscar em inglês, com filtro "worldwide", "LATAM" ou o país do usuário. Descartar vaga restrita a outra região, que exija autorização local sem aceitar contractor, ou que não seja 100% remota. Currículo na versão em inglês. Salário em USD: usar a tabela do `perfil.md`.

## Portal Gupy geral e portais próprios de empresas

- Gupy: `portal.gupy.io/job-search/term=<termo>?workplaceTypes[]=remote` (ver páginas 1 e 2; variar o termo).
- Portais próprios (cada empresa tem cadastro e login): olhar a cada rodada os de `filtros.md`, "Empresas com busca própria". Cadastro novo exige e-mail com código, senha, CPF e nascimento, que são do usuário; a skill preenche o resto. Áreas de atuação vêm pré-marcadas do cadastro antigo: conferir e tirar o que não consta no perfil.
- Em formulários com diversidade, usar o que o usuário definiu em `perfil.md`.
