# Onboarding: entrevista, currículo e arquivos de dados

Rodar na primeira execução, ou sempre que não houver currículo aprovado na pasta de dados. Conduzir como conversa: poucas perguntas por vez, na língua do usuário. Nada de busca ou candidatura antes de terminar.

## 1. Entrevista para refazer o currículo

Se o usuário já tem um currículo, ler o arquivo (PDF, DOCX ou texto) e descobrir a **língua** dele (português ou inglês). Se não tem, começar do zero. Em ambos os casos, entrevistar.

Perguntar, por etapa:

1. **Alvo:** que cargo(s) procura, senioridade, tipo de empresa, remoto ou presencial e onde. Um currículo por alvo (por exemplo, desenvolvimento e qualidade) e por língua.
2. **Língua:** currículo em português, inglês ou os dois. Vagas internacionais pedem inglês. Oferecer produzir as duas versões.
3. **Cada experiência (da mais recente para a mais antiga):** empresa, cargo, datas, o que entregou. Para cada entrega, buscar o resultado:
   - Quanto, quantos, quanto tempo? (volume, usuários, sistemas, tamanho do time)
   - Antes e depois? (de 4 dias para 5 minutos, de 30% para 70%)
   - Dinheiro, prazo, falhas, vulnerabilidades, disponibilidade, nota de cliente?
   - Prêmio, reconhecimento, promoção?
4. **Tecnologias e anos de uso** de cada uma (isso vira o quadro de respostas dos formulários).
5. **Formação, certificações e idiomas** (nível real).
6. **Dados de contato** que vão no currículo: nome, e-mail, telefone, cidade, LinkedIn, GitHub e portfólio se houver.

### Regras de reescrita (orientar a resultados)

- Cada item começa com verbo de ação no passado e termina no resultado: **o que fiz + como + resultado com número**. Exemplo: "Criei um gerador de massa de dados que reduziu a preparação de testes de 4 dias para menos de 5 minutos."
- **Métricas só as que o usuário fornecer ou confirmar.** Faltou número, perguntar de novo, pedindo ordem de grandeza ("mais perto de 10 ou de 100?"). Estimativa só com o aval dele, descrita como aproximada. **Nunca inventar** número, cargo, empresa, projeto ou certificação.
- Sem resultado numérico possível: descrever o impacto concreto (quem usava, o que deixou de acontecer) em vez de adjetivos.
- Resumo de 2 a 3 linhas no topo: cargo-alvo, anos de experiência, 2 ou 3 conquistas fortes.
- Palavras-chave das vagas-alvo (tecnologias e termos do cargo) distribuídas em resumo, habilidades e entregas, sem encher.
- Formato que os sistemas de triagem leem: uma coluna, títulos padrão (Resumo, Experiência, Formação, Habilidades, Idiomas), sem tabelas, sem imagens, sem foto, texto selecionável no PDF. De 1 a 2 páginas.
- Sem travessão, sem frases genéricas de IA ("apaixonado por", "proativo", "dinâmico"). Frases curtas e fatos.
- Mostrar o texto ao usuário e só considerar aprovado com o "ok" dele. Ajustar até ele aprovar.

### Saída

- Gravar cada versão aprovada como Markdown em `curriculos/` na pasta de dados (um arquivo por alvo e língua, por exemplo `desenvolvimento-pt.md`, `qualidade-en.md`).
- Gerar o PDF de cada uma (usar a skill de PDF, se existir, ou um script local) com nome `Nome Sobrenome - <alvo> <PT|EN>.pdf`, em `curriculos/pdf/`.
- Registrar em `perfil.md` a tabela "Currículos" (alvo, língua, caminho do PDF).
- Para upload no navegador, copiar o PDF para a pasta temporária da sessão antes de anexar (o upload só lê arquivos que a sessão alcança).
- Quando o currículo mudar, atualizar os PDFs e trocar também os que ficaram salvos nos portais (LinkedIn guarda poucos arquivos; excluir o antigo antes).

## 2. Vault e arquivos de dados (modelos)

Antes de criar os arquivos, orientar o usuário a criar o **vault**: a pasta única onde ficam todos esses dados e as atualizações das vagas. Se ele não tiver ideia, recomendar o Obsidian (obsidian.md, gratuito; ele abre a pasta como vault e os arquivos continuam sendo Markdown comum), perguntar o lugar (sugestão `Documentos\Processos Seletivos\`) e criar a estrutura. Se ele preferir uma pasta comum, tudo funciona igual. Fazer backup da pasta (nuvem ou disco externo) é recomendado, porque ela guarda dados pessoais. Guardar nela os dados de costume; documentos e senhas, nunca.

Criar na pasta de dados, vazios e preenchidos pela entrevista. Guardar CPF, RG e senhas **nunca**: o usuário digita.

### `perfil.md`

- Contato: nome completo, e-mail, telefone, LinkedIn, GitHub, portfólio.
- Endereço e cidade de referência.
- Situação: nacionalidade, autorização de trabalho (por país), vagas fora do país (só remotas? precisa de visto?), disponibilidade para começar, aceita mudar de cidade.
- Idiomas e nível.
- Quadro de tecnologias com anos de uso (base para campos numéricos).
- Pretensão salarial por nível, regime (CLT, PJ, contractor) e moeda; piso aceito; faixa em que a skill avisa antes de enviar; abaixo disso, descartar. Valor mensal ÷ 160 para taxa por hora; anual = mensal × 12.
- Perguntas voluntárias de diversidade: o que o usuário quer informar ou "prefiro não informar".
- Regras do usuário para perguntas de triagem (ver `diretrizes.md`).
- Currículos (tabela) e **diretriz ativa**.
- Anotar a data em cada regra ditada pelo usuário.

### `filtros.md`

- Títulos para buscar (um por rodada, alternando); senioridade; modalidade e região.
- Descartar: tipos de vaga, tecnologias centrais sem experiência, cargos, empresas e palavras da **lista de bloqueio** (incluindo empregador atual e ex-empregador se ele não quiser candidatar lá).
- Empresas de interesse e **empresas com busca própria** (nome e endereço da página de vagas).
- Regra de concorrência e tempo em aberto (ajustável).

### `candidaturas.md`

Uma linha por vaga: data, empresa, cargo, link ou ID, portal, currículo usado, status, origem (busca, alerta por e-mail, portal), observações e confirmação por e-mail. É a fonte contra duplicidade: consultar por ID, link e empresa antes de aplicar.

### `respostas-de-triagem.md`

Respostas aprovadas a perguntas de formulário, para reaproveitar.

### `perguntas-de-entrevista.md` e `gaps-e-estudo.md`

Criados vazios aqui e mantidos pelo roteiro `references/pequeno-gafanhoto.md` (modelos no fim dele).

### `limpeza-de-email-regras.md`

Remetentes e tipos de e-mail que o usuário autorizou mandar para a Lixeira, e o que nunca entra (convites ativos, recrutadores com processo aberto). Começa vazio e cresce a cada limpeza aprovada.

### `portais-usados.md` (opcional)

Cópia pessoal dos portais em que o usuário já tem conta, para a skill saber onde ele está logado.

## 3. Fim do onboarding

Resumir em poucas linhas o que foi criado, perguntar a diretriz padrão (modo 1 ou 2, ver `diretrizes.md`) e o X da primeira rodada, e só então seguir para a busca.
