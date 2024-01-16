# Explorando React.lazy

---

O `React.lazy` é uma função que permite carregar componentes React de forma dinâmica, ou seja, sob demanda. Essa funcionalidade é especialmente valiosa em aplicações grandes, onde carregar todos os componentes de uma vez pode levar a tempos de carregamento significativos. O `React.lazy` torna possível importar um componente apenas quando ele é necessário, melhorando a eficiência do carregamento inicial da página.

````jsx
const MyComponent = React.lazy(() => import('./MyComponent'));
````

Neste exemplo, `MyComponent` será carregado dinamicamente apenas quando for renderizado no componente pai. Isso é especialmente útil para componentes que não são essenciais para a renderização inicial da página.

# Referências

---

* *Curso de React.Js e Next.Js (nível intermediário e avançado)*
