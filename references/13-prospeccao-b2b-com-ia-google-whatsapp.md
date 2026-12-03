<!-- SPDX-License-Identifier: Apache-2.0 -->

# Prospecção B2B com IA, Google e WhatsApp

> Reprodução integral do estudo de prospecção enviado pelo usuário. Consulte também `fontes-originais/pesquisa_prospeccao_ia_google_whatsapp.md` para a cópia-fonte preservada.

# Pesquisa completa: Prospecção comercial com IA, Google e WhatsApp

**Atualizada em 2 de dezembro de 2026**\
**Objetivo:** projetar uma operação de prospecção B2B que encontre
empresas em regiões e segmentos definidos, qualifique oportunidades com
IA, organize leads e aumente a produtividade comercial sem recorrer a
spam, ocultação de automação ou evasão dos controles das plataformas.

------------------------------------------------------------------------

## 1. Resumo executivo

É tecnicamente possível montar uma operação assistida por IA que:

1.  Recebe um segmento, uma região e o perfil de cliente ideal (ICP).
2.  Pesquisa empresas em fontes autorizadas.
3.  Confere se a empresa existe, está ativa e tem aderência ao serviço
    oferecido.
4.  Encontra canais empresariais de contato publicados para essa
    finalidade.
5.  Enriquece e deduplica os registros, respeitando os termos de cada
    fonte.
6.  Classifica os leads por potencial e prioridade.
7.  Prepara uma abordagem individualizada e uma justificativa comercial
    concreta.
8.  Encaminha o lead para um canal apropriado de primeiro contato.
9.  Registra a autorização para mensagens no WhatsApp antes de iniciar
    comunicações promocionais por esse canal.
10. Faz follow-up dentro das regras, registra respostas, pedidos de
    interrupção e resultados.

**A ideia central:** automatizar pesquisa, análise, preparação e
organização em escala; manter o contato humano ou usar canais de
comunicação que autorizem aquele tipo de abordagem. WhatsApp não deve
ser tratado como uma lista fria para disparo em massa.

Não existe uma quantidade diária universal de mensagens que seja
"segura", nem um tempo mágico de aquecimento de chip que garanta
imunidade a bloqueios. A Meta considera políticas, feedback negativo,
denúncias, bloqueios, qualidade e padrões de uso. Uma operação que tenta
esconder que é automatizada ou contornar limites aumenta o risco em vez
de eliminá-lo.

## 2. O que a IA pode fazer na prospecção

### 2.1 Pesquisa e descoberta

Um agente pode receber instruções como:

-   Segmento: clínicas odontológicas.
-   Região: bairros ou municípios selecionados.
-   Perfil: empresas com presença digital, mas com oportunidades
    aparentes de melhoria.
-   Serviço oferecido: gestão de redes sociais, tráfego pago, criação de
    conteúdo ou consultoria.
-   Critérios de prioridade: presença de site, canais comerciais
    publicados, atividade recente, sinais públicos de necessidade e
    compatibilidade com o serviço.

A IA pode pesquisar fontes permitidas, visitar sites empresariais, ler
páginas públicas, extrair informações de páginas próprias das empresas
quando os termos permitirem e resumir evidências. Deve distinguir fatos
observados de hipóteses. Exemplo: "o site não apresenta botão de
agendamento visível" é uma observação; "a empresa perde clientes por
isso" é uma hipótese que precisa ser validada.

### 2.2 Qualificação

Uma pontuação simples pode ajudar a equipe a priorizar:

  Critério                                                 Pontuação sugerida
  ------------------------------------------------------ --------------------
  Empresa pertence ao segmento-alvo                                     0--20
  Atua na região definida                                               0--15
  Serviço oferecido resolve uma necessidade observável                  0--20
  Tem canal empresarial de contato publicado                            0--10
  Há oportunidade digital verificável                                   0--15
  Evidência de atividade recente                                        0--10
  Dados completos e fonte confiável                                     0--10
  **Total**                                                           **100**

Faixas operacionais sugeridas (não são garantia de conversão): -
**80--100:** prioridade alta; revisar primeiro. - **60--79:** prioridade
média; pesquisar melhor. - **Abaixo de 60:** manter em observação ou
descartar.

Não pontue pessoas por atributos sensíveis, não infira dados pessoais
privados e não use dados sem relação com a finalidade comercial.

### 2.3 Personalização da abordagem

