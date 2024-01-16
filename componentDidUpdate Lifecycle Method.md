# componentDidUpdate Lifecycle Method

---

O método `componentDidUpdate()` é um dos métodos do ciclo de vida em componentes React baseados em classes que é invocado automaticamente após uma atualização do componente. Ele fornece uma oportunidade para realizar ações específicas sempre que o componente é renderizado novamente, seja devido a uma atualização no estado (`setState()`) ou nas props.

### Sintaxe

````jsx
componentDidUpdate(prevProps, prevState) {
  // Lógica a ser executada após o componente ser atualizado
}
````

### Casos de uso

#### Atualização baseada em mudanças nas props

É comum usar o `componentDidUpdate()` para realizar operações específicas com base em alterações nas props.

````jsx
componentDidUpdate(prevProps) {
  if (this.props.usuario !== prevProps.usuario) {
	// Lógica para lidar com a mudança no usuário
  }
}
````

#### Atualização Baseada em Mudanças no Estado

Pode ser utilizado para reagir a mudanças específicas no estado do componente.

````jsx
componentDidUpdate(prevState) {
  if (this.state.ativo !== prevState.ativo) {
	// Lógica para lidar com a mudança no estado "ativo"
  }
}
````

#### Integração com bibliotecas externas

Se houver necessidade de atualizar ou sincronizar com bibliotecas externas após uma renderização, o `componentDidUpdate()` é apropriado.

````jsx
componentDidUpdate(prevProps) {
  if (this.props.dados !== prevProps.dados) {
	// Atualização de uma biblioteca de gráficos, por exemplo
	atualizarGrafico(this.props.dados);
  }
}
````

O `componentDidUpdate()` é importante para realizar operações específicas após uma atualização do componente. Ele fornece acesso às props e ao estado anteriores, permitindo que você compare e determine as mudanças que ocorreram. Essa capacidade é crucial para realizar atualizações condicionais e integrações com bibliotecas externas.

 > 
 > \[!warning\] Atenção
 > É necessário ter cuidado ao usar o `componentDidUpdate()` para evitar loops infinitos. Certifique-se de que as atualizações condicionais são adequadamente controladas para evitar chamadas recursivas infinitas.
 > 
 > ````jsx
 > componentDidUpdate(prevProps) {
 > 	if (this.props.valor !== prevProps.valor) {
 > 	// CUIDADO: Chamada de setState dentro do componentDidUpdate pode causar loop infinito
 > 		this.setState({ valor: this.props.valor });
 > 	}
 > }
 > ````

# Referências

---

* *Curso de React.Js e Next.Js (nível intermediário e avançado)*
