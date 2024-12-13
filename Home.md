##  Relatório sobre o Código: Jogo (Snake Game)

### Funções dos Componentes

|Nome    | Funções   |
|----    | -------   |
|Sansão  | Front-end |
|Ailton  | Back-end  |
|Alefi   | Back-end 2|
|Fabiola | Analista  |

### Controle e Mudança

|Versão|  Data    |Mudança                  |Responsável               |
|------|----      |-------                  |-----------               |
|0.1   |25/10/2024|Debater o que será o jogo| Analista                 |
|0.2   |01/11/2024|Construção do código     | Front-end e Back-end     |
|0.3   |22/11/2024|Debater Mecânica do jogo | Back-end - 1,Back-end - 2|

##  Estrutura do Código
###  1. Elementos HTML :
  > * Pontuação: A pontuação é armazenada no elemento **score**, que é incrementado sempre que a cobra come um alimento.

>   * Tela de Menu: A tela de menu (elemento .**menu-screen**) aparece quando o jogo termina, mostrando a pontuação final e oferecendo a opção de reiniciar o 
>     jogo.

>   * Áudio: Um arquivo de áudio é carregado e tocado sempre que a cobra come um alimento

### 2. Funções Principais:

* ### Funções de Desenho:
> * `drawFood()`: Desenha o alimento no canvas com uma cor aleatória e um efeito de sombra.
> * `drawSnake()`: Desenha a cobrinha no canvas, com a cauda sendo diferenciada da cabeça (último segmento da cobra) por uma cor diferente.
> * `drawGrid()`: Desenha uma grade no fundo do canvas, ajudando o jogador a visualizar melhor as coordenadas.

* ### Funções de Lógica de Jogo:
> * `moveSnake()`: Move a cobra na direção atual. A direção é determinada pelas teclas de seta pressionadas pelo jogador.
> * `chackEat()`: Verifica se a cabeça da cobra colidiu com o alimento. Se sim, a pontuação é aumentada e a cobra cresce, além de reposicionar o alimento em uma posição aleatória.
> * `checkCollision()`: Verifica se houve uma colisão da cobra com as paredes ou com seu próprio corpo, o que termina o jogo.

* ### Função de Game Over:
> * `gameOver()`: Exibe a tela de menu e a pontuação final quando ocorre uma colisão ou o jogador sai dos limites.


### 3. Controles do Jogo:
> * O jogador controla a cobra usando as setas do teclado (**ArrowRight, ArrowLeft, ArrowDown, ArrowUp**), mas a cobra não pode se mover na direção oposta à sua trajetória atual.
> * Quando o jogo termina, o jogador pode clicar no botão "Play" para reiniciar o jogo


### 4. Funções Auxiliares:

> * `randomNumber(min, max)`: Gera um número aleatório entre os valores min e max.
> * `randomPosition()`: Gera uma posição aleatória válida dentro do grid para o alimento.
> * `randomColor()`: Gera uma cor aleatória para o alimento.

### Detalhes Técnicos
### 1. Estrutura da Cobra:
> * A cobra é representada por um array **snake**, onde cada elemento do array é um objeto contendo as propriedades  **x** e **y** , representando as coordenadas do segmento da cobra.
> * A cabeça da cobra é o último elemento do array, e a cauda é o primeiro.
### 2. Controle de Direção:

> * A direção inicial é indefinida, e as setas do teclado alteram a direção da cobra. A cobra não pode se mover para a direção oposta imediatamente (não pode ir da direita para a esquerda ou de cima para baixo e vice-versa).
### 3. Detecção de Colisão:
> * Colisão com as paredes: Se a cabeça da cobra ultrapassar os limites do canvas, o jogo termina.
> * Colisão com o próprio corpo: Se a cabeça da cobra colidir com qualquer segmento do seu corpo, o jogo também termina.
### 4. Comportamento de Alimentação:
> * Quando a cobra come o alimento (quando as coordenadas da cabeça da cobra coincidem com as do alimento), a cobra cresce, a pontuação é incrementada, e o alimento é reposicionado em uma nova posição aleatória.
> * O alimento nunca pode aparecer na mesma posição que a cobra.