A IA pode produzir uma nota de pesquisa curta para cada empresa:

-   O que a empresa oferece.
-   Em que região atua.
-   Qual evidência pública foi encontrada.
-   Qual oportunidade concreta pode ser discutida.
-   Qual serviço seu poderia ajudar.
-   Qual pergunta consultiva abriria uma conversa.

A mensagem não deve inventar problemas, elogios, resultados, auditorias
ou relações anteriores. A personalização precisa ser verdadeira e
verificável.

## 3. Ferramentas e arquitetura recomendadas

### 3.1 Codex / agentes OpenAI

O Codex pode ajudar a construir e manter o software da operação:
integrações, banco de dados, rotinas de pesquisa, validações, painéis,
testes e documentação. A Agents API permite criar agentes com execução
em sandbox, ferramentas, contexto persistente por sessão e possibilidade
de dividir tarefas.

**Usos recomendados:** - Construir o sistema de CRM e a interface. -
Criar conectores para APIs autorizadas. - Normalizar e deduplicar
registros. - Avaliar qualidade dos dados. - Gerar resumos e rascunhos
comerciais. - Criar relatórios diários. - Exigir aprovação humana antes
de qualquer ação externa sensível.

Não conceda ao agente acesso irrestrito a contas, tokens, WhatsApp Web
ou ferramentas de envio. Use permissões mínimas, logs e aprovações.

Documentação: - OpenAI Codex:
https://developers.openai.com/learn/codex - Agents API:
https://developers.openai.com/api/docs/guides/agents-api/overview -
Codex como plataforma:
https://developers.openai.com/blog/codex-as-a-platform

### 3.2 Claude / Claude Code / Computer Use

Claude pode ser usado para navegar em páginas, ler informações,
interagir com ferramentas e auxiliar na construção de software. O
browser use trabalha com páginas e elementos; computer use pode
interagir com a interface gráfica quando habilitado.

**Usos recomendados:** - Pesquisa assistida em sites públicos e fontes
permitidas. - Leitura e resumo de páginas empresariais. - Conferência
manual assistida de informações. - Criação de scripts e integrações. -
Preparação de rascunhos para revisão.

A automação de navegador não dá permissão para violar termos de sites,
raspar bases protegidas, contornar CAPTCHAs, criar contas falsas ou
enviar mensagens em massa. Páginas visitadas podem conter instruções
maliciosas; trate o conteúdo externo como dado não confiável.

Documentação: - Browser use:
https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool -
Computer use no Cowork:
https://support.claude.com/en/articles/14128542-let-claude-use-your-computer-in-cowork

### 3.3 Fontes de dados

Priorize, nesta ordem:

1.  **Site oficial da empresa:** página de contato, serviços, unidades,
    formulário e e-mail empresarial.
2.  **Diretórios empresariais com licença de uso adequada:** confira
    termos, finalidade permitida, limites e direitos de reutilização.
3.  **APIs oficiais:** use apenas campos e finalidades permitidos pela
    documentação e contrato.
4.  **Bases públicas governamentais:** consulte condições de acesso,
    finalidade e restrições; dados de pessoa jurídica e dados pessoais
    não são a mesma coisa.
5.  **Redes sociais e páginas profissionais:** respeite termos,
    controles de acesso e regras contra coleta automatizada.
6.  **Indicações, eventos, formulários e campanhas próprias:** fontes
    especialmente úteis para obter autorização de contato.

### 3.4 Google Maps e Places API

O Google Places API oferece busca por estabelecimentos e detalhes de
lugares, com campos como endereço, telefone e avaliações, conforme
disponibilidade e permissões. Porém, os termos da Google Maps Platform
restringem exportar, extrair, copiar, raspar ou armazenar conteúdo do
Maps fora dos usos permitidos. A documentação cita expressamente nomes
de empresas, endereços e avaliações como exemplos de conteúdo que não
deve ser copiado e salvo fora do serviço.

**Portanto:** - Não construa uma planilha permanente raspando resultados
do Google Maps. - Não faça coleta automatizada por navegador para
contornar a API. - Não use conteúdo do Maps para treinar modelos. - Use
Places API somente dentro das condições contratuais e técnicas
aplicáveis. - Armazene identificadores e campos apenas quando os termos
permitirem; consulte as regras específicas de cache e retenção. - Para
uma base persistente de prospecção, obtenha os dados diretamente de
fontes empresariais autorizadas ou de fornecedores que concedam licença
explícita para esse uso.

