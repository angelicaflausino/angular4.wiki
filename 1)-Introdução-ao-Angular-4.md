Esse é um guia baseado na tradução da documentação do Angular versão 4.2.6 disponível no site [angular.io](https://angular.io/guide/quickstart) e tem por objetivo ser referência pessoal para aprendizagem e conhecimento das novas features do framework. 
Muita coisa mudou da versão 1.x até a versão 4 do Angular, então hoje em relação ao novo Angular eu me sinto como se estivesse no primeiro dia de aula. Então guarde tudo que você aprendeu sobre as primeiras versões do Angular e abra sua mente para um novo framework, aliás antes você falava AngularJs, hoje com a nova versão refere-se ao framework somente como Angular e na verdade a versão 2 e 4 são tratadas como (é) um novo framework, portanto o AngularJs é uma feature totalmente diferente do que está no novo Angular.

# Instalação

Antes de qualquer coisa, é necessário instalar o Node.js e o npm (que geralmente já é instalado junto com pacote do Node.js). Uma recomendação do angular é que sua máquina esteja executando pelo menos a versão 6.9.x do [Node.js](https://nodejs.org/en/) e a versão 3.x.x do [npm](https://www.npmjs.com/).
Baixe o pacote do Node.js e execute o instalador, depois de instalado abra o prompt de comando no Windows e se tudo ocorreu como esperado digite:
`node -v` para visualizar a versão do node.js
`npm -v` para visualizar a versão do npm

Node.js, npm? hãn? 
O Node.js é uma plataforma para desenvolvimento de aplicações server-side baseadas em rede utilizando Javascript e o V8 Javascript Engine (o mesmo engine do Google Chrome), ou seja Javascript também é linguagem de servidor meu amigo e se você não sabe javascript tá na hora de abraçar aquela bíblia de javascript para poder trabalhar com esses carinhas.
O npm é o gerenciador de instalações de pacotes do Node.js, é como o Nuget para Asp.Net ou Maven para Java. Mas não vamos perder o foco agora.

# @angular/cli
É a interface de linha de comando do Angular e saiba que você vai utilizar isso e muito para criar seus projetos, com ele você pode adicionar arquivos, compilar, fazer deploy e testar o seu projeto. Sua instalação é feita através do npm portanto no prompt execute `npm install -g @angular/cli` (esse comando fará a instalação global do angular/cli na sua máquina, assim será possível executá-lo direto no prompt).

# Criando um novo projeto
No prompt de comando você poderá criar o esqueleto da sua aplicação é só rodar `ng new nome-do-app`.Não tenha pressa, vai demorar um pouco até criar tudo, portanto não pense que travou o pc ou algo do tipo, vai tomar um café!

# Servindo a aplicação
Depois de ter criado seu projeto o angular/cli vai te avisar disso! É só navegar até a pasta do projeto com o comando `cd nome-do-app` e depois executar `ng serve --open` se o seu ambiente estiver configurado corretamente será aberto no navegador o endereço http://localhost:4200/ e você verá uma mensagem de boas-vindas ou App works! 

# Editanto seu primeiro componente Angular
Uma coisa que você vai observar na nova versão do Angular é que quase tudo é components, pense neles como os controllers do angularjs.

O CLI cria o primeiro componente do Angular para você. Ele é o componente root (raiz) e a nomenclatura convensional é **app-root** localizado na pasta do projeto _./src/app/app.component.ts_, abra o arquivo e modifique a propriedade **title** para o texto que desejar! Depois disso você também poderá modificar a folha de estilo do component que está na pasta _./src/app/app.component.css_ salve as alterações nos arquivos e atualize a página do navegador. O bacana do Angular CLI é que ele fica observando as mudanças dos arquivos e não é necessário ficar servindo a aplicação toda vez que alterar algo. 
