# Sintaxe JSX

---

O React utiliza uma sintaxe chamada JSX (JavaScript XML) para definir a estrutura dos [componentes](Componentes%20no%20React). JSX é uma extensão de sintaxe JavaScript que lembra muito o formato do HTML. No entanto, há diferenças fundamentais que vale a pena destacar:

### Sintaxe de Tags

#### JSX

````jsx
const element = <h1>Hello, World!</h1>;
````

#### HTML

````html
<h1>Hello, World!</h1>
````

### Expressões JavaScript

#### JSX

Permite incorporar expressões JavaScript.

````jsx
const name = 'John';
const element = <h1>Hello, {name}!</h1>;
````

#### HTML

HTML não permite a execução direta de expressões JavaScript.

### Atributos em JSX

Utiliza a sintaxe de atributos do HTML.

````jsx
const element = <img src="path/to/image.jpg" alt="Description" />;
````

Atributos em JSX seguem uma convenção camelCase, por exemplo, `className` ao invés de `class` uma vez que esta é uma palavra reservado do JavaScript.

### Elementos Aninhados

#### JSX

Permite aninhar elementos como expressões dentro de chaves.

````jsx
const element = (
	<div>
		<h1>Hello!</h1>
		<p>Welcome to React.</p>
	</div>
);
````

#### HTML

Necessita de uma estrutura de tags mais explícita.

# Referências

---

* *Curso de React.Js e Next.Js (nível intermediário e avançado)*