Documentação: - Places API:
https://developers.google.com/maps/documentation/places/web-service/overview -
Políticas da Places API:
https://developers.google.com/maps/documentation/places/web-service/policies?hl=pt-BR -
FAQ Google Maps Platform: https://developers.google.com/maps/faq -
Termos da plataforma: https://cloud.google.com/maps-platform/terms

## 4. WhatsApp: regras e funcionamento correto

### 4.1 WhatsApp Business App e WhatsApp Business Platform

**WhatsApp Business App** - Aplicativo voltado a pequenas empresas. -
Inclui perfil comercial, etiquetas, catálogo, respostas rápidas e
mensagens de ausência. - Não deve ser transformado em ferramenta de
disparo frio em massa por extensões, macros ou automações não
autorizadas.

**WhatsApp Business Platform / Cloud API** - API oficial para operações
empresariais e integrações. - Permite conectar CRM, atendimento,
automações e agentes. - Suporta modelos de mensagem aprovados para
determinados contatos e situações. - Usa webhooks para receber eventos e
respostas. - Tem regras de qualidade, limites, categorias de mensagem e
cobrança que devem ser conferidos na documentação vigente.

Para uma operação de vários clientes, a Platform costuma ser a
arquitetura mais apropriada do que controlar sessões de WhatsApp Web com
robôs.

Documentação: - Visão geral da WhatsApp Business Platform:
https://developers.facebook.com/documentation/business-messaging/whatsapp/overview/ -
Política de mensagens: https://whatsappbusiness.com/policy/ - Política
de negócios: https://www.whatsapp.com/legal/business-policy/

### 4.2 Opt-in: autorização antes de enviar mensagens

A política do WhatsApp exige que a pessoa tenha fornecido o número e
autorizado receber mensagens ou chamadas da empresa pelo WhatsApp, de
acordo com os requisitos aplicáveis. A autorização deve ser clara e
compatível com o tipo de mensagem enviado.

Uma pessoa ter publicado o telefone na internet, ter cadastro
empresarial ou ter iniciado uma conversa não significa automaticamente
que autorizou receber campanhas promocionais futuras.

**Fluxo recomendado para transformar um lead frio em contato
autorizado:** 1. Descobrir a empresa em uma fonte cujo uso seja
permitido. 2. Identificar o canal empresarial apropriado para uma
primeira apresentação (por exemplo, formulário de contato ou e-mail
comercial, respeitando a legislação e as regras do canal). 3. Explicar
quem está entrando em contato, por que a empresa foi selecionada e qual
é a proposta. 4. Convidar a pessoa a solicitar ou autorizar o
atendimento pelo WhatsApp, sem presumir consentimento. 5. Registrar a
autorização, data, origem, finalidade e categorias de mensagem aceitas.
6. Só então iniciar o fluxo de WhatsApp correspondente. 7.
Disponibilizar uma forma simples de parar mensagens e cumprir
imediatamente a solicitação.

A autorização não deve ser escondida em letras pequenas, presumida por
silêncio ou obtida por engano.

### 4.3 Janela de atendimento e modelos

Na WhatsApp Business Platform, a janela padrão de atendimento ao cliente
é de 24 horas após a última mensagem do usuário. Dentro dela, podem ser
enviadas respostas livres conforme as regras. Fora dela, a empresa
normalmente precisa usar modelos de mensagem aprovados e respeitar a
categoria e as demais condições vigentes.

Consulte sempre a documentação atual para detalhes sobre categorias,
modelos, preços, limites e mudanças de produto. Não baseie a operação em
tabelas antigas de preços ou limites.

### 4.4 Qualidade e risco de restrição

A Meta pode limitar ou remover o acesso quando há violação das
políticas. Denúncias e bloqueios de destinatários, baixa qualidade,
mensagens inesperadas, automação não autorizada e tentativas de
contornar limites são fatores de risco.

Boas práticas: - Enviar somente comunicações esperadas e autorizadas. -
Identificar claramente a empresa. - Ser relevante e específico. -
Respeitar frequência informada e preferência do destinatário. - Honrar
imediatamente "pare", "sair", "não tenho interesse" e pedidos
equivalentes. - Não insistir depois de uma recusa. - Não comprar listas
de telefones. - Não reutilizar autorização de uma empresa para outra. -
Não alternar chips ou contas para contornar restrições. - Monitorar
qualidade, bloqueios, denúncias, erros e descadastros. - Suspender
campanhas quando houver sinal de deterioração.

