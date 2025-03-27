
![Untitled-Photoroom](https://github.com/user-attachments/assets/3fd07fea-838e-4029-b0f5-39ebe1cc88f3)

[1.O que é o Cordes?](#o-que-é-o-Cordes)

[2. Funcionalidades](#Funcionalidades)

[3. Como se cadastrar no sistema do Cordes?](#como-se-cadastrar-no-sistema-do-Cordes)

[4. Sistema de vendas do Cordes](#sistema-de-vendas-do-Cordes)

[5. Sistema de suporte do Cordes](#sistema-de-suporte-do-Cordes)

[6. Avaliação do Software](#avaliação-do-software)

[7. Faturamento](#faturamento)

[8. Cancelamento de licença](#cancelamento-de-licença)

# O que é o Cordes?

O Cordes é um software que busca oferecer uma plataforma para que pequenos negócios, principalmente comércios, transformem seu negócio digitalmente, fornecendo funcionalidades que abrangem desde a gestão de clientes, até visualizações de dados

Curiosidade: O nome Cordes é inspirado na antiga cidade francesa Cordes-sur-ciel, historicamente reconhecida por inovações na prática do comércio.

# Paradigma de funcionamento

Dados devem ser armazenados localmente, funcionalidades devem rodar localmente, contato mínimo com servidores externos.

# Funcionalidades

## 1. Armazenamento em nuvem

- Sistema de armazenamento de dados que permita que o cliente guarde seus dados em nuvem.  

## 2. Gerenciamento de clientes

- Utiliza o sistema de armazenamento em nuvem para armazenar dados de clientes (ex: informações de contato, histórico de compras, preferências, etc.).  

## 3. Gerenciamento de inventário

- Utiliza o sistema de armazenamento em nuvem para armazenar informações de inventário (quantidades e entradas/saídas).  

## 4. Gerenciamento de Vendas

- Utiliza o sistema de armazenamento em nuvem para armazenar informações das vendas realizadas.  

## 5. Sistema de análises (analytics)

- **Visualização de dados:** módulo do programa dedicado para que o usuário possa gerar visualizações (gráficos/dashboards) a partir dos dados na base de dados local.

# Como se cadastrar no sistema do Cordes

O primeiro passo para adquirir o Cordes é criar uma conta no sistema da Cordes. Basta o cliente acessar a página inicial do site da Cordes e clicar no botão "Criar Conta". Será solicitado ao cliente seu email e a criação de uma senha. Após a entrada dessas informações por parte do cliente, o sistema irá avaliá-las e, caso as informações sejam válidas, enviará um email de confirmação ao cliente. Após a confirmação no email pelo cliente, sua conta estará registrada no sistema. Caso as informações fornecidas pelo cliente não sejam válidas, o sistema irá solicitá-las novamente.

O diagrama abaixo representa o processo:
![Cadastro_Diagrama](https://github.com/user-attachments/assets/edacbd82-8884-4583-91bb-6c20f1aec2d5)

# Sistema de vendas do Cordes

Para realizar a aquisição da licença do web app, basta o cliente entrar com as informações de pagamento e, caso essas sejam válidas, ocorrerá a disponibilização da licença e o usuário estará livre para começar a utilizar o web app.
Caso as informações de pagamento fornecidas pelo cliente não sejam válidas, elas serão pedidas novamente.

O diagrama abaixo representa todos os processos:
![Vendas_Diagrama](https://github.com/user-attachments/assets/b4006ea8-ebcd-414a-82a5-b0aada7abca4)

# Sistema de suporte do Cordes

Caso o cliente encontre qualquer problema durante o uso do software ou deseje solucionar qualquer dúvida, a equipe da Cordes estará disponível para contato a partir do site oficial da Cordes. Após solicitar o suporte, o cliente preencherá um formulário indicando qual o seu problema ou dúvida e de que tipo de ajuda precisa. A equipe da Cordes irá avaliar o formulário e entrar em contato com o cliente para a resolução do problema, contato que será mantido até que o cliente dê seu problema como resolvido. Após o encerramento do serviço de suporte, será enviado ao cliente um email com outro formulário para a avaliação do serviço de suporte.

O diagrama abaixo representa o processo:
![Suporte_Diagrama](https://github.com/user-attachments/assets/3dec618e-626d-4210-aba0-4de94247c847)

# Avaliação do software

Após 30 dias de uso, o cliente receberá um email com um formulário solicitando uma avaliação do software, permitindo ao cliente fornecer feedback à equipe do Cordes sobre as funcionalidades do software e incluir comentários personalizados, possibilitando assim que o software seja melhorado a partir do feedback dos clientes. Todas as avaliações são publicadas no site oficial da Cordes em uma área específica desinada às avaliações de usuários.

O diagrama abaixo representa o processo:
![Avaliação_Diagrama](https://github.com/user-attachments/assets/bab49f88-1405-478b-890e-4ea6810b88c2)

# Faturamento

O Cordes tem seu faturamento inteiro baseado na venda das licenças e do serviço de implementação. Após o cliente realizar a compra de sua licença, o pagamento é processado pelo sistema, e, caso seja aprovado, o valor é somado no faturamento.

O diagrama abaixo representa o processo:
![Faturamento_Diagrama](https://github.com/user-attachments/assets/0e7e7c45-1e39-44a2-a677-b3a3b53f24b7)

# Cancelamento de licença

Para o cliente cancelar a licença no Cordes, basta solicitar o cancelamento por meio do site oficial, estando logado em sua conta. O sistema irá validar se a conta em questão possui licença. Caso seja validado, será enviado um email de confirmação para o cliente, perguntando se deseja realmente cancelar sua licença, e, em caso de confirmação, a licença será imediatamente cancelada.

O diagrama abaixo representa o processo:
![Cancelamento_Diagrama](https://github.com/user-attachments/assets/ac68d02e-b6b0-4911-ace1-e0bd4ddbc90f)

# Parte 2

# Modelo de processo de software

Foi escolhido o Kanban devido à sinergia com o framework escolhido (Next) por conta da modularidade das funcionalidades, maior simplicidade em relação aos outros modelos de processo e ajuda equipes a trabalhar em ritmo sustentável, além de possibilitar entregar valor com alta frequência, fomentando uma cultura de melhorias contínuas.

# Stakeholders

Do lado do cliente:

-Donos de comércios: São os clientes de fato do Cordes, os compradores dos
serviços/licenças.

-Funcionários dos comércios: Serão os operadores do software, que vão interagir com o
serviço no dia a dia (ex: operadores de caixa, gerentes, vendedores).

-Clientes dos comércios: Serão ultimamente beneficiados pelo Cordes, uma vez que a
mudanca nas operações do comércio podem melhorar tanto os preços como a qualidade do
serviço.

-Analistas de dados: Utilizarão os dados coletados para obter insights para os comércios

Do lado do Cordes:

-Equipe de Implementação Suporte e Desenvolvimento: Responsáveis pela melhoria
contínua do produto, além de realizar as entregas do serviço de implementação e solucionar os
casos de suporte.

-Equipe de Vendas e Marketing: Responsáveis por identificar novas opotunidades,
apresentar o software para os possíveis novos clientes, além de coletar e analisar o feedback.

# Coleta de requisitos

Como técnica para coleta de requisitos, elegemos a prototipagem e o brainstorming. Como a performance do Cordes depende diretamente da experiência do usuário, da praticidade que o usuário terá para operá-lo e da efetividade de seus processos, decidimos que a criação de um protótipo para receber feedback dos usuários e moldar a plataforma com base no mesmo seria o ideal. Paralelamente, o brainstorming nos permite explorar diversas ideias para a melhora dos processos do Cordes, assim como a criação de novas funcionalidades.

# Requisitos Funcionais

>Sistema - Site do Cordes e lado administrativo

>Web app - O "programa" Cordes em si, com as funcionalidades voltadas a digitalização do comércio e gerenciamento de dados

1. O sistema deve permitir ao usuário cadastrar-se com login e senha e subsequentemente logar em sua conta cadastrada.

2. O sistema deve permitir que o usuário realize a aquisição da licença do software aceitando diversas formas de pagamento

3. O sistema deve permitir que o usuário realize o cancelamento  da licença do software a qualquer momento.

4. O sistema deve permitir que o usuário realize a avaliação do software a partir de 30 dias após a aquisição da licença.

5. O sistema deve enviar invoices ao usuário sempre que for realizada uma cobrança.

6. O web app deve permitir que o usuário entre com os dados e informações que deseja armazenar em nuvem.

7. O web app deve permitir que o usuário realize o gerenciamento (CRUD) das informações e dados que possui armazenados na nuvem.

      7.1. Inventário: O usuário deve poder registrar produtos, pesquisar por produtos adicionados, editar produtos adicionados e deletar produtos adicionados.

      7.2. Vendas: O usuário deve poder registrar uma nova venda, editar uma venda já adicionada, remover uma venda já adicionada, ver a renda total de suas vendas e ver detalhes de cada venda.

      7.3. Clientes: O usuário deve poder registrar novos clientes, editar um cliente já adicionado e remover um cliente já adicionado.

      7.4. Relatórios: O usuário deve poder ver relatórios de cada uma das funcionalidades anteriores (vendas, inventário e clientes), selecionar o período em que deseja ver essas informações (ex: último mês), poder classificar os resultados por categorias de produto, visualizar gráficos representando os dados anteriores. No caso de vendas, o usuário poderá visualizar gráficos comparando vendas por período com o total de vendas e vendas por categoria. No caso de inventário, o usuário poderá visualizar gráficos comparando o estoque por categoria com a quantidade em estoque e produtos com baixo estoque comparado com a quantidade de unidades restantes. No caso de clientes, o usuário poderá visualizar gráficos comparando clientes por volume de compras com o total de compras e o número de novos clientes por período comparado com o número total de novos clientes.

8. O web app deve permitir que o usuário gere visualizações (gráficos ou dashboards) a partir dos dados armazenados.

9. O web app deve permitir que o usuário realize pesquisas nos registros armazenados, facilitando a identificação específica de vendas, produtos e clientes.

10. O sistema deve permitir que o usuário exporte relatórios com gráficos de vendas, clientes ou inventário para documentos formato pdf ou excel.

11. O sistema deve a cada 30 dias realizar a cobrança da renovação da licença do usuário.

# Requisitos Não Funcionais

>Sistema - Site do Cordes e lado administrativo

>Web app - O "programa" Cordes em si, com as funcionalidades voltadas a digitalização do comércio e gerenciamento de dados

1. As interfaces tanto do site quanto do web app do Cordes devem ser intuitivas para facilitar o uso por parte do usuário, incluindo menus de navegação concisos, fontes facilmente legíveis, botões claramente visíveis e funcionais, para que o usuário possa encontrar o que deseja com o mínimo de cliques.

2. As interfaces do site deverão ser responsivas, se adaptando a diferentes tipos de dispositivos (computadores, celulares, tablets, etc...)

3. Todas as informações fornecidas pelo usuário (tanto para o sistema quanto armazenadas em nuvem no software) serão protegidas com criptografia de ponta a ponta.

4. Tanto o site, quanto o web app em si serão desenvolvidos utilizando o seguinte stack: Next.JS (typescript), Tailwind CSS, Shadcn, Vercel, Supabase.

5. O web app e o acesso aos dados em nuvem devem estar disponíveis 99.9% (0.01% para
manutenção e tratamento de erros) do tempo.

6. A arquitetura do projeto deve estar preparada para um aumento no volume de operações sem comprometer a performance.

7. O projeto deve utilizar padrões de documentação e código para permitir manutenções e
atualizações mais fáceis e estáveis.

8. O app deve ser facilmente implantado em difrerentes ambientes de infraestrutura, além de poder ser operado independentemente da plataforma (Windows, Linux, MacOS etc.).

# Regras de Negócio:

1. O usuário só deve conseguir completar o cadastro se tiver fornecido um endereço de email válido.

2. O usuário só deve conseguir completar a aquisição da licença se tiver entrado com informações de pagamento válidas

3. O usuário só deve conseguir realizar o cancelamento da licença caso possua uma licença ativa.

4. O usuário só deve conseguir realizar a avaliação do software a partir de 30 dias da aquisição de sua licença.

5. O usuário só deve conseguir realizar o gerenciamento das informações se possuir dados armazenados na nuvem.

6. O sistema só deve realizar a cobrança da renovação da licença do usuário após 30 dias

# Protótipo das Interfaces

# Histórias de Usuário

## História 01

Como cliente, quero poder me cadastrar a partir de um login e senha e subsequentemente poder logar na minha conta cadastrada

Critérios de aceite:
- Cliente deve ter entrado com um email válido
- Cliente deve ter preenchido todos os campos requisitados pelo site
- Cliente deve ter preenchido as informações corretas para logar

Cenário: Cadastrar uma conta e logar na mesma

Dado que o usuário tenha entrado com um email válido

E tenha preenchido todos os campos requisitados pelo site

Quando clicar na opção "cadastrar"

Então sua conta terá sido cadastrada no sistema

E poderá ser acessada entrando nos campos de login com as mesmas informações utilizadas para cadastro

## História 02

Como cliente, quero poder realizar a aquisição da licença a partir de uma forma de pagamento para poder utilizar o web app

Critérios de aceite:
- Cliente deve estar logado
- Forma de pagamento deve ser válida
- Dados de pagamentos devem ser válidos
- Sistema deve enviar invoice ao cliente após a compra ser realizada com sucesso

Cenário: Comprar a licença

Dado que o usuário esteja logado

Quando clicar na opção "Comprar"

E entrar com sua forma de pagamento e dados de pagamento

E o sistema validar essas informações

Então o cliente deve receber a licença do web app e um invoice de pagamento

## História 03 

Como usuário, quero poder cancelar minha licença do web app a qualquer momento

Critérios de avaliação
- Usuário deve estar logado
- Usuário deve possuir uma licença válida do web app

Cenário: Cancelamento de licença

Dado que o usuário possua uma licença válida do web app

Quando ele solicitar o cancelamento no site

E confirmar o email enviado pelo sistema

Então a licença deve ser cancelada

## História 04

Como usuário, quero poder realizar a avaliação do software assim que possível para que minha avaliação fique visível no sistema

Critérios de avaliação:
- Usuário deve possuir uma licença válida por pelo menos 30 dias

Cenário: Avaliação do software

Dado que o usuário possua uma licença válida do softwre por pelo menos 30 dias

E receber o email com o formulário solicitando a avaliação

Quando enviar o formulário preenchido com sua avaliação

Então a avaliação deve ser publicada automaticamente no site do Cordes

## História 05

Como usuário, quero receber invoices da empresa sempre que for realizada uma cobrança

Critérios de avaliação:
- Usuário deve ser cliente da empresa
- Pagamento deverá ser validado

Cenário: Envio de invoices

Dado que o usuário seja cliente da empresa

Quando for realizada uma cobrança

E essa cobrança for validada

Então o usuário deve receber um invoice com as informações da cobrança

## História 06

Como usuário, quero poder armazenar os dados que possuo no sistema de nuvem do Cordes

Critérios de avaliação:
- Usuário deve estar logado
- Usuário deve possuir uma licença válida do web app

Cenário: Armazenamento de informações

Dado que o usuário esteja logado

E possua uma licença válida do web app

Quando entrar com as informações que deseja armazenar em nuvem

Então essas informações devem ser salvas no sistema de nuvem do Cordes e estarem disponíveis para uso por parte do usuário

## História 07

Como usuário, quero poder realizar o gerenciamento (CRUD) das informações e dados que possuo armazenados na nuvem.

Critérios de avaliação:
- Usuário deve estar logado
- Usuário deve possuir uma licença válida do web app
- Usuário deve possuir dados armazenados na nuvem

Cenário: Gerenciamento das informações

Dado que o usuário esteja logado,

Possua uma licença válida do web app

E possua dados armazenados na nuvem

Quando acessar as opções de gerenciamento de informações

Então deve ser possível utilizar de todas as opções de gerenciamento que o Cordes dispõe

## História 08

Como usuário, quero poder realizar o gerenciamento das informações que possuo armazenadas em nuvem a partir das diversas funcionalidades disponibilizadas pelo web app

Critérios de aceite:
- Usuário deve estar logado
- Usuário deve possuir uma licença válida do web app
- Usuário deve possuir dados armazenadas na nuvem

Cenário: Gerenciamento de informações

Dado que o usuário esteja logado,

Possua uma licença válida do web app

E possua dados armazenados na nuvem

Quando clicar em alguma das funcionalidades disponibilizadas pelo web app

Então deve ser possível realizar o gerenciamento de suas informações a partir da tal funcionalidade

## História 09

Como usuário, quero poder gerar gráficos e dashboards a partir dos dados que possuo armazenados

Critérios de aceite:
- Usuário deve estar logado
- Usuário deve possuir uma licença válida do web app
- Usuário deve possuir dados armazenados na nuvem

Cenário: Gerar gráficos e dashboards a partir dos dados armazenados

Dado que o usuário esteja logado,

Possua uma licença válida do web app

E possua dados armazenados na nuvem

Quando clicar na opção "Relatórios"

Então deve ser possível visualizar gŕaficos gerados a partir das informações armazenadas

## História 10

Como usuário, quero poder realizar pesquisas nos registros dos dados armazenados na nuvem

Critérios de aceite:
- Usuário deve estar logado
- Usuário deve possuir uma licença válida do web app
- Usuário deve possuir dados armazenados na nuvem

Cenário: Realizar pesquisas nos registros dos dados armazenados

Dado que o usuário esteja logado,

Possua uma licença válida do web app

E possua dados armazenados na nuvem

Quando ele clicar na opção de "pesquisa"

Então deverá poder pesquisar por dados específicos a partir das informações que possui armazenadas

## História 11

Como usuário quero poder exportar os relatórios com gráficos para documentos formato pdf ou excel.

Critérios de aceite:
- Usuário deve estar logado
- Usuário deve possuir uma licença válida do web app
- Usuário deve possuir dados armazenados na nuvem

Cenário: Exportar relatórios para documento formato pdf ou excel

Dado que o usuário esteja logado,

Possua uma licença válida do web app

E possua dados armazenados na nuvem

Quando clicar nas opções "pdf" ou "excel"

Então deverá ser gerado um arquivo no formato escolhido contendo os relatórios desejados

## História 12

Como cliente, recebo a cada 30 dias a cobrança da renovação da licença do web app

Critérios de avaliação:
- Cliente deve possuir uma licença válida do web app
- Cliente não deve ter solicitado o cancelamento de sua licença nos últimos 30 dias
- Informações de pagamento devem ser válidas

Dado que o usuário possua uma licença válida do webapp,

Não tenha solicitado o cancelamento da sua licença nos últimos 30 dias

E suas informações de pagamento sejam válidas

Quando chegar o trigésimo dia após a última renovação

Então a cobrança da renovação deve ser feita, o cliente informado e a licença renovada








