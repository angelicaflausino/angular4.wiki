# Visão Geral

Angular é um framework utilizado para desenvolvimento de aplicativos web, que utiliza JavaScript ou uma linguagem que compila para JavaScript, exemplo: TypeScript.
Sua estrutura consiste de várias bibliotecas, o core (núcleo) e algumas bibliotecas opcionais.
Você desenvolve aplicações com Angular compondo no código HTML modelos de marcação Angular, desenvolvendo classes componentes para gerenciar modelos, acrescentando lógida da aplicação em componentes e serviços em módulos.
Em seguida, você inicia o aplicativo fazendo o _bootstrapping_ do módulo root (raiz). O Angular inicializa e apresenta o conteúdo do aplicativo em um navegador e responde às interações do usuário de acordo com as intruções que você desenvolveu.

**imagem de detalhe da arquitetura**

## Módulos
O Angular é baseado em módulos e tem o seu próprio sistema de modularidade chamados de _Módulos Angulares_ ou _NgModules_.
Todo aplicativo deve ter ao menos uma classe do módulo Angular, o módulo root, é nomeado por conversão como **AppModule**.
Enquanto o módulo raiz pode ser o único módulo em uma pequena aplicação, a maioria dos aplicativos possuem diversos módulos de recursos, cada um sendo um bloco coeso de código dedicado a um domínio de aplicação, um fluxo de trabalho, ou um conjunto estreitamente relacionado às suas capacidades.
Um módulo Angular, seja ele o root ou um recurso, é uma classes e utiliza o **decorator** `@NgModule`.

> Decorators são funções que modificam classes JavaScript. Angular possui muitos decorators que atribuem metadados para as classes para que o compilador tenha o conhecimento das classes e saiba como elas devem funcionar.

**NgModule** é uma função decorator que leva um único objeto de metadados, cujas as propriedades descrevem o módulo. As propriedades mais importantes são:

* declarations - A classe de view que pertence ao módulo. Angular possui três tipos de classes de view: _components_, _directives_ e _pipes_.
* exports - O subconjunto de declarações que devem ser visível e utilizável no componente template de outros módulos.
* imports - Outros módulos que exportam classes e são depedências do componente.
* providers - Criadores de serviços que o módulo contribui para a coleta global de serviços, eles se tornam acessíveis em todas as partes do aplicativo.
* bootstrap - A tela principal do aplicativo, chamado de componente raiz, que hospeda todos os outros pontos de view do aplicativo. Somente o módulo raiz deverá ter a propriedade bootstrap no módulo.

## Exemplo de um módulo:
```javascript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

@NgModule({
    imports: [ BrowserModule ],
    providers: [ Logger ],
    declarations: [ AppComponent ],
    exports: [ AppComponent ],
    bootstrap: [ AppComponent ]
   })
   export class AppModule { }
```