## 5. Aquecimento de chip: o que é mito e o que é prática responsável

Na internet, "aquecer chip" costuma significar usar um número novo
gradualmente antes de aumentar o volume de mensagens. Há vendedores de
ferramentas que recomendam trocar mensagens entre números, simular
conversas ou aumentar disparos em etapas.

**Não existe uma receita oficial da Meta que garanta que um chip ficará
imune a bloqueios após X dias ou X mensagens.** Não há fundamento para
prometer que "aquecer" um número transforma disparos não solicitados em
mensagens permitidas.

Não recomendamos: - Simular conversas ou engajamento artificial. -
Enviar mensagens aleatórias entre chips para criar histórico. - Fazer
rotação de números para escapar de limites. - Variar texto apenas para
disfarçar mensagens repetitivas. - Automatizar WhatsApp Web por
extensões ou scripts não autorizados. - Usar proxies, emuladores ou
técnicas de camuflagem para esconder automação. - Aumentar volume com
base em um cronograma de "desbloqueio".

**O que fazer ao iniciar um número empresarial legitimamente:** 1.
Registrar e configurar o número de forma regular. 2. Completar o perfil
com nome, descrição e dados verdadeiros. 3. Ativar autenticação em duas
etapas e proteger credenciais. 4. Configurar corretamente a conta
empresarial e os ativos da Meta. 5. Usar a solução oficial adequada ao
porte da operação. 6. Começar atendendo pessoas que solicitaram contato.
7. Testar fluxos, modelos e webhooks com números de teste e
destinatários autorizados. 8. Acompanhar qualidade e feedback. 9.
Corrigir a causa de reclamações em vez de trocar de número. 10.
Solicitar revisão pelos canais oficiais se houver bloqueio indevido.

O objetivo não é "ensinar a Meta a pensar que é uma pessoa". É operar de
modo transparente e autorizado, com automações permitidas e supervisão.

## 6. LGPD e prospecção no Brasil

A LGPD (Lei nº 13.709/2018) protege dados pessoais de pessoas naturais.
O fato de uma informação estar publicamente acessível não elimina
automaticamente a aplicação da lei nem autoriza qualquer uso comercial.

### 6.1 Pessoa jurídica x pessoa natural

-   Nome, CNPJ e dados estritamente empresariais de uma sociedade podem
    não ser dados pessoais por si só.
-   Nome de empresário individual, telefone pessoal, e-mail nominal e
    informações que identifiquem uma pessoa natural podem ser dados
    pessoais.
-   Um telefone publicado em uma página empresarial pode ser de uma
    pessoa identificável; avalie o contexto e a finalidade.

### 6.2 Bases legais

A LGPD prevê diferentes bases legais, incluindo consentimento, execução
de contrato e legítimo interesse, entre outras. O legítimo interesse não
é uma autorização genérica para marketing em massa.

Quando considerado, exige análise concreta de: - Finalidade legítima e
específica. - Necessidade e minimização dos dados. - Compatibilidade com
as expectativas razoáveis da pessoa. - Balanceamento entre interesse
comercial e direitos do titular. - Transparência e salvaguardas. -
Possibilidade de oposição e atendimento aos direitos do titular.

A base legal aplicável deve ser avaliada por operação e contexto. A
política da plataforma também continua valendo: uma base legal da LGPD
não substitui o opt-in exigido pelo WhatsApp.

### 6.3 Governança mínima

Mantenha: - Registro da fonte de cada dado. - Data de coleta e
atualização. - Finalidade da coleta. - Base legal avaliada. - Prazo de
retenção. - Controle de acesso. - Registro de autorização para WhatsApp,
quando exigida. - Lista de supressão para não contatar novamente quem
recusou. - Processo para acesso, correção, oposição e eliminação quando
aplicável. - Contratos e instruções para operadores e fornecedores.

Não colete dados sensíveis, informações privadas ou dados sem relação
com a finalidade. Evite enriquecer leads com informações pessoais
desnecessárias.

