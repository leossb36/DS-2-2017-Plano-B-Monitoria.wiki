## Histórico de Revisões

| Data | Versão | Descrição | Autor |
--------- | ------ | ------- | -------
10/09/2017 | 0.1 | Criação do documento | Leonardo Dos Santos, João Vitor Ramos, Lucas Gomes, Thiago Ferreira, Vinícius Edwardo, Davi Dantas |
11/10/2017 | 0.2 | Ajustando template da documentação | Leonardo Dos Santos |

------------------------------------

 1. [Introdução](#1introdu%C3%A7%C3%A3o)<br />
 2. [Descrição geral do sistema](#2descri%C3%A7%C3%A3o-geral-do-sistema)<br />
 3. [Requisitos funcionais](#3-requisitos-funcionais)<br />
 4. [Requisitos não-funcionais](#4requisitos-n%C3%A3o-funcionais)<br />
 5. [Referências bibliográficas](#5refer%C3%AAncias-bibliogr%C3%A1ficas)<br />

------------------------------------

### 1.Introdução
<p align = "justify">Este documento especifica os requisitos do site da empresa de monitoria Plano B Monitoria, fornecendo aos desenvolvedores as informações necessárias para o projeto e implementação, assim como para a realização de testes e homologação do sítio.<br />

### 1.1 Visão geral do documento

<p align = "justify">Além desta seção introdutória, as seções seguintes estão organizadas como descrito abaixo.<br />
1. 	Seção 2 – Descrição geral do sistema: Descreve de forma abrangente todo o conteúdo inserido dentro do sítio que será desenvolvido, clarificando seu escopo e a finalidade do projeto.<br />
2. 	Seção 3 – Requisitos funcionais : Específica todos os casos de uso do sistema, descrevendo os fluxos de eventos, prioridades, atores, entradas e saídas de cada caso de uso a ser implementado.<br />
3. 	Seção 4 – Requisitos não-funcionais: Específica alguns dos requisitos não funcionais do sistema, divididos em requisitos de usabilidade, desempenho e requisitos de hardware e software.<br />
4. 	Seção 5 – Referências: Apresenta referências para outros documentos utilizados para a confecção deste documento.<br />

### 1.2 Convenções, termos e abreviações

RF: Requisito funcional
RNF: Requisito não funcional

#### 1.2.1     Identificação dos requisitos

<p align = "justify">Por convenção, a referência a requisitos é feita através do nome da subseção onde eles estão descritos, seguidos do identificador do requisito, de acordo com a especificação a seguir:<br />
[nome da subseção. identificador do requisito]<br />


<p align = "justify">Por exemplo, o requisito funcional [Recuperação de dados.RF016] deve estar descrito em uma subseção chamada “Recuperação de dados”, em um bloco identificado pelo número [RF016]. Já o requisito não-funcional [Confiabilidade.NF08] deve estar descrito na seção de requisitos não-funcionais de Confiabilidade, em um bloco identificado por [NF08].

<p align = "justify">Os requisitos devem ser identificados com um identificador único. A numeração inicia com o identificador [RF01] ou [NF01] e prossegue sendo incrementada à medida que forem surgindo novos requisitos.<br />

#### 1.2.2     Prioridades dos requisitos

<p align = "justify">Para estabelecer a prioridade dos requisitos, nas seções 3 e 4, foram adotadas as denominações “essencial”, “importante” e “desejável”.
5. 	Essencial é o requisito sem o qual o sistema não entra em funcionamento. Requisitos essenciais são requisitos imprescindíveis, que têm que ser implementados impreterivelmente.
6. 	Importante é o requisito sem o qual o sistema entra em funcionamento, mas de forma não satisfatória. Requisitos importantes devem ser implementados, mas, se não forem, o sistema poderá ser implantado e usado mesmo assim.
7. 	Desejável é o requisito que não compromete as funcionalidades básicas do sistema, isto é, o sistema pode funcionar de forma satisfatória sem ele. Requisitos desejáveis podem ser deixados para versões posteriores do sistema, caso não haja tempo hábil para implementá-los na versão que está sendo especificada.

### 2.Descrição geral do sistema


<p align = "justify">O WebApp da Plano B Monitoria será criado por meio da linguagem Ruby utilizando o Framework Rails para a criação da aplicação. O app deverá atender os requisitos funcionais estabelecidos pelo cliente para o site, aonde, este disponibiliza a função de criação, exclusão,edição e visualização de serviços para os administradores. Também será disponibilizado a funcionalidade de orçamentos para clientes e também a possibilidade de entrar em contato com o fornecedor do serviço oferecido no site, dando também capacidades administrativas gerais ao administrador. O sistema apresentará informações sobre a empresa e alguns fatos relevantes quanto aos serviços oferecidos pela mesma. Os sistema utilizará a armazenagem de dados por meio do banco oferecido pela plataforma Rails, devendo, este como todo, atingir todos os requisitos não funcionais, que incluem, agilidade no acesso e interface amigável e intuitiva ao usuário.

### 3. Requisitos funcionais 
#### [RF01] Criação do serviço

<p align = "justify">Descrição do RF: Este caso de uso permite aos administradores criarem quais são os serviços da Plano B Monitoria.

Prioridade: Essencial.
 
Entradas ou pré-condições: As informações do serviço a ser criado.
 
Saídas e pós-condição:  Criação dos serviços que a Plano B Monitoria deseja disponibilizar aos clientes.
 
#### [RF02] Excluir serviço
Descrição do RF: Este caso de uso permite aos administradores excluir quaisquer serviço da Plano B Monitoria.

Prioridade: Essencial.
 
Entradas ou pré-condições: O serviço que deseja excluir.
 
Saídas ou pós-condição: Excluir serviço que esteja em desuso ou que tenha sido criado de forma indesejada.

#### [RF03] Editar serviço.

<p align = "justify">Descrição do RF: Este caso de uso permite aos administradores editar todos os serviços criados da Plano B Monitoria a fim de atualizar os dados.

Prioridade: Essencial.
 
Entradas ou pré-condições: A informação e qual serviço a ser editado.
 
Saídas ou pós-condição: Editar os serviços que foram criados para Plano B Monitoria.

#### [RF04] Visualizar serviço.

<p align = "justify">Descrição do RF: Este caso de uso permite aos administradores visualizar todos os serviços criados da Plano B Monitoria.

Prioridade: Essencial.

Entradas ou pré-condições: Nenhum.
 
Saídas ou pós-condição: Visualizar os serviços que foram criados para Plano B Monitoria.

#### [RF05] Calcular orçamento

<p align = "justify">Descrição do RF: Este caso de uso permite que o usuário calcule o valor de um serviço com base em sua localidade, finalidade do reforço e quantidade de aulas. 

Prioridade: Essencial.


<p align = "justify">Entradas ou pré-condições: Recebe como entrada a localidade do usuário, finalidade do reforço, tipo e quantidade de aulas.
 
Saídas ou pós-condição: O usuário visualiza o valor do orçamento calculado.

#### [RF06] Enviar orçamento para e-mail

<p align = "justify">Descrição do RF: Este caso de uso permite que o usuário envie o orçamento já realizado para o próprio email, com o intuito de guardá-lo e utilizá-lo posteriormente como base para a compra dos serviços.

Prioridade: Desejável.

Entradas ou pré-condições: recebe como entrada o orçamento já realizado e o email do solicitante.
 
Saídas ou pós-condição: o usuário recebe o orçamento via email.

#### [RF07] Solicitar aula a partir do orçamento

<p align = "justify">Descrição do RF: Este caso de uso permite que o usuário, após calcular o orçamento da aula, possa solicitar a realização dela.
 
Prioridade: Desejável.
 
Entradas ou pré-condições: Solicitação de aula após a realização do orçamento.
 
Saídas ou pós-condição: A aula é solicitada com sucesso.

#### [RF08] Entrar em contato com a plano B monitoria

<p align = "justify">Descrição do RF: Este caso de uso permite que o usuário, por meio de um formulário, entre em contato com os administradores para maiores informações ou alguma dúvida pertinente sobre os serviços prestados. 

Prioridade: Essencial.

Entradas ou pré-condições: Recebe como entrada a mensagem do usuário com email e nome o identificando 
 
Saídas ou pós-condição: O usuário entra em contato com a plano B monitoria
 
#### [RF09] Manter administrador
Descrição do RF: Este caso de uso permite a criação, edição e exclusão de um administrador.
 
Prioridade: Essencial.
 
Entradas ou pré-condições: Dados do administrador
 
Saídas ou pós-condição: O administrador é criado, editado ou excluído.
 

#### [RF10] Exibir informações sobre a Plano B Monitoria

<p align = "justify">Descrição do requisito: Este caso de uso permite que o usuário, através de um link no site possa visualizar as informações da equipe e história do projeto em uma página do site voltada para o assunto.

Prioridade: Essencial.
 
Entradas ou pré-condições: Nenhuma.
 
Saídas ou pós-condição: Página do site especificada para a disponibilização das informações.

#### [RF11] Manter usuário
Descrição do RF: Este caso de uso permite a criação, edição e exclusão de um usuário.
 
Prioridade: Essencial.
 
Entradas ou pré-condições: Dados do usuário
 
Saídas ou pós-condição: O usuário é criado, editado ou excluído.

### 4.Requisitos não-funcionais
 
#### [RNF01] Usabilidade

<p align = "justify">O sistema deve possuir uma interface amigável ao usuário de modo que a sua utilização seja uma boa experiência a quem o acessa. Possuindo cores chamativas, letras em tamanho visível e imagens para maior interatividade.

#### [RNF02] Desempenho  

<p align = "justify">O sistema deverá responder rapidamente às ações do usuário não levando mais que um segundo para realizar a atividade solicitada.
  
#### [RNF03] Hardware e software
O sistema será desenvolvido utilizando o Framework Rails, que possui como base a linguagem de programação Ruby.
  
### 5.Referências bibliográficas
 
1.  Template de Documento:
softwarelivre.org/articles/0142/.../documentoRequisitos__2_.doc 

2. Moodle da Disciplina de Desenvolvimento de Software:
https://aprender.ead.unb.br/course/view.php?id=4351

3. Github disciplina GPP/MDS da UnB-FGA:
https://github.com/fga-gpp-mds

