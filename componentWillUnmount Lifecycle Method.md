# componentWillUnmount Lifecycle Method

---

O método `componentWillUnmount()` é um dos últimos métodos do ciclo de vida em componentes React baseados em classes. Ele é invocado automaticamente antes que o componente seja removido do DOM, fornecendo uma oportunidade para realizar limpezas e liberações de recursos.

### Sintaxe

````jsx
componentWillUnmount() {
  // Lógica a ser executada antes da remoção do componente
}
````

### Casos de uso

#### Liberação de recursos

É comum utilizar o `componentWillUnmount()` para liberar recursos, como cancelar solicitações de rede, fechar conexões ou interromper temporizadores.

````jsx
componentWillUnmount() {
  // Liberação de recursos, como cancelar uma solicitação de rede
  cancelarSolicitacao(this.requestID);
}
````

#### Limpeza de Event Listeners

Se o componente registrou event listeners durante sua vida útil, o `componentWillUnmount()` é o momento adequado para removê-los.

````jsx
componentDidMount() {
  window.addEventListener('resize', this.handleResize);
}

componentWillUnmount() {
  window.removeEventListener('resize', this.handleResize);
}
````

### Resolvendo o problema de recursividade do [componentDidUpdate](componentDidUpdate%20Lifecycle%20Method)

O `componentWillUnmount()` é frequentemente utilizado para resolver problemas de recursividade que podem ocorrer quando se utiliza o método `componentDidUpdate()` em determinados cenários. Se uma atualização do componente pode levar a uma chamada recursiva do próprio `componentDidUpdate()`, é possível usar o `componentWillUnmount()` para cancelar ou limpar a operação que poderia causar a recursividade.

````jsx
componentDidUpdate(prevProps) {
  if (this.props.valor !== prevProps.valor) {
    // CUIDADO: Chamada de setState dentro do componentDidUpdate pode causar loop infinito
    this.setState({ valor: this.props.valor });
  }
}

componentWillUnmount() {
  // Garante que a operação potencialmente recursiva é cancelada antes da remoção do componente
  cancelarOperacaoPotencialmenteRecursiva();
}
````

Neste exemplo, `cancelarOperacaoPotencialmenteRecursiva()` seria uma função que interrompe a operação que poderia causar a recursividade, garantindo que ela seja cancelada antes da remoção do componente.

O `componentWillUnmount()` é crucial para garantir a limpeza adequada de recursos e prevenir vazamentos de memória no ciclo de vida do componente. Ele oferece uma oportunidade de desfazer qualquer trabalho realizado durante a montagem e a vida útil do componente.

 > 
 > \[!warning\] Atenção
 > Embora o `componentWillUnmount()` seja uma ferramenta valiosa, o seu uso excessivo ou inadequado pode levar a problemas de desempenho, especialmente se a lógica dentro dele for intensiva. É importante realizar apenas as ações essenciais para liberar recursos e evitar operações demoradas.

# Referências

---

* *Curso de React.Js e Next.Js (nível intermediário e avançado)*