Fontes: - Lei nº 13.709/2018 (LGPD):
https://www.planalto.gov.br/ccivil_03/\_ato2015-2018/2018/lei/l13709compilado.htm -
Guia da ANPD sobre legítimo interesse:
https://www.gov.br/anpd/pt-br/centrais-de-conteudo/materiais-educativos-e-publicacoes/guia_orientativo_hipoteses_legais_tratamento_de_dados_pessoais_legitimo_interesse

## 7. Estratégia de prospecção multicanal

Uma operação sustentável não precisa começar pelo WhatsApp. O WhatsApp
pode ser o canal de conversa e conversão depois que o contato foi
autorizado.

### Etapa A --- Definir ICP e território

Exemplo: - Serviço: gestão de redes sociais e tráfego pago. - Segmento:
clínicas, academias, restaurantes ou prestadores locais. - Região: um
município, bairros ou raio comercial. - Porte: micro e pequenas
empresas. - Sinais observáveis: site desatualizado, ausência de página
de serviços, redes sem publicação recente, falta de chamada para ação ou
formulário com falhas.

Evite transformar sinais superficiais em afirmações sobre faturamento ou
dificuldades internas.

### Etapa B --- Encontrar empresas em fontes permitidas

Use sites oficiais, diretórios licenciados, bases públicas com termos
adequados, associações comerciais, eventos e indicações. Para cada
fonte, documente o que pode ser consultado, copiado, guardado e
reutilizado.

### Etapa C --- Validar e qualificar

A IA deve: - Confirmar que o site pertence à empresa. - Verificar
segmento e área atendida. - Registrar a URL e a data da verificação. -
Identificar o canal de contato empresarial publicado. - Resumir uma
oportunidade verificável. - Marcar campos incertos como "não
confirmado". - Eliminar duplicatas.

### Etapa D --- Primeiro contato no canal apropriado

O primeiro contato deve respeitar as regras do canal escolhido. Use
formulários empresariais, e-mail comercial, telefone institucional ou
networking quando adequados. Evite listas compradas e mensagens
invasivas. Se a empresa não responder, não transforme isso em
autorização para perseguir o contato em todos os canais.

### Etapa E --- Converter para WhatsApp

Quando a pessoa aceitar continuar pelo WhatsApp, envie o link ou
solicite que ela inicie a conversa. Registre a autorização com contexto
e finalidade. Depois, o CRM pode iniciar o atendimento automatizado
permitido.

### Etapa F --- Atendimento assistido por IA

O agente pode: - Entender a necessidade. - Fazer perguntas de
qualificação. - Explicar serviços com base em informações aprovadas. -
Agendar uma reunião. - Encaminhar dúvidas complexas para uma pessoa. -
Registrar objeções e próximos passos.

A IA deve se identificar como assistente automatizado quando isso for
relevante para a transparência da interação; não deve fingir ser uma
pessoa específica.

## 8. Mensagens e exemplos de abordagem

Os exemplos abaixo são modelos para canais em que o contato inicial seja
permitido. Não são autorização para disparar mensagens frias pelo
WhatsApp.

### 8.1 Primeiro contato por e-mail ou formulário empresarial

**Assunto:** Uma ideia para fortalecer a presença digital da \[Empresa\]

Olá, equipe da \[Empresa\]. Tudo bem?

Meu nome é \[Nome\] e trabalho com \[serviço\]. Encontrei o site/perfil
institucional de vocês enquanto pesquisava empresas de \[segmento\] em
\[região\].

Observei \[ponto específico e verificável\]. Tenho uma ideia de como
isso poderia ser trabalhado para melhorar \[objetivo plausível, sem
prometer resultado\].

Faz sentido eu enviar um diagnóstico breve ou conversar com a pessoa
responsável pelo marketing?

Se não for do interesse de vocês, é só me avisar e não volto a entrar em
contato.

Atenciosamente,\
\[Nome\] --- \[Empresa\] --- \[canal de contato\]

### 8.2 Convite para continuar no WhatsApp

Se for conveniente, podemos continuar pelo WhatsApp. Você pode iniciar a
conversa por este link: \[link oficial wa.me com o número empresarial\].
Assim, você escolhe se quer seguir por esse canal.

### 8.3 Primeira mensagem após autorização

Olá, \[Nome\]! Aqui é \[Nome/assistente da Empresa\]. Você autorizou
nosso contato pelo WhatsApp para conversar sobre \[finalidade\].
Conforme combinamos, posso te fazer duas perguntas rápidas para entender
o cenário da \[Empresa\]?

