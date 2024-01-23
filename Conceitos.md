# Conceitos

O angular é um framework de javascript que usa componentes e directivas para construir uma aplicação web.

A arquitetura do Angular é conhecida como MVVM: Model - View - ViewModel permitindo que a view e os componentes possam ser separados da lógica de negócio, ficando por responsabilidade da ViewModel que atua nas informações dos modelos e envia as informações para serem renderizadas pela View.

## Componentes

São como peças de legos que ao juntar formam uma aplicação web.

- Somente uma instância por DOM (Document Object Model)
- Adicionam comportamentos na DOM
- Suporta o uso de Views (templates)

### Entry components

Onde é especificado a listagem de componentes que devem ser compilados quando um modulo for definido. Os componentes listados aqui podem ser carregados dinamicamente na view.

### Injeção de dependências

A injeção de dependências é realizada nos providers, que aceita um array de valores, tornando o código flexível e desacoplado, separando responsabilidade de classe / objeto, definindo pela injeção as dependências daquela classe.

### Binding

**Property**

As propriedades de um elemento HTML podem ter seus valores alterados pelo binding.

```jsx
<input [value]="'Some value'" type="text" id="name" name="name" required minlength="4" maxlength="8" size="10">

let text = "Some awesome text"; 
<p [innerText] = "text"></p>

<table>
	<tr>
		<td [attr.aria-label] = "name">
		</td>
	</tr>
</table>
```

**Event**

Também podemos chamar funções ou alterar valores de variáveis utilizando os [[eventos javascript](https://www.marciobrasil.net.br/javascript-2/lista-completa-de-eventos-javascript.html)](https://www.marciobrasil.net.br/javascript-2/lista-completa-de-eventos-javascript.html).

```jsx

let buttonText = "Not clicked!";

someMethod(buttonText) {
	console.log("Button was clicked and this value changed to ");
	console.log(buttonText);
}

<button (click) = "someMethod(buttonText = 'Clicked!')">{{buttonText}}</button>

<button [style.color] = "isValid ? 'green' : 'red'"> (click)="isValid" = !isValid">Click here</button>
```

**NgModel**

É um fluxo bidirecional, atualizando o valor dinâmicamente pelo disparo de eventos.

```jsx
<input [ngModel]="valor" (ngModelChange)="valorMaiusculo($event)" id="exemplo-maiusculo">
```

## Directives

- Múltiplas instâncias por DOM
- Não suporta Views

## Decorators

É uma feature experimental do Typescript, serve para definir classes e propriedades do Angular, no qual uma classe pode ser definida como modulo, componente, service, pipe ou directive pelo decorator atribuído a esta.

Ex. @NgModule, @Component, @Pipe, @Directive, @Injectable (service)…

## Models

O angular tem um um sistema modular chamado de engenharia de módulos (@NgModules) onde uma aplicação em angular tem pelo menos um modulo que é o AppModule.

Os módulos é uma ótima forma de organizar a aplicação e extender sua utilização, sendo que muitas libs do angular são módulos como FormModule, RouterModule… como também libs externas vistos no AngularMaterial, Ionic…

## Declarations

Usado para registrar um componente, pipe ou directiva no angular module.

Um componente só pode estar registrado dentro de um módulo.

## Pipes

## Life cycle hooks

![Captura de Tela 2023-04-17 às 15.55.08.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/53f8641f-3c03-410f-9d45-30b0c58d1293/Captura_de_Tela_2023-04-17_as_15.55.08.png)

changes in angular: timeout, intervals, button clicks, select value change, input keybords, api calls…

## View queries

Utilizado para obter elementos por referencia.

### ViewChild/ViewChildren

Pega um elemento por referência da view via component type ou template.

```jsx
//OneComponent
export class OneComponent {
	@input() name: string;
	private lastname: string;

	message() {
		console.log("OneComponent: hello!");
	}
}

//app.component.html
<one-component name="{{ name }}"></one-component> //*1
<one-component #oneComponent name="{{ name }}"></one-component> //*2

//app.component.ts
import { OneComponent } from './one-component.component';

export class AppComponent implements AfterViewInit {
	name = 'Angular';
	
	//*1 pega informação do component filho existente no template deste componente
	@ViewChild(OneComponent) oneComponent: OneComponent;

	//*2 pega informação pelo apelido do component #oneComponent
	@ViewChild(oneComponent) oneComponentByNickname: OneComponent;

	//*3 pega informação pelo apelido do component #oneComponent lendo o View Container Ref
	@ViewChild("oneComponent"), { read: ViewContainerRef } ) oneComponentByNicknameVCRef: ViewContainerRef;

	//*4 pega informação pelo apelido do component #oneComponent lendo o View Container Ref
	@ViewChild(oneComponent, { read: TemplateRef } ) oneComponentByNicknameTemplateRef: TemplateRef<HTMLElement>;

	ngAfterViewInit() {
		console.log('oneComponent: ', this.oneComponent);
		console.log('oneComponentByNickname: ', this.oneComponentByNickname);
		console.log('oneComponentByNicknameVCRef: ', this.oneComponentByNicknameVCRef);
		console.log('oneComponentByNicknameTemplateRef: ', this.oneComponentByNicknameTemplateRef);
	}
}
```

### ContentChild/ContentChildren

## Angular CLI

O cli (command line interface) é uma ferramenta de linha de comando que permite criar, gerenciar e executar projetos angular, oferecendo uma série de comandos para auxiliar em várias frentes.