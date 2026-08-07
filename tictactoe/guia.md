---
# Desenvolvimento de um Jogo da Velha com React: Passo a Passo
## 1. Componente Inicial
O ponto de partida é criar um componente para que haja um primeiro quadrado do tabuleiro, que servirá de base para formar a grid com os próximos.

```
export default function Square() {
  return <button className="square">X</button>;
}
```
*   **`export default`**: Define esta função como a principal do arquivo, permitindo que outros arquivos a utilizem.
*   **`function Square()`**: Define um componente React. Por convenção, nomes de componentes começam com letra maiúscula.
*   **`return <button...>`**: O comando `return` indica o que deve ser exibido na tela. O código dentro dele é **JSX**, uma mistura de JavaScript e HTML.
*   **`className="square"`**: É uma **prop** (propriedade) que define a classe CSS para estilização.

### 2. Construindo o Tabuleiro 
Para formar o tabuleiro, precisamos de nove quadrados organizados em uma grid.

```javascript
export default function Board() {
  return (
    <>
      <div className="board-row">
        <Square />
        <Square />
        <Square />
      </div>
      {/* Repete-se para as outras linhas */}
    </>
  );
}
```
*   **`<> </>` (Fragments)**: Componentes React devem retornar um único elemento. Os Fragments permitem agrupar múltiplos elementos adjacentes (como as `div` de cada linha) sem adicionar nós extras ao DOM.
*   **`<Square />`**: Renderiza o componente que criamos anteriormente, permitindo o reuso de código.

### 3. Passando os Valores Através de Propriedades
Para que cada quadrado exiba um valor diferente, usa-se **propriedades**.

```javascript
function Square({ value }) {
  return <button className="square">{value}</button>;
}
```
*   **`{ value }`**: Indica que o componente aceita uma propriedade chamada `value`.
*   **`{value}` (dentro do JSX)**: As chaves permitem "escapar" para o JavaScript dentro do JSX para exibir o conteúdo da variável.

### 4. Adicionando Interatividade com State
Usamos o **Estado (State)** para que o componente "lembre" se foi clicado.

```javascript
import { useState } from 'react';

function Square() {
  const [value, setValue] = useState(null);

  function handleClick() {
    setValue('X');
  }

  return (
    <button className="square" onClick={handleClick}>
      {value}
    </button>
  );
}
```
*   **`useState(null)`**: Um **Hook** que cria uma variável de estado (`value`) iniciada como `null` e uma função para atualizá-la (`setValue`).
*   **`onClick={handleClick}`**: Um "escutador de eventos" que executa a função `handleClick` quando o botão é pressionado.
*   **`setValue('X')`**: Atualiza o estado. Quando o estado muda, o React re-renderiza o componente automaticamente para mostrar o novo valor.

### 5. Elevando o Estado (Lifting State Up)
Para determinar um vencedor, o componente pai (`Board`) deve gerenciar o estado de todos os nove quadrados.

```javascript
function Board() {
  const [squares, setSquares] = useState(Array(9).fill(null));

  function handleClick(i) {
    const nextSquares = squares.slice();
    nextSquares[i] = "X";
    setSquares(nextSquares);
  }

  return (
    <Square value={squares} onSquareClick={() => handleClick(0)} />
  );
}
```
*   **`Array(9).fill(null)`**: Cria um array com nove posições vazias para representar o tabuleiro.
*   **`squares.slice()`**: Cria uma cópia do array original. Isso mantém a **imutabilidade**, facilitando a implementação de recursos como o histórico de jogadas e otimização de performance.
*   **`onSquareClick={() => handleClick(0)}`**: Passa uma função como prop para o filho. O uso da **arrow function** `() =>` é essencial para evitar que a função seja chamada imediatamente durante a renderização, o que causaria um loop infinito.

### 6. Alternando Turnos e Definindo o Vencedor
Adicionamos lógica para alternar entre 'X' e 'O' e verificar se alguém venceu.

```javascript
function handleClick(i) {
  if (squares[i] || calculateWinner(squares)) return; // Retorno antecipado

  const nextSquares = squares.slice();
  nextSquares[i] = xIsNext ? "X" : "O";
  setSquares(nextSquares);
  setXIsNext(!xIsNext);
}
```
*   **`if (squares[i] || ...)`**: Evita que um quadrado já preenchido seja sobrescrito ou que jogadas continuem após um vencedor ser definido.
*   **`xIsNext ? "X" : "O"`**: Um operador ternário que decide qual símbolo colocar com base no booleano `xIsNext`.
*   **`setXIsNext(!xIsNext)`**: Inverte o valor booleano para a próxima rodada.

### 7. Implementação do Histórico de Jogadas
Para o histórico, o estado é elevado uma última vez para um componente `Game`.

```javascript
export default function Game() {
  const [history, setHistory] = useState([Array(9).fill(null)]);
  const [currentMove, setCurrentMove] = useState(0);
  const currentSquares = history[currentMove];

  const moves = history.map((squares, move) => {
    let description = move > 0 ? 'Go to move #' + move : 'Go to game start';
    return (
      <li key={move}>
        <button onClick={() => jumpTo(move)}>{description}</button>
      </li>
    );
  });
}
```
*   **`history`**: Um array de arrays que armazena todos os estados anteriores do tabuleiro.
*   **`history.map(...)`**: Transforma os dados do histórico em elementos de lista React (`<li>`) com botões.
*   **`key={move}`**: Uma propriedade especial necessária ao renderizar listas. As **chaves (keys)** ajudam o React a identificar quais itens mudaram, foram adicionados ou removidos, garantindo que o estado seja mantido corretamente entre re-renderizações.
*   **`jumpTo(move)`**: Atualiza o `currentMove`, permitindo que o tabuleiro exiba uma jogada passada.