Se não quiser mais receber mensagens, basta responder **SAIR**.

### 8.4 Follow-up respeitoso

Olá, \[Nome\]. Passando uma única vez para saber se conseguiu avaliar
minha mensagem sobre \[assunto\]. Se não for prioridade agora, sem
problema --- posso encerrar o contato por aqui.

## 9. CRM: estrutura de dados sugerida

Campos recomendados:

  Campo                   Descrição
  ----------------------- --------------------------------------------------
  lead_id                 Identificador interno
  company_name            Nome da empresa
  segment                 Segmento
  city / region           Região comercial
  website                 Site oficial
  source                  Fonte de descoberta
  source_url              URL de origem
  checked_at              Data da verificação
  business_contact        Canal empresarial publicado
  contact_type            E-mail, formulário, telefone institucional etc.
  evidence                Evidência pública observada
  fit_score               Pontuação de aderência
  priority                Alta, média ou baixa
  first_contact_channel   Canal usado no primeiro contato
  contact_status          Não contatado, abordado, respondeu, recusou etc.
  whatsapp_opt_in         Sim/não
  opt_in_timestamp        Data e hora da autorização
  opt_in_source           Como e onde autorizou
  opt_in_scope            Categorias de mensagem autorizadas
  opt_out                 Sim/não
  next_action             Próxima atividade
  owner                   Responsável comercial
  notes                   Notas necessárias e proporcionais

**Regra crítica:** não habilite envio de WhatsApp se `whatsapp_opt_in`
não estiver confirmado e documentado. A lista de supressão deve
prevalecer sobre qualquer campanha ou importação.

## 10. Fluxo técnico recomendado

``` text
Entrada: segmento + região + ICP
             |
             v
     Planejador de pesquisa
             |
             v
  Fontes autorizadas / APIs licenciadas
             |
             v
    Validação e deduplicação
             |
             v
      Qualificação por IA
             |
             v
      Revisão humana por amostra
             |
             v
       CRM / fila de leads
             |
             v
  Primeiro contato em canal permitido
             |
             v
       Interesse / resposta?
          /          \
        Não           Sim
        |              |
  Encerrar ou       Solicitar e
  suprimir          registrar opt-in
                       |
                       v
               WhatsApp oficial
                       |
                       v
              IA + atendimento humano
                       |
                       v
             Reunião / proposta / venda
```

### Componentes

-   **Orquestrador:** controla tarefas, filas, tentativas e aprovações.
-   **Agente de pesquisa:** encontra e resume empresas.
-   **Conectores de dados:** APIs e fontes licenciadas.
-   **Banco de dados:** PostgreSQL ou solução CRM.
-   **Camada de IA:** classificação, síntese e rascunhos.
-   **CRM:** histórico, tarefas e responsáveis.
-   **WhatsApp:** Cloud API ou provedor oficial.
-   **Webhooks:** respostas, status de mensagens e eventos.
-   **Painel:** produtividade, qualidade, conversão e descadastros.
-   **Auditoria:** logs, permissões, origem dos dados e aprovações.

## 11. Como atender muitos clientes por dia sem perder controle

Separe "leads pesquisados" de "pessoas contatadas" e de "contatos
autorizados no WhatsApp". São métricas diferentes.

Exemplo de metas operacionais iniciais, para ajustar após um piloto: -
Pesquisar e validar 50--100 empresas por dia, se a fonte e a equipe
comportarem esse volume. - Produzir resumos e pontuações para todos os
registros válidos. - Revisar manualmente os leads de maior prioridade. -
Fazer contatos iniciais apenas pelos canais permitidos e com frequência
razoável. - Converter interessados em conversas autorizadas no
WhatsApp. - Priorizar qualidade, resposta e reunião marcada, não o
número bruto de disparos.

Esses números são metas internas de produtividade, não limites oficiais
do Google, da Meta ou uma garantia de conformidade.

### Métricas que importam

-   Empresas encontradas.
-   Percentual de registros válidos.
-   Duplicidade.
-   Percentual com evidência verificável.
-   Respostas positivas e negativas.
-   Pedidos de não contato.
-   Autorizações válidas para WhatsApp.
-   Conversas iniciadas com autorização.
-   Reuniões marcadas.
-   Propostas enviadas.
-   Vendas e receita.
-   Reclamações, bloqueios e qualidade do canal.

## 12. Como operar para vários clientes (agência ou consultoria)

