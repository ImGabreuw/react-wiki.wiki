# React não precisa estar na página toda

---

Em React, a manipulação da função `ReactDOM.render()` desempenha um papel crucial na renderização e exibição de componentes na interface do usuário. Essa função é responsável por injetar a estrutura do componente React no DOM (Modelo de Objeto do Documento) e, consequentemente, afeta diretamente o conteúdo do arquivo `index.html`.

Processo de renderização no `index.html`:

### 1. Identificação do Ponto de Inserção

Ao manipular a função `ReactDOM.render()`, é necessário especificar o ponto no arquivo `index.html` onde o componente React será inserido. Isso é feito através do atributo `id` ou outras seleções de elementos.

Exemplo no `index.html`:

````html
<div id="root"></div>
````

### 2. Associação do Componente ao DOM

A função `ReactDOM.render()` é então utilizada no arquivo JavaScript que contém o componente React. O componente é associado ao elemento do DOM especificado anteriormente.

Exemplo no JavaScript:

````jsx
const element = <App />;
const container = document.getElementById('root');
ReactDOM.render(element, container);
````

### 3. Impacto na Página `index.html`

Após a execução bem-sucedida da função `ReactDOM.render()`, a estrutura do componente React é injetada no ponto de inserção especificado no `index.html`. O React gerencia automaticamente as atualizações e re-renderizações, garantindo que o DOM reflita o estado atual do aplicativo.

 > 
 > \[!NOTE\] Nota
 > Lembrando o desenvolvedor é livre para alterar a relação  entre o ponto de inserção (para um `div` com `minha-div` como nome da classe) e a associação do componente ao DOM (de `document.getElementById('root');` para `document.querySelector('.minha-div');`). Isso não afeta o resultado esperado, desde que seja mantido a correspondência desta relação.

# Referências

---

* *Curso de React.Js e Next.Js (nível intermediário e avançado)*
