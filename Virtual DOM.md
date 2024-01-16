# Virtual DOM

---

O Virtual DOM (DOM Virtual) é uma abstração crucial no React que otimiza a manipulação do DOM (Document Object Model). Ele atua como uma representação virtual da estrutura do DOM e é utilizado para melhorar a eficiência das operações de atualização.

### Funcionamento do Virtual DOM

#### Renderização virtual

Quando um componente React é renderizado, o Virtual DOM cria uma representação em árvore dos elementos da interface do usuário na memória. Essa árvore é conhecida como Virtual DOM.

#### Comparação diferencial

Após uma atualização, o React gera um novo Virtual DOM com base nas mudanças propostas pelo `setState`. Em vez de atualizar diretamente o DOM, o React compara o novo Virtual DOM com o anterior, identificando as diferenças (diffing) entre eles.

#### Mínimas modificações na DOM

O React determina a menor quantidade possível de modificações no DOM real para refletir as mudanças no Virtual DOM. Isso resulta em operações mais eficientes, evitando atualizações desnecessárias.

#### Reconciliação e Atualização

A partir das diferenças identificadas, o React realiza a reconciliação para atualizar apenas os elementos afetados no DOM real. Essa abordagem contribui para um desempenho otimizado e uma experiência do usuário mais responsiva.

# Referências

---

* *Curso de React.Js e Next.Js (nível intermediário e avançado)*