Se a operação prospecta em nome de diferentes empresas, cada cliente
deve ter: - Identidade comercial própria e transparente. - Conta e
número sob controle apropriado. - Política de privacidade e
responsabilidades definidas. - Base de contatos separada por
finalidade. - Registro de origem e autorização. - Templates aprovados
para o negócio correto. - Gestão de permissões por usuário. - Processo
de descadastro e supressão. - Contrato definindo controlador, operador e
responsabilidades, conforme o caso.

Não misture listas de clientes e não use a autorização dada a uma
empresa para promover outra. Não compartilhe credenciais ou tokens entre
agentes sem controles.

## 13. Como escolher um fornecedor ou ferramenta de WhatsApp

Antes de contratar uma plataforma, confirme:

1.  É solução oficial ou parceiro/provedor reconhecido pela Meta?
2.  Usa Cloud API ou outra integração oficialmente suportada?
3.  Permite importar e registrar prova de opt-in?
4.  Tem gestão de templates e categorias?
5.  Tem webhook e histórico de eventos?
6.  Tem controle de descadastro e lista de supressão?
7.  Tem permissões por usuário e trilha de auditoria?
8.  Informa custos por mensagem/categoria e taxas próprias?
9.  Explica retenção, segurança, exportação e exclusão de dados?
10. Não promete "disparo ilimitado", "anti-ban", "chip blindado" ou
    técnicas para burlar a Meta?

Promessas de imunidade a bloqueio são um sinal de alerta.

## 14. Plano de implantação em 30 dias

### Semana 1 --- Estratégia e conformidade

-   Definir um único segmento e região-piloto.
-   Descrever ICP e serviço.
-   Mapear fontes e termos de uso.
-   Definir campos mínimos de CRM.
-   Documentar base legal, finalidade, retenção e processo de oposição.
-   Definir como será obtido o opt-in para WhatsApp.

### Semana 2 --- Pesquisa e CRM

-   Criar banco de dados e painel.
-   Construir agente de pesquisa.
-   Integrar uma fonte permitida.
-   Implementar deduplicação e validação.
-   Gerar resumos e pontuações.
-   Testar com uma amostra pequena e revisar erros.

### Semana 3 --- Canais e atendimento

-   Configurar o canal inicial apropriado.
-   Configurar WhatsApp Business Platform, se aplicável.
-   Preparar templates e fluxo de opt-in.
-   Integrar webhooks e CRM.
-   Implementar descadastro e lista de supressão.
-   Testar com contatos internos e pessoas que autorizaram.

### Semana 4 --- Piloto e otimização

-   Rodar um piloto limitado.
-   Revisar qualidade de dados e mensagens.
-   Medir respostas, autorizações, reuniões e reclamações.
-   Corrigir fontes ou mensagens com baixa qualidade.
-   Aumentar gradualmente a capacidade de pesquisa e revisão.
-   Só escalar o canal de mensagens se a qualidade e as autorizações
    sustentarem a operação.

## 15. Prompt mestre para o agente de prospecção

Use este prompt como instrução inicial do agente. Ajuste os campos entre
colchetes.

> Você é um agente de pesquisa e qualificação comercial B2B. Sua função
> é encontrar empresas que correspondam ao perfil de cliente ideal
> informado, usando exclusivamente fontes cujo acesso, coleta e
> reutilização sejam permitidos.
>
> **Parâmetros:** serviço oferecido: \[SERVIÇO\]; segmento:
> \[SEGMENTO\]; região: \[REGIÃO\]; critérios de aderência:
> \[CRITÉRIOS\]; fontes autorizadas: \[FONTES\].
>
> Para cada empresa, confirme o nome, site oficial, segmento, região,
> fonte e data da verificação. Registre apenas canais empresariais
> publicados para contato e apenas os dados necessários à finalidade.
> Não tente descobrir telefone pessoal, dados privados ou informações
> sensíveis.
>
> Identifique oportunidades comerciais com base em evidências
> observáveis. Separe fatos de hipóteses e inclua a URL que sustenta
> cada observação. Não invente problemas, resultados, números ou
> informações.
>
> Atribua uma pontuação de 0 a 100 usando os critérios definidos. Remova
> duplicatas e marque dados incertos. Entregue os resultados em formato
> estruturado para o CRM.
>
> **Regras obrigatórias:** não raspe Google Maps nem extraia conteúdo de
> fontes contra seus termos; não contorne login, CAPTCHA, limites ou
> controles técnicos; não compre listas; não envie mensagens; não acesse
> WhatsApp Web para automação; não tente aquecer chips, simular
> engajamento ou esconder automação.
>
> Para cada lead, gere um resumo de pesquisa e um rascunho de abordagem
> para revisão humana no canal apropriado. WhatsApp só pode ser acionado
> quando houver autorização válida, documentada e compatível com a
> finalidade, por meio da integração oficial aprovada. Respeite
> imediatamente pedidos de não contato.
>
> Se uma fonte não permitir coleta ou armazenamento, não copie seus
> dados para o CRM. Informe a limitação e sugira uma fonte alternativa
> autorizada.

