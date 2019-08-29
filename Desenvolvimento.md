Nesta seção iremos tratar sobre o que é necessário saber para desenvolver novas funcionalidades no projeto.

## Antes de começar

São pré-requisitos para quem pretende desenvolver funcionalidades no webBudget:

1. Conhecer a linguagem de programação Java
2. Conhecer sobre desenvolvimento web em Java utilizando JSF + [Primefaces](https://www.primefaces.org/)
3. Conhecer sobre CDI ([context and dependency injection](https://blog.caelum.com.br/use-cdi-no-seu-proximo-projeto-java/)) e sua utilização com JSF
4. Conhecer a sobre JPA e JPQL para acesso aos dados do sistema (conhecer o [Delta Spike Data](https://deltaspike.apache.org/documentation/data.html) que se assemelha muito ao Spring Data é um ponto positivo)

Um conhecimento profundo não é necessário, porém, tê-lo vai facilitar alguns entendimentos da arquitetura e frameworks utilizados no projeto.

> Conhecer a estrutura do [AdminLTE](https://adminlte.io/) também poderá ajudá-lo quando você precisar trabalhar na interface do sistema

> Caso você seja iniciante e esta pretendendo aprender com o projeto, é recomendado começar com algo mais simples para a fixação dos conceitos. Para tal, utilize a arquitetura base do webBudget através do projeto Library, disponível [aqui](https://github.com/arthurgregorio/library)

## Organização do código

O código esta organizado de maneira que seja possível isolar cada camada do sistema de maneira simples e prática, facilitando o processo de manutenção e continuidade do sistema.

TODO fazer imagem da estrutura

De uma maneira resumida:

#### Application

Representa o local onde residem todos os componentes que interagem diretamente com a interface do sistema ou que compõem os comportamentos para que ela funcione.

#### Domain

Pacote destinado ao núcleo do sistema, nele está localizada toda a "lógica de negócios", entidades e repositórios de acesso a dados. A maior parte das alterações a serem feitas no sistema alteram classes presentes dentro deste pacote.

#### Infrastructure

Como o próprio nome sugere, este pacote é responsável pelo suporte ao funcionamento do sistema. Nele iremos encontrar as classes e operações responsáveis por processos de inicialização, configuração de frameworks, envio de e-mails entre outros. Este pacote não recebe muitas alterações pois uma vez que a arquitetura esta consolidada, as configurações não tendem a mudar sempre.

## Configurações

O projeto apresenta alguns arquivos de configuração que possivelmente podem mudar de acordo com o seu ambiente mas as configurações mais importantes são feitas diretamente no application server, no caso do webBudget, o Wildfly.

Para facilitar a busca pelos locais corretos de configuração, siga o mapa abaixo:

#### Onde configuro o banco de dados? 

Esta configuração é feita em duas partes, uma dentro do Wildfly onde poderá ser informado o usuário de acesso, senha, URL do banco de dados e configurações do pool de conexões e outra dentro do _persistence.xml_, onde podem ser configurados parâmetros do Hibernate, JPA e o nome JNDI da conexão criada no servidor.

#### Onde configuro minha conta para envio de e-mails?

Esta configuração é feita diretamente no Wildfly, via jBoss-cli ou editando diretamente o arquivo de configuração utilizado pelo servidor que poderá ser o _standalone.xml_ em caso de uma execução no modo standalone ou _domain.xml_ em caso de uma execução no modo domain, para ambos os casos, editar a seção `mail-session`.

#### Quero utilizar LDAP/AD, onde posso configurar?

TODO fazer!

#### Como configurar múltiplos ambientes para o build?

TODO fazer!

#### Como traduzir o sistema para inglês ou espanhol?

TODO fazer!