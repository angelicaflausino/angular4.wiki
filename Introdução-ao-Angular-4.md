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
É a interface de linha de comando do Angular e saiba que você vai utilizar isso e muito para criar seus projetos, com ele você pode adicionar arquivos, compilar, fazer deploy e testar o seu projeto. Sua instalação é feita através do npm portanto no prompt execute `npm install -g @angular/cli` (esse comando fará a instalação global do angular/cli na sua máquina, assim será possível executá-lo direto no prompt.

# Criando um novo projeto
No prompt de comando você poderá criar o esqueleto da sua aplicação é só rodar `ng new nome-do-app`.Não tenha pressa, vai demorar um pouco até criar tudo, portanto não pense que travou o pc ou algo do tipo, vai tomar um café!

# Servindo a aplicação
Depois de ter criado seu projeto o angular/cli vai te avisar disso! É só navegar até a pasta do projeto com o comando `cd nome-do-app` e depois executar `ng serve --open` se o seu ambiente estiver configurado corretamente será aberto no navegador o endereço http://localhost:4200/ e você verá uma mensagem de boas-vindas ou App works! 

# Editanto seu primeiro componente Angular
Uma coisa que você vai observar na nova versão do Angular é que quase tudo é components, pense neles como os controllers do angularjs.

O CLI cria o primeiro componente do Angular para você. Ele é o componente root (raiz) e a nomenclatura convensional é **app-root** localizado na pasta do projeto _./src/app/app.component.ts_, abra o arquivo e modifique a propriedade **title** para o texto que desejar! Depois disso você também poderá modificar a folha de estilo do component que está na pasta _./src/app/app.component.css_ salve as alterações nos arquivos e atualize a página do navegador. O bacana do Angular CLI é que ele fica observando as mudanças dos arquivos e não é necessário ficar servindo a aplicação toda vez que alterar algo. 

# Revisão de arquivos do projeto
O arquivo **README.md** criado por padrão no projeto, tem algumas informações básicas de como utilizar os comandos do CLI, para saber mais visite o repositório do [Angular CLI](https://github.com/angular/angular-cli)

## A pasta src
Sua aplicação está localizada na pasta **src**. Todos os components, templates, styles, images e qualquer coisa que seu app utilizar é encontrado nesta pasta. Qualquer arquivo fora desta pasta são utilizados para realizar a compilação da sua aplicação.

### Estrutura de pastas

![Pasta src](https://goo.gl/photos/FZ5qQrK74sfESC2u9)

**_app/app.component.{ts,html,css,spec.ts}_** - Define o **AppComponet** que possui templates HTML, folhas de estilo e testes de unidade. É o componente raiz da aplicação e poderá se tornar uma árvore de                                   componentes aninhados a medida que sua aplicação crescer.

**_app/app.module.ts_** - Define o módulo raiz **AppModule** e diz ao Angular como "montar" a aplicação.

**_assets/*_** - Pasta utilizada para colocar imagens e qualquer outra coisa utilizada como recurso na sua aplicação.

**_environments/*_** - Contém arquivos para cada um de seus ambientes de destino, onde em cada ambiente é exportado as variáveis de configuração de sua aplicação. Os arquivos são substítuidos on-the-fly, ou seja quando a aplicação é compilada. É possível usar um terminal da API diferente para o cada ambiente (desenvolvimento, produção, testes). Você pode até utilizar alguns serviços de simulação. De qualquer maneira o CLI do Angular te dará cobertura aos diversos ambientes.

**_favicon.icon_** - Por padrão é o ícone do Angular que ficará na barra de título do navegador.

**_index.html_** - A página HTML principal de sua aplicação. Na maioria das vezes você não precisará editar (sonho!?), já que o CLI adiciona automaticamente todos os arquivos javascript e css ao construir a aplicação, para que não seja necessário adicionar as tags de script e links para referenciar seus arquivos.

**_main.ts_** - É o ponto de entrada principal da sua aplicação. Compila o aplicativo com o compilador de javascript JIT (Just in Time) e bootstraps (inicializadores) do módulo raiz da aplicação **AppModule**, para ser executado no navegador. Também é possível utilizar o compilador AOT (Ahead-of-Time) sem alterar qualquer código da aplicação, basta digitar o comando `ng build --aot` ou `ng server --aot`, ou seja você escolhe o momento de compilação do código, no tempo de execução **JIT** (no navegador do usuário) ou **AOT** onde o compilador é executado uma vez em tempo de compilação. Cada compilador tem seus prós e contras e a variam dependendo do cenário da sua aplicação.

**_polyfill.ts_** - Polyfills ajuda a normalizar as diferenças dos padrões dos navegadores web. 

**_styles.css_** - Nesse arquivo é definido os estilos globais da sua aplicação. Na maioria das vezes é utilizado estilos locais em seus componentes para facilitar a manutenção, mas os estilos que afetam todo seu aplicativo precisam estar em um arquivo central.

**_test.ts_** - Ponto de entrada principal para testes de unidade. 

**_tsconfig_** - Arquivos de configuração do compilador do TypeScript para a aplicação Angular **tsconfig.app.js** e para teste de unidade **tsconfig.spec.json**