## 16. Lista de verificação antes de colocar em produção

-   [ ] O ICP está definido?
-   [ ] Cada fonte foi verificada quanto a termos e licença?
-   [ ] A coleta respeita limites técnicos e contratuais?
-   [ ] Os dados são mínimos e necessários?
-   [ ] A origem e a data de cada registro estão salvas?
-   [ ] A base legal e a finalidade foram documentadas?
-   [ ] Existe processo para direitos dos titulares?
-   [ ] O WhatsApp só recebe contatos com opt-in comprovado?
-   [ ] O sistema impede envio para quem pediu descadastro?
-   [ ] Há revisão humana e logs de ações?
-   [ ] Os tokens e credenciais estão protegidos?
-   [ ] Há monitoramento de qualidade, reclamações e erros?
-   [ ] Existe procedimento de pausa e resposta a incidentes?

## 17. Fontes oficiais e leituras essenciais

### Meta / WhatsApp

-   WhatsApp Business Messaging Policy:
    https://whatsappbusiness.com/policy/
-   WhatsApp Business Platform --- documentação para desenvolvedores:
    https://developers.facebook.com/documentation/business-messaging/whatsapp/overview/
-   Curso de conformidade WhatsApp Business:
    https://business.facebook.com/business/learn/lessons/whatsapp-business-policy-compliance
-   Políticas de Marketing Messages:
    https://developers.facebook.com/docs/messenger-platform/marketing-messages/

### Google

-   Places API --- visão geral:
    https://developers.google.com/maps/documentation/places/web-service/overview/
-   Places API --- políticas:
    https://developers.google.com/maps/documentation/places/web-service/policies?hl=pt-BR
-   FAQ Google Maps Platform: https://developers.google.com/maps/faq
-   Termos Google Maps Platform:
    https://cloud.google.com/maps-platform/terms

### Brasil / proteção de dados

-   LGPD --- Lei nº 13.709/2018:
    https://www.planalto.gov.br/ccivil_03/\_ato2015-2018/2018/lei/l13709compilado.htm
-   ANPD --- Guia de legítimo interesse:
    https://www.gov.br/anpd/pt-br/centrais-de-conteudo/materiais-educativos-e-publicacoes/guia_orientativo_hipoteses_legais_tratamento_de_dados_pessoais_legitimo_interesse

### IA e agentes

-   OpenAI Codex: https://developers.openai.com/learn/codex
-   OpenAI Agents API:
    https://developers.openai.com/api/docs/guides/agents-api/overview
-   Claude Browser use:
    https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool
-   Claude Computer Use:
    https://support.claude.com/en/articles/14128542-let-claude-use-your-computer-in-cowork

------------------------------------------------------------------------

## Conclusão

A melhor arquitetura não é um robô que pega milhares de números e
dispara mensagens. É um sistema de inteligência comercial que pesquisa
empresas em fontes permitidas, encontra oportunidades reais, prioriza os
melhores leads, prepara abordagens personalizadas, registra cada etapa e
leva os interessados para um atendimento oficial no WhatsApp.

Isso permite aumentar a produtividade sem depender de camuflagem, chips
descartáveis, automação clandestina ou promessas de "anti-ban". O
crescimento deve vir da qualidade da pesquisa, da relevância da oferta,
da autorização do contato e de um processo comercial bem medido.

**Nota:** este material é uma orientação técnica e operacional, não um
parecer jurídico. Políticas, preços, limites e recursos das plataformas
podem mudar; confirme a documentação oficial antes de implementar e
escalar. Para uma operação comercial recorrente, obtenha revisão
jurídica e de privacidade adequada ao caso concreto.
