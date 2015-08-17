O ambiente para uso do webBudget é bem simples, consiste em um servidor windows ou linux com Java 8 da Oracle e que possa executar uma instância standalone do _Wildfly 8.2.x_ e _MySQL 5.5+/MariaDB 10+/PostgreSQL 9.3+_.

Abaixo segue uma especificação básica levando em conta uma média de 10 pessoas conectadas de forma simultânea na aplicação, caso haja mais acessos será necessário então rever tais configurações a fim de adicionar mais recursos, principalmente memória para o servidor e para o Wildfly.

***Servidor***

Sua máquina deverá ter no mínimo:

- Em ambiente dedicado:
 - 512MB de memória
 - 1GB de disco disponível
 - Processador de 1Ghz+ 
- Em ambiente compartilhado:
 - 1.5GB de memória
 - 2GB em disco disponível> 
 - Processador de 2.0GHZ+ 

***Configurando o Wildfly***

Para um bom aproveitamento é necessário configurar os valores mínimos e máximos para a HEAP da JVM, ou seja, no arquuivo _standalone.conf_ dentro da pasta bin no diretório de instalação do wildfly, alterar a linha correspondente:

> JAVA_OPTS="-Xms64m -Xmx512m -XX:MaxPermSize=256m -Djava.net.preferIPv4Stack=true"

para, em ambientes dedicados:

> JAVA_OPTS="-Xms128m -Xmx256m -Djava.net.preferIPv4Stack=true"

ou, em ambientes compartilhados:

> JAVA_OPTS="-Xms128m -Xmx512m -Djava.net.preferIPv4Stack=true"

Caso haja mais recursos disponíveis, alem dos mínimos indicados, setar apenas o parâmetro _-Xms128m_ e o _-Xmx_ então será correspondente a até 50% do máximo de memória física do sistema quando usado Java 8.

***Banco de dados***

Nenhuma configuração é necessária, porém no caso de um grande quantidade de usuários talvez seja interessante dar uma tunada no banco a fim de garantir mais performance.