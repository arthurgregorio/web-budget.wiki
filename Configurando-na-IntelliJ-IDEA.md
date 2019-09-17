O sistema utiliza o servidor de aplicação Wildfly versão 16+ e para configurá-lo na IJ você irá precisar estar executando a versão Ultimate da IDE. Sim, a versão paga.

> Caso você passe a ser um contribuidor assíduo do projeto poderá estar elegível para uma licença grátis atrela ao desenvolvimento do webBudget conforme regras para licenças de desenvolvimento open-source da JetBrains

Estando com a sua versão Ultimate da IJ, no canto superior direito clique para adicionar uma nova configuração de deploy e então selecione o ícone do "+" e: JBoss Server > Local.

Um novo conjunto de informações devem aparecer ao lado e então você deverá informar o caminho para o servidor clicando em "configurar" e abaixo as informações para deploy (como nesta [imagem](https://i.imgur.com/YVXyG4Z.png)).

> Lembrando que o usuário e senha informados durante esta configuração representam aqueles que você criou durante a configuração inicial do Wildfly, para mais detalhes, [acesse aqui]().

Feita a configuração do application server já será possível realizar o build e deploy do sistema.