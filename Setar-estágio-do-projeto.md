##### Definição

O projeto é desenvolvido utilizando JSF, sendo assim, para que as mensagens de debug da tela (quando o sistema estiver sendo desenvolvido) apareçam é necessário habilitar o modo de desenvolvimento. 

Para tal, foi criado um nome JNDI (_java:global/wbProjectEnv_) que quando setado pode ser um dos tipos definidos pelo ENUM de configuração do estágio do projeto JSF ([mais detalhes aqui](http://www.java-tutorial.ch/java-server-faces/jsf-project-stage)).

##### Configuração

Pelo _JbossCLI_, criar o seguinte nome JNDI:

- `/subsystem=naming/binding=java\:global\/wbProjectEnv:add(binding-type=simple, type=java.lang.String, value=%ambiente%)`

Onde deve-se substituir %ambiente% pelo ambiente que se deseja utilizar de acordo com o ENUM da especificação. Possíveis valores:

- Development
- Production
- SystemTest
- UnitTest

Sendo que o default, quando valor não é setado, será sempre **Production**.

Para alterar o valor, caso o nome JNDI já exista, utilize o seguinte comando:

- `/subsystem=naming/binding=java\:\global\/wbProjectEnv/:write-attribute(name=value,value=%novo_ambiente%)`

Novamente trocando %novo_ambiente% pelo ambiente desejado e em seguida recarregando as configurações com um `:reload` no console.