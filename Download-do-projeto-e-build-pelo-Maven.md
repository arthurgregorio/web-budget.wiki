Fazer o build do projeto é algo muito simples quando você tem uma IDE disponível que consiga importar projetos Java criados pelo Maven e então gerar um WAR.

Caso não tenha, siga os passos abaixo.

***Download e Build***

[Na pagina de releases do projeto](https://github.com/arthurgregorio/web-budget/releases), selecione na versão que desejar o download dos fontes em _tar.gz_ ou _zip_ e descompacte os arquivos em uma pasta. 

[Faça dowload do maven por este link](https://maven.apache.org/download.cgi?Preferred=ftp://mirror.reverse.net/pub/apache/), descompacte os arquivos em uma pasta, renomeie ela para "maven" e copie (a pasta) para dentro do diretório de fontes do webBudget, especificamente no mesmo nível onde estiver o arquivo _pom.xml_.

Dentro da pasta onde reside o arquivo _pom.xml_, execute o seguinte comando (comandos para ambiente windows, mas para Linux, fica mais fácil! :smile:):

> .\maven\bin\mvn clean
> .\maven\bin\mvn package -Pproduction

Uma pasta chamada _target_ será criada e dentro dela o arquivo webBudget-x.x.x.war estará disponível para que você faça o deploy no seu Wildfly.

