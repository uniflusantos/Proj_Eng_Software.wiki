
![Untitled-Photoroom](https://github.com/user-attachments/assets/3fd07fea-838e-4029-b0f5-39ebe1cc88f3)

# O que é o Cordes?

O Cordes é um software que busca oferecer uma plataforma para que pequenos comércios, transformem seu negócio digitalmente, fornecendo funcionalidades como um inventário digital, gestão de clientes, gestão financeira, e visualização de dados.

Curiosidade: O nome Cordes é inspirado na antiga comuna francesa Cordes-sur-ciel, um polo do comércio medieval. O sucesso comercial da comuna resultou de inovações estratégicas: a criação de um centro de produção medieval seguro e especializado e, posteriormente, a reinvenção do seu modelo operacional em torno do turismo cultural.

# Funcionalidades

## 1. Armazenamento em nuvem

- Sistema de armazenamento de dados que permita que o cliente guarde seus dados em nuvem.  

## 2. Gerenciamento de clientes

- Utiliza o sistema de armazenamento em nuvem para armazenar informações dos clientes.  

## 3. Gerenciamento de inventário

- Utiliza o sistema de armazenamento em nuvem para armazenar informações de inventário.  

## 4. Gerenciamento de Vendas

- Utiliza o sistema de armazenamento em nuvem para armazenar informações das vendas realizadas.  

## 5. Relatórios

- O web app oferece a funcionalidade gerar visualizações (gráficos/dashboards) a partir dos dados.

# Como se cadastrar

O primeiro passo para adquirir o Cordes é criar uma conta no sistema da Cordes. Basta o cliente acessar a página inicial do site da Cordes e clicar no botão "Cadastro". Será solicitado ao cliente seu nome, email e a criação de uma senha. Após a entrada dessas informações por parte do cliente, o sistema realiza uma validação e, caso as informações sejam válidas, a conta será registrada no sistema. Se as informações fornecidas no cadastro não forem válidas, o sistema irá solicitar que o usuário insira os dados novamente.

![Cadastro_Diagrama](https://github.com/user-attachments/assets/e683bd84-aca8-41d2-b963-70c3f33116db)

# Sistema de vendas do Cordes

Para realizar a assinatura do web app, o usuário deve clicar em "Assinar agora", e preencher o formulário com as informações de pagamento, e caso essas sejam válidas, será realizada uma cobrança, e o usuário estará livre para começar a utilizar o web app. Se as informações de pagamento fornecidas pelo cliente não sejam válidas, o sistema irá solicitar que o usuário insira os dados novamente.

![Vendas_Diagrama](https://github.com/user-attachments/assets/b4006ea8-ebcd-414a-82a5-b0aada7abca4)

# Sistema de suporte do Cordes

Caso o cliente encontre qualquer problema durante o uso do software, ou deseje solucionar uma dúvida, o usuário deve clicar no botão "Suporte", e preencher o formulário de contato. Após o contato, equipe Cordes realiza uma avaliação do formulário e entra em contato com o cliente para a resolução do problema. O contato será mantido até que o problema/dúvida seja resolvido.

![Suporte_Diagrama](https://github.com/user-attachments/assets/f030326d-cad3-4295-9b6f-866dd7cdf014)

# Avaliação do software

O cliente pode a qualquer momento acessar a opção de "Feedback" disponível no site. Ao acessar, será encaminhado para um formulário feito no Google Forms, que pode ser preenchido com a avaliação que o cliente desejar. A avaliação é armazenada no sistema do Cordes e fica disponível na internet para outros usuários por meio do serviço "Google Avaliações".

![Avaliação_Diagrama](https://github.com/user-attachments/assets/034f1d8e-75aa-49ff-b382-9d308514f2e0)

# Faturamento

O Cordes tem seu faturamento inteiro baseado na assinatura das licenças. Após o cliente realizar a compra de sua licença, o pagamento é processado pelo sistema, e, caso seja aprovado, o valor é somado no faturamento.

![Faturamento_Diagrama](https://github.com/user-attachments/assets/0e7e7c45-1e39-44a2-a677-b3a3b53f24b7)

# Cancelamento de licença

Para realizar o cancelamento da assinatura, o cliente deve clicar em "Cancelamento" e preencher o formulário apresentado. O sistema irá validar se a conta em questão possui uma assinatura ativa, caso haja uma assinatura válida será enviado um email de confirmação para o endereço de email inserido no formulário. Em caso de confirmação, a licença será cancelada ao final do período atual de faturamento.

![image](https://github.com/user-attachments/assets/d2d38584-08d6-4335-b296-e38dec713574)

# Parte 2

# Modelo de processo de software

Foi escolhido o Kanban devido à sinergia com o framework escolhido (Next.js), por conta da modularidade das funcionalidades, maior simplicidade em relação aos outros modelos de processo e o fato de que o Kanban ajuda equipes a trabalharem em um ritmo sustentável, além de possibilitar entregar valor com alta frequência, fomentando uma cultura de melhorias contínuas.

# Stakeholders

-Donos de comércios: São os clientes de fato do Cordes, os compradores dos
serviços/licenças, e maiores beneficiados do serviço disponibilizado.

-Funcionários dos comércios: Serão os operadores do software, que vão interagir com o
serviço no dia a dia (ex: operadores de caixa, gerentes, vendedores).

-Clientes dos comércios: Serão indiretamente beneficiados pelo Cordes, uma vez que a
mudanca nas operações do comércio podem melhorar tanto os preços como a qualidade do
serviço.

# Coleta de requisitos

Como técnica para coleta de requisitos, elegemos a prototipagem e o brainstorming. O desenvolvimento para a web requer produtos que sejam entregues o mais rápido possível, e que estejam em constante atualização, e o uso da prototipagem facilita a entrega um produto de forma rápida, além de permitir moldar o produto de acordo com o feedback dos usuários conforme o uso do software. Além disso, o brainstorming nos permite não depender inteiramente do feedback dos usuários para implementar novas funcionalidades e melhorar o funcionamento geral do produto.

# Requisitos Funcionais

> **Obs:** "Sistema" refere-se às APIs e integrações (backend) do site, e "web app" refere-se ao front-end do app e suas funcionalidades.

1. O sistema deve permitir que o usuário cadastre-se com email e senha, e subsequentemente realize login em sua conta cadastrada.

2. O sistema deve permitir que o usuário realize a assinatura da licença, aceitando cartão de crédito como forma de pagamento.

3. O sistema deve permitir que o usuário realize o cancelamento  da licença do web app a qualquer momento.

4. O sistema deve permitir que o usuário realize a avaliação do web app.

5. O web app deve permitir que o usuário realize o gerenciamento (CRUD) das informações e dados que possui armazenados na nuvem.

      5.1. Inventário: O usuário deve poder registrar produtos, pesquisar por produtos adicionados, editar produtos adicionados e deletar produtos adicionados.

      5.2. Vendas: O usuário deve poder registrar uma nova venda, editar uma venda já adicionada, remover uma venda já adicionada, ver a renda total de suas vendas e ver detalhes de cada venda.

      5.3. Clientes: O usuário deve poder buscar por clientes, registrar novos clientes, editar um cliente já adicionado e remover um cliente já adicionado.

      5.4. Relatórios: O usuário deve poder ver relatórios de cada uma das funcionalidades anteriores (vendas, inventário e clientes), selecionar o período em que deseja ver essas informações,classificar os resultados por categorias de produto, e visualizar os seguintes gráficos representando esses dados: 
        - Relatório de vendas: Vendas por período (gráfico de linhas - no. de vendas x tempo) e Vendas por categoria (*pie chart* contendo a % de cada categoria de produtos em relação ao total de vendas). 
        - Relatório de inventário: Estoque por categoria (gráfico de colunas - qtd. de itens x categoria) e Produtos com baixo estoque (gráfico de barras - nome dos produtos x unidades restantes). 
        - Relatório de clientes: Clientes por volume de compras (gráfico de barras - nome dos clientes x total de compras em reais) e o número de novos clientes por período (gráfico de linhas - no. de clientes x tempo).

6. O sistema deve permitir que o usuário exporte os relatórios e análises para documentos formato pdf ou excel.

7. O sistema deve a cada 30 dias realizar a cobrança da renovação da licença do usuário e enviar um invoice ao cliente contendo as informações da cobrança.

# Requisitos Não Funcionais

> **Obs:** "Sistema" refere-se às APIs e integrações (backend) do site, e "web app" refere-se ao front-end do app e suas funcionalidades.

1. As interfaces devem ser intuitivas para facilitar o uso por parte do usuário, incluindo menus de navegação concisos, fontes facilmente legíveis, botões claramente visíveis e funcionais, para que o usuário possa encontrar o que deseja com o mínimo de cliques.

2. As interfaces do site deverão ser responsivas, se adaptando a diferentes tipos de dispositivos (computadores, celulares, tablets, etc...)

3. Tanto o site, quanto o web app em si serão desenvolvidos utilizando o seguinte stack: Next.JS (typescript), Tailwind CSS, Shadcn, Vercel, Supabase.

4. O web app e o acesso aos dados em nuvem devem estar disponíveis 99.9% (0.01% para manutenção e tratamento de erros) do tempo.

5. A arquitetura do projeto deve estar preparada para um aumento no volume de operações sem comprometer a performance.

6. O projeto deve utilizar padrões de documentação e de código para permitir manutenções e atualizações mais fáceis e estáveis.

7. O app deve ser facilmente executável em difrerentes ambientes de infraestrutura e ser operado independentemente da plataforma (Windows, Linux, MacOS, iPadOS, Android etc.).

8. Todas as informações fornecidas pelo usuário tanto para o sistema quanto para a nuvem de armazenamento do web app do Cordes serão protegidas com criptografia de ponta a ponta.

# Regras de Negócio:

1. O usuário só deve conseguir completar o cadastro se tiver fornecido um endereço de email válido.

2. O usuário só deve conseguir completar a aquisição da licença se tiver entrado com informações de pagamento válidas

3. O usuário só deve conseguir realizar o cancelamento da licença caso possua uma licença ativa.

4. O usuário só deve conseguir realizar a avaliação do software caso possua uma licença válida do web app.

5. O sistema só deve realizar a cobrança da renovação da licença do usuário após 30 dias e deve enviar ao usuário um invoice com as informações da cobrança.

# Protótipo das Interfaces

## Página Inicial

![Pagina_Inicial](https://github.com/user-attachments/assets/9a9a6ed4-b2c6-42e9-a40c-4fe40b8179a2)

## Login

![Login](https://github.com/user-attachments/assets/6dce7de7-a574-4bf1-883e-7ff6046f0fbf)


## Cadastro

![Cadastro](https://github.com/user-attachments/assets/507a0350-0e38-4e69-aed3-59b75a632e24)


## Gerenciamento de Inventário

![Gerenciamento_Inventario](https://github.com/user-attachments/assets/92e22765-2fc4-4763-8c4c-f982ec45e7bd)

## Gerenciamento de Vendas

![Gerenciamento_Vendas](https://github.com/user-attachments/assets/8f8ff212-586c-4380-8642-d79e6c97f282)

## Gerenciamento de Clientes

![Gerenciamento_Clientes](https://github.com/user-attachments/assets/288396a6-a427-4095-8684-d7a5b0b25946)

## Relatórios

![Relatorios](https://github.com/user-attachments/assets/d3e2007c-7d56-4064-9d03-4226ed3cb9a0)


## Pagamento

![Pagamento](https://github.com/user-attachments/assets/c1efd38a-d8ad-41d4-9327-53e25c2461b4)

## Suporte

![Suporte](https://github.com/user-attachments/assets/bcacccae-29c9-41d2-a2a5-33c2c0bdd234)

## Avaliação

![Avaliacao](https://github.com/user-attachments/assets/92738f82-f12e-41d5-b8b7-581c7b27b9c8)

## Cancelamento

![Cancelamento](https://github.com/user-attachments/assets/cf3cb66c-273f-4053-a530-cf350444d2f4)

## Email de cancelamento prototipado

![Email](https://github.com/user-attachments/assets/a06e2716-bf81-4282-bfea-ad8331ddffe3)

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

Como cliente, quero poder realizar a aquisição da licença do software para poder utilizar o web app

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

Como usuário, quero poder realizar a avaliação do software para que minha avaliação fique visível no sistema

Critérios de avaliação:
- Usuário deve possuir uma licença válida do web app

Cenário: Avaliação do software

Dado que o usuário possua uma licença válida do web app,

Quando enviar o formulário (disponibilizado no site) preenchido com sua avaliação

Então a avaliação deve ser publicada automaticamente no site do Cordes

## História 05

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

## História 06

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

## História 07

Como cliente, recebo a cada 30 dias a cobrança da renovação da licença do web app junto a um invoice com as informações da cobrança

Critérios de avaliação:
- Cliente deve possuir uma licença válida do web app
- Cliente não deve ter solicitado o cancelamento de sua licença nos últimos 30 dias
- Informações de pagamento devem ser válidas

Dado que o usuário possua uma licença válida do webapp,

Não tenha solicitado o cancelamento da sua licença nos últimos 30 dias

E suas informações de pagamento sejam válidas

Quando chegar o trigésimo dia após a última renovação

Então a cobrança da renovação deve ser feita, o cliente receber o invoice e a licença renovada

# Parte 3

# Diagrama de Contexto

![image](https://github.com/user-attachments/assets/35de7667-13ce-414f-b276-cd6e9fb97951)

# Diagrama de Casos de Uso

![image](https://github.com/user-attachments/assets/3fea6a80-1a9d-4151-a815-985933daad1e)

# Casos de Uso

## Caso 1

|                  |                 |
| ---------------- | --------------- |
| Identificação    | UC01 - COMPRAR LICENÇA |
| Função           | Este caso de uso descreve as etapas percorridas por um cliente para comprar uma licença do webapp |
| Atores           | Usuário sem licença |
| Pré-condição     | O usuário precisa estar logado no sistema |
| Pós-condição     | Licença adquirida e webapp liberado para uso pelo usuário |
| Fluxo Principal - Comprar a Licença | 1 - O usuário seleciona a opção "Assinar Agora" <br><br> 2 - O sisema apresena a tela para que o cliente insira suas informações de pagamento <br><br> 3 - O usuário enra com suas informações de pagamento <br><br> 4 - O sistema valida o pagamento e disponibiliza a licença ao usuário |
| Fluxo de exceção - Informações Inválidas | 1 - O usuário seleciona a opção comprar licença no site do Cordes <br><br> 2 - O sistema apresenta a tela para que o cliente insira suas informações de pagamento <br><br> 3 - O usuário enra com suas informações de pagamento <br><br> 4 - As informações de pagamento são inválidas, a operação é cancelada e a disponibilização da licença não ocorre |
|                  |                 |

## Caso 2

|                  |                 |
| ---------------- | --------------- |
| Identificação     | UC02 - Cancelar Licença |
| Função           | Este caso de uso descreve as etapas percorridas por um cliente para cancelar sua licença do webapp |
| Atores           | Usuário com licença |
| Pré-condição     | Usuário deve estar logado e possuir uma licença válida do webapp |
| Pós-condição     | A licença do usuário é cancelada, a disponibilização do webapp é cessada ao fim do período atual de faturamento, e as cobranças de renovação de licença se encerram|
| Fluxo Principal - Cancelar Licença | 1. O usuário seleciona a opção "Cancelamento" no site do Cordes <br><br> 2 - O sistema apresenta ao usuário com a tela de cancelamento, pedindo que entre com as informações necessárias <br><br> 3 - O usuário entra com as informações requisitadas <br><br> 4 - O sistema envia ao usuário um email com a confirmação do cancelamento <br><br> 5 - O usuário confirma o cancelamento por meio do email <br><br>|
|                  |                 |

## Caso 3

|                  |                 |
| ---------------- | --------------- |
| Identificação     | UC03 - Realizar avaliação |
| Função           | Este caso de uso descreve as etapas percorridas pelo usuário para realizar a avaliação do webapp |
| Atores           | Usuário com licença |
| Pré-condição     | Usuário deve estar logado no sistema e possuir uma licença válida do webapp |
| Pós-condição     | A avaliação do usuário é recebida pela empresa e publicada na internet por meio do serviço Google Meu Negócio |
| Fluxo Principal - Realizar Avaliação | 1 - O usuário seleciona a opção "Feedback" no site do Cordes <br><br> 2 - O sistema redireciona o usuário para um formulário no Google Forms com os campos disponibilizados para avaliação do usário <br><br> 3 - O usuário preenche o formulário com sua avaliação dos serviços do Cordes |
|                  |                 |

## Caso 4

|                  |                 |
| ---------------- | --------------- |
| Identificação     | UC04 - Contatar o suporte |
| Função           | Este caso de uso descreve as etapas percorridas pelo usuário para contatar a equipe de suporte do Cordes |
| Atores           | Cliente sem licença ou Cliente com licença |
| Pré-condição     | Usuário deve estar logado no sistema |
| Pós-condição     | A mensagem do usuário é recebida pela equipe do Cordes que tratará de resolver o problema o quanto antes |
| Fluxo Principal - Contatar o Suporte | 1 - O usuário seleciona a opção "Suporte" no site do Cordes <br><br> 2 - O sistema redireciona o usuário para um formulário no Google Forms com os campos em que o usuário pode especificar no que precisa de suporte <br><br> 3 - O usuário preenche o formulário de suporte com as informações do que necessita de ajuda |
|                  |                 |

## Caso 5

|                  |                 |
| ---------------- | --------------- |
| Identificação     | UC05 - Gerenciar Inventário |
| Função           | Este caso de uso descreve as etapas percorridas pelo usuário para realizar o gerenciamento de inventário no webapp |
| Atores           | Usuário com licença |
| Pré-condição     | Usuário deve estar logado no sistema e possuir uma licença válida do webapp |
| Pós-condição     | O inventário do usuário é atualizado a partir das mudanças que fez |
| Fluxo Principal - Adicionar itens ao inventário | 1 - O usuário seleciona a opção "Inventário" no webapp do Cordes <br><br> 2 - O sistema apresenta ao usuário a tela de gerenciamento de inventário, com todas as opções de CRUD disponibilizadas <br><br> 3 - O usuário preenche os campos com as informações do item que deseja adicionar <br><br> O sistema adiciona o item ao inventário |
| Fluxo Alternativo - Atualizar itens do inventário | 1 - O usuário seleciona a opção "Gerenciar Inventário" no webapp do Cordes <br><br> 2 - O sistema apresenta ao usuário a tela de gerenciamento de inventário, com todas as opções de CRUD disponibilizadas <br><br> 3 - O usuário seleciona o item que quer atualizar e como quer atualizá-lo (aumentar ou diminuir a quantidade, atualizar o preço, etc...) <br><br> O sistema atualiza o item no inventário |
| Fluxo Alternativo - Remover itens do inventário | 1 - O usuário seleciona a opção "Gerenciar Inventário" no webapp do Cordes <br><br> 2 - O sistema apresenta ao usuário a tela de gerenciamento de inventário com todas as opções de CRUD disponibilizadas <br><br> 3 - O usuário seleciona o produto que deseja remover e clica em "Remover" <br><br> 4 - O sistema remove o item do inventário |
| Fluxo de exceção - Informações Faltando ao Adicionar Produto | 1 - O usuário seleciona a opção "Gerenciar Inventário" no webapp do Cordes <br><br> 2 - O sistema apresenta ao usuário a tela de gerenciamento de inventário com todas as opções de CRUD disponibilizadas <br><br> 3 - O usuário não preenche todos os campos de informação disponibilizados <br><br> 4 - O sistema não registra a adição do item e pede ao usuário que complete todos os campos |
|                  |                 |

## Caso 6

|                  |                 |
| ---------------- | --------------- |
| Identificação     | UC06 - Gerenciar Vendas |
| Função           | Este caso de uso descreve as etapas percorridas pelo usuário para realizar o gerenciamento de vendas no webapp do Cordes |
| Atores           | Usuário com licença |
| Pré-condição     | Usuário deve estar logado no sistema e possuir uma licença válida do webapp |
| Pós-condição     | Seção de vendas é atualizada com as mudanças feitas pelo usuário |
| Fluxo Principal - Adicionar uma Venda | 1 - O usuário seleciona a opção "Vendas" no webapp do Cordes <br><br> 2 - O sistema apresenta ao usuário a tela de gerenciamento de vendas com as opções de CRUD disponibilizadas <br><br> 3 - O usuário preenche os campos com as informações da venda que deseja registrar <br><br> 4 - O sistema registra a venda e atualiza a receita total |
| Fluxo Alternativo - Deletar uma Venda | 1 - O usuário seleciona a opção "Vendas" no webapp do Cordes <br><br> 2 - O sistema apresenta ao usuário a tela de gerenciamento de vendas com as opções de CRUD disponibilizadas <br><br> 3 - O usuário seleciona a venda que deseja remover e clica no ícone de deletar <br><br> 4 - O sistema deleta a venda e deduz seu valor da receita total |
|                  |                 |

## Caso 7

|                  |                 |
| ---------------- | --------------- |
| Identificação     | UC07 - Gerenciar Clientes |
| Função           | Este caso de uso descreve as etapas percorridas pelo usuário para realizar o gerenciamento de clientes no webapp |
| Atores           | Usuário com licença |
| Pré-condição     | Usuário deve estar logado no sistema e possuir uma licença válida do webapp |
| Pós-condição     | Seção de clientes é atualizada a partir das mudanças feitas pelo usuário |
| Fluxo Principal - Adicionar Cliente | 1 - O usuário seleciona a opção "Clientes" no webapp do Cordes <br><br> 2 - O sistema apresenta ao usuário a tela de gerenciamento de clientes, com todas as opções de CRUD disponibilizadas <br><br> 3 - O usuário preenche os campos com as informações do cliente que deseja adicionar <br><br> O sistema registra a adição do cliente |
| Fluxo Alternativo - Atualizar Cliente | 1 - O usuário seleciona a opção "Clientes" no webapp do Cordes <br><br> 2 - O sistema apresenta ao usuário a tela de gerenciamento de clientes, com todas as opções de CRUD disponibilizadas <br><br> 3 - O usuário seleciona o cliente que quer atualizar e como quer atualizá-lo (trocar o nome, o email, etc...) <br><br> O sistema atualiza as informações do cliente |
| Fluxo Alternativo - Remover Clientes | 1 - O usuário seleciona a opção "Clientes" no webapp do Cordes <br><br> 2 - O sistema apresenta ao usuário a tela de gerenciamento de clientes com todas as opções de CRUD disponibilizadas <br><br> 3 - O usuário seleciona o cliente que deseja remover e clica em "Remover" <br><br> 4 - O sistema remove o cliente dos registros |
| Fluxo de exceção - Informações Faltando ao Adicionar Cliente | 1 - O usuário seleciona a opção "Clientes" no webapp do Cordes <br><br> 2 - O sistema apresenta ao usuário a tela de gerenciamento de clientes com todas as opções de CRUD disponibilizadas <br><br> 3 - O usuário não preenche todos os campos de informação disponibilizados <br><br> 4 - O sistema não registra a adição do cliente e pede ao usuário que complete todos os campos |
|                  |                 |

## Caso 8

|                  |                 |
| ---------------- | --------------- |
| Identificação     | UC08 - Visualizar ou Exportar Relatórios |
| Função           | Este caso de uso descreve as etapas percorridas pelo usuário para visualizar ou exportar relatórios |
| Atores           | Usuário com licença |
| Pré-condição     | Usuário deve estar logado no sistema e possuir uma licença válida do webapp |
| Pós-Condição     | Relatório visualizado ou baixado pelo usuário |
| Fluxo Principal - Visualizar Relatório  | 1 - O usuário seleciona a opção "Relatórios" no webapp do Cordes <br><br> 2 - O sistema apresenta ao usuário a tela de relatórios com dados gerados a partir das informações registradas pelo usuário no sistema <br><br> 3 - O usuário seleciona qual tipo de relatório deseja ver (Inventário, Vendas, Clientes) <br><br> 4 - O sistema apresenta os relatórios ao usuário|
| Fluxo Alternativo - Exportar Relatórios | 1 - O usuário seleciona a opção "Relatórios" no webapp do Cordes <br><br> 2 - O sistema apresenta ao usuário a tela de relatórios com dados gerados a partir das informações registradas pelo usuário no sistema <br><br> 3 - O usuário seleciona alguma das opções de exportar relatório (formato PDF ou Excel) <br><br> 4 - O relatório é baixado no sistema do usuário |
|                  |                 |

# Modelo Conceitual

![image](https://github.com/user-attachments/assets/c2721c6e-5b50-46c9-bd6b-ae551e020e0f)

OBS: Gerencia = CRUD

# Classes de domínio

## Usuário
Pessoa que está acessando o site ou o webapp

## Licença
Estado de permissão que verifica se o usuário tem acesso ativo ao webapp, que pode ser adquirida.

## Item
Item do estoque do comércio do usuário, que pode ser gerenciado.

## Venda
Venda realizada pelo comércio do cliente, que contém as informações do usuário e do item envolvidos na venda.

## Cliente
Clientes do comércio do usuário, que podem ser gerenciados.

## Relatório
Relatório gerado pelo webapp a partir dos dados cadastrados de item, venda e cliente.

# Parte 4

# Objetivo

Esta parte tem como objetivo detalhar a escolha dos padrões arquiteturais, o projeto de arquitetura e os requisitos não funcionais do projeto de arquitetura.

# Escolha dos Padrões Arquiteturais

O padrão escolhido foi a arquitetura cliente – servidor, devido à sua grande similaridade com a forma como nosso sistema funciona, facilitando a organização das informações, dos componentes, dos requisitos não funcionais e da estrutura fundamental do sistema.

Como trabalhamos com um serviço de armazenamento de informações em nuvem, e com o gerenciamento (CRUD) dessas informações, a arquitetura cliente - servidor representa de maneira acurada todos os processos presentes em nosso sistema.

# Projeto de Arquitetura

![image](https://github.com/user-attachments/assets/a5bb07b1-25b9-4d1a-bacc-2f7cfed3440e)

As interações HTTPS representam as interações do usuário com o site do Cordes, em que o webserver interage com o banco de dados acessando a tabela de informações de clientes para retornar as respostas. As interações SQL representam as interações do usuário diretamente com o webapp do Cordes, em que o webserver interage com o banco de dados acessando a tabela de dados do usuário, que representam os dados fornecidos pelo usuário ao sistema de nuvem do Cordes. As interações entre o webserver e o banco de dados ocorrem por meio de queries SQL.

# Requisitos Não Funcionais

Performance - As requisições ao servidor e resposta ao usuário devem ocorrer em menos de 1000ms, tempo alcançado por meio de otimizações nos códigos e algoritmos utilizados pelo Cordes e otimização do banco de dados.

Segurança - Todas as informações em ambas as tabelas do banco de dados são protegidas com criptografia de ponta a ponta.

Disponibilidade - Os servidores e o acesso aos dados em nuvem devem estar disponíveis 99.9% (0.01% para manutenção e tratamento de erros) do tempo.

Usabilidade - As interfaces apresentadas ao cliente devem ser intuitivas para facilitar o uso por parte do usuário, incluindo menus de navegação concisos, fontes facilmente legíveis, botões claramente visíveis e funcionais, para que o usuário possa encontrar o que deseja com o mínimo de cliques.

Interoperabilidade - Todas as interfaces do site e do webapp devem se adaptar a diferentes tipos de dispositivos (computadores, celulares, tablets, etc...) e a diferentes sistemas operacionais (windows, mac, linux, android, ios, etc..).

