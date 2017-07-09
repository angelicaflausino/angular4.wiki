
# Revisão de arquivos do projeto
O arquivo **README.md** criado por padrão no projeto, tem algumas informações básicas de como utilizar os comandos do CLI, para saber mais visite o repositório do [Angular CLI](https://github.com/angular/angular-cli)

## A pasta src
Sua aplicação está localizada na pasta **src**. Todos os components, templates, styles, images e qualquer coisa que seu app utilizar é encontrado nesta pasta. Qualquer arquivo fora desta pasta são utilizados para realizar a compilação da sua aplicação.

### Estrutura de pastas 

**imagem**

**_app/app.component.{ts,html,css,spec.ts}_** - Define o **AppComponet** que possui templates HTML, folhas de estilo e testes de unidade. É o componente raiz da aplicação e poderá se tornar uma árvore de                                   componentes aninhados a medida que sua aplicação crescer.

**_app/app.module.ts_** - Define o módulo raiz **AppModule** e diz ao Angular como "montar" a aplicação.

**_assets/*_** - Pasta utilizada para colocar imagens e qualquer outra coisa utilizada como recurso na sua aplicação.

**_environments/*_** - Contém arquivos para cada um de seus ambientes de destino, onde em cada ambiente é exportado as variáveis de configuração de sua aplicação. Os arquivos são substítuidos on-the-fly, ou seja quando a aplicação é compilada. É possível usar um terminal da API diferente para o cada ambiente (desenvolvimento, produção, testes). Você pode até utilizar alguns serviços de simulação. De qualquer maneira o CLI do Angular te dará cobertura aos diversos ambientes.

**_favicon.icon_** - Por padrão é o ícone do Angular que ficará na barra de título do navegador.

**_index.html_** - A página HTML principal de sua aplicação. Na maioria das vezes você não precisará editar (sonho!?), já que o CLI adiciona automaticamente todos os arquivos javascript e css ao construir a aplicação, para que não seja necessário adicionar as tags de script e links para referenciar seus arquivos.

**_main.ts_** - É o ponto de entrada principal da sua aplicação. Compila o aplicativo com o compilador de javascript JIT (Just in Time) e bootstraps (inicializadores) do módulo raiz da aplicação **AppModule**, para ser executado no navegador. Também é possível utilizar o compilador AOT (Ahead-of-Time) sem alterar qualquer código da aplicação, basta digitar o comando `ng build --aot` ou `ng server --aot`, ou seja você escolhe o momento de compilação do código, no tempo de execução **JIT** (no navegador do usuário) ou **AOT** onde o compilador é executado uma vez em tempo de compilação. Cada compilador tem seus prós e contras e necessidade de utilizar um ou outro depende do cenário da sua aplicação.

**_polyfill.ts_** - Polyfills ajuda a normalizar as diferenças dos padrões dos navegadores web. 

**_styles.css_** - Nesse arquivo é definido os estilos globais da sua aplicação. Na maioria das vezes é utilizado estilos locais em seus componentes para facilitar a manutenção, mas os estilos que afetam todo seu aplicativo precisam estar em um arquivo central.

**_test.ts_** - Ponto de entrada principal para testes de unidade. 

**_tsconfig_** - Arquivos de configuração do compilador do TypeScript para a aplicação Angular **tsconfig.app.js** e para teste de unidade **tsconfig.spec.json**

## A pasta root
O **src/* é apenas um dos itens dentro da pasta raiz do projeto. Outros arquivos são utilizados para construir, testar, manter, documentar e implantar a aplicação. Portanto esses arquivos de vão na pasta raiz do projeto.

### Estrutura de pastas

**imagem**

**_e2e/_** - Arquivos de testes End-to-End. Não é recomendado estar na pasta **src** porque os testes E2E são realmente um aplicativo separado que só é utilizado para testar a aplicação principal. Isso deve-se também porque eles têm o seu próprio _tsconfig.e2e.json_.

**_node_modules/_** - Ao criar o projeto o Node.js cria a pasta e coloca todos os módulos de terceiros listados no **package.json**.

**_.angular-cli.json_** - Configuração para o CLI do Angular. Nele é possível definir vários padrões e configurar quais arquivos são incluídos quando é compilado o projeto. 

**_.editorconfig_** - Configuração simples para o seu editor de código, que garante que todos editores ao carregarem o seu projeto mantenham a mesma configuração.

**_.gitignore_** - Configuração de Git (controle de versionamento do projeto) para garantir que os arquivos gerados automaticamente não são comprometidos ao controle de origem.

**_karma.conf.js_** - Configuração de teste de unidade para o Karma test runner, utilizado quando é executado o comando `ng test`.

**_package.json_** - É utilizado para configurar os pacotes e depêndencias do projeto instalados pelo **npm*, também é possível adicionar scripts para a inicialização da aplicação.

**_protractor.conf.js_** - Configuração para o Protract para testes End-to-end, quando é executado o comando `ng e2e`.

**_README.md_** - Documentação básica do projeto, preenchido com informações de comando CLI. Contém instruções sobre o objetivo do seu projeto para leitores de repositórios públicos.

**_tsconfig.json_** - Configuração do compilador de TypeScript para o editor de código (IDE).

**_tslint.json_** - Utilizado para configurar o TSLint em conjunto com o Codelyzer, utilizado quando é executado o `ng lint`. O TSLint é um programa de análise estática utilizado para checar o código javascript e manter as boas práticas de desenvolvimento da linguagem