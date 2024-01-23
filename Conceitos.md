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

## Sincrono

É uma função pausada a ser realizada uma requisição, e que só será continuada quando essa requisição feita for finalizada.

```jsx
const fs = require('fs')

const texto = fs.readFileSync('./arquivo.txt')
```

## Assíncrono

É uma forma de realizar funções paralelas, para isso passamos callbacks para a função para que x ação seja executada somente após a finalização da requisição, enquanto seguimos com outras ações da função.

```jsx
const fs = require('fs')

fs.readFile('./arquivo.txt', (err, dados) => {
  if (err) throw new Error(err)
  fs.writeFile('./outroarquivo.txt', dados, (err) => {
    if (err) throw new Error(err)
    outraFuncaoAssincrona((err, dados) => {
      const x = dados.split(',')
      const y = x.map((e) => e.toUpperCase())
      maisUmaFuncaoAssincrona(y, (err, resultado) => {
        // continua
      })
    })
  })
})
```

Entanto vemos acima um exemplo de callback hell, que é um encadeamento de callbacks para funções assíncronas, e para evitar essas situações usamos as promises.

## Promises

É um padrão de desenvolvimento que representa a conclusão de funções assíncronas, que se tornou nativa no JS após o ES6, substituindo os callbacks.

Com o uso das promises, o código acima ficaria mais organizado

```jsx
const fs = require('fs')
const { promisify } = require('util')
const readFilePromise = promisify(fs.readFile)
const writeFilePromise = promisify(fs.writeFile)

function outraFuncaoAssincrona (parametro) {
  return new Promise((resolve, reject) => {
    resolve(parametro.split(','))
  })
}

function maisUmaFuncaoAssincrona (parametro) {
  return new Promise((resolve, reject) => {
    // continua
  })
}

readFilePromise('./arquivo.txt')
  .then((err, dados) => {
    writeFilePromise('./outroarquivo.txt', dados)
    return dados
  })
  .then(outraFuncaoAssincrona)
  .then(maisUmaFuncaoAssincrona)
  .catch(console.error)
```

Com o uso das promises definimos ações futuras para funções que serão executadas no futuro para cada um de seus *Pending, Fulfilled, Rejected e Settled.*

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ea9078c6-a838-4e85-bcae-14d6d44e6b5d/Untitled.png)

O Encadeamento das promises por ser feito por meio do then e catch.

O ES9 trouxe o finally que será executado independente da promise ser resolvida ou rejeitada.

```jsx
const p = new Promise((resolve, reject) => {
  if (Math.random() > 0.5) resolve('yay')
  reject('no')
})

p.then(console.log)
.catch(console.error)
.finally(() => console.log('Eu sempre sou executado')
```

### Promise.all

É utilizado para executar uma série de promises e aguardar que todas tenham o seu retorno para então continuar a execução, usado pegar informações de várias apis que não são relacionadas. 

Recebendo um array de promises e executando todas elas, caso todas tenham sucesso o método all terá sucesso, caso uma tenha falha, o método retornará um erro.

```jsx
Promise.all([
  new Promise(resolve => setTimeout(resolve, 1500)),
  new Promise(resolve => setTimeout(resolve, 900)),
  new Promise(resolve => setTimeout(resolve, 2200))
])
.then(results => results.length.b.c)
.then(c => console.info(c))
.catch(err => console.error(err))
```

### Promise.allSettled

Chegou com o ES8, para executar um array de promises paralelas mas que retornasse o resultado de todas elas e não somente ou erro ou os sucessos, e sim ambos.

```jsx
const promises = [ fetch('index.html'), fetch('https://does-not-exist/') ];
const results = await Promise.allSettled(promises);
const successfulPromises = results.filter(p => p.status === 'fulfilled');

// retornando
[
  { status: 'resolved', value: 'valor da resolução' },
  { status: 'rejected', reason: 'mensagem de erro' }
]
```

### Promise.race

Recebe um array de promises e executa todos o mesmo tempo, a primeira destas que tiver retorno, será o retorno do método.

```jsx
const p1 = Promise.race([
  new Promise(resolve => setTimeout(resolve, 4000)),
  new Promise((resolve, reject) => setTimeout(reject, 8000))
])

const p2 = Promise.race([
  p1,
  new Promise(resolve => setTimeout(resolve, 6000)),
  new Promise(resolve => setTimeout(resolve, 10000)),
  new Promise((resolve, reject) => setTimeout(reject, 2000))
])

p2.then(result => console.log(result))
p2.catch(err => console.error(err))
```

## Observable

É uma técnica de compartilhamento de dados, podendo ser considerado uma evolução de uma promise.

Suas vantagens comparadas aos promises podem ser vistas abaixo:

| Observables | Promises |
| --- | --- |
| Emit multiple values over a period of time. | Emit a single value at a time. |
| Are lazy: they’re not executed until we subscribe to them using the subscribe() method. | Are not lazy: execute immediately after creation. |
| Have subscriptions that are cancellable using the unsubscribe() method, which stops the listener from receiving further values. | Are not cancellable. |
| Provide the map for forEach, filter, reduce, retry, and retryWhen operators. | Don’t provide any operations. |
| Deliver errors to the subscribers. | Push errors to the child promises. |

As observables tem 3 callbacks, complete, next e error.

```jsx
oneFunction = new Observable((observer) => {
    observer.next('1');
    observer.next('2');
		observer.error('ERRO!');
  });

this.oneFunction.subscribe();
```

Deve ser passado o observer como objeto para poder utilizar os callbacks do observable, para ser instanciado e executado, o observable precisa user o método subscribe.

## Documentações

[[Entendendo promises de uma vez por todas](https://medium.com/trainingcenter/entendendo-promises-de-uma-vez-por-todas-32442ec725c2)](https://medium.com/trainingcenter/entendendo-promises-de-uma-vez-por-todas-32442ec725c2)