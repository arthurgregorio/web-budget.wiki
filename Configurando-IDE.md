Nesta seção iremos tratar do processo de configuração do projeto na sua IDE de preferência.

## Abrindo o projeto

Por se tratar de um projeto que utiliza o Maven como gerenciador de build, o processo de configuração para desenvolvimento é muito simples: basta abrir o projeto na IDE de sua escolha.

Um build inicial deverá ser executado para que todas as dependências sejam baixadas do repositório central e o projeto então estará pronto para que o desenvolvedor possa codificar novas funcionalidades.

> **Importante:** para o Eclipse, o Lombok requer uma configuração especial para que suas annotations possam funcionar corretamente. Esta configuração pode ser encontrada na [página oficial do projeto](https://projectlombok.org/setup/eclipse).

## Configurando o deploy

Todas as IDE's exigem uma configuração específica para o servidor de aplicação, abaixo veremos como fazer o processo de configuração na IntelliJ IDEA Ultimate (que possui suporte ao JavaEE e servidores de aplicação) e no Netbeans 11. 

* [Configurando no Netbeans](Configurando-no-Netbeans)
* [Configurando na IntelliJ IDEA Ultimate](Configurando-na-IntelliJ-IDEA)