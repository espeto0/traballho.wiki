 ## Especificação de Requisitos para um Jogo Caterpillar 
25.10.2024

CURSO TÉCNICO DE INFORMÁTICA

Controle de Mudança e versão

|versão|Data|Mudança|Responsavel|
|------|----|-------|-----------|
|01|25/10/2024|Debater o Controle de Mudança e versão|Analista|
|02|01/11/2024|Construção do código|Front-end e Back-end|
|03|22/11/2024|Debater Mecânica do jogo|Back-end - 1,Back-end - 2|

Funções dos Componentes
|nome|funções|email|
|----|-------|-----|
|Sansão|Front-end|caang.2023119minf0009@aluno.ifpi.edu.br|
|Ailton|Back-end|caang.2023119minf0019@aluno.ifpi.edu.br|
|Alefi|Documentação|caang.2023119minf0010@aluno.ifpi.edu.br|
|Fabiola|Analista|caang.2023119minf0018@aluno.ifpi.edu.br|

**1. Visão Geral**

_O jogo da Caterpillar é um clássico arcade no qual o jogador controla uma lagarta que cresce ao comer maçã. O objetivo é alcançar a maior pontuação possível, evitando que a lagarta se choque com ela mesma ou com as bordas da tela._

**2. Situação Atual**

* _Cenário atual: Descrever a situação atual do mercado de jogos mobile, tendências, jogos similares e suas características._
* _Necessidades do usuário: Identificar as necessidades e expectativas dos jogadores em relação a este tipo de jogo._
* _Gargalos e oportunidades: Analisar os pontos fortes e fracos dos jogos existentes e identificar oportunidades para inovar._

**3. Situação Proposta**

* _Visão do sistema: Descrever a visão de futuro para o jogo, incluindo suas características principais e benefícios para o usuário._
* _Objetivos: Definir os objetivos específicos a serem alcançados com o desenvolvimento do jogo**_.
* _Escopo: Detalhar as funcionalidades que serão implementadas no jogo.**_

**4. Premissas**
* _Assunções: Listar as suposições sobre as quais o projeto se baseia, como a disponibilidade de recursos, a tecnologia a ser utilizada e o comportamento do usuário._

**5. Funcionalidades**

* **Tela de Jogo:**

> * _Campo de jogo bidimensional dividido em células._

 > * _Representação visual clara da lagarta, das maçãs e das bordas.__

> * _Exibição da pontuação atual.__

* **Mecânica de Jogo:**
 
> * _Movimento da lagarta controlado pelas teclas direcionais_

> * _Aumento do tamanho da lagarta ao comer as maçãs._

> * _Geração aleatória de maçã após serem consumidas._

> * _Fim do jogo ao colidir com o próprio corpo ou com as bordas_

> _Tela de game over com a pontuação final._

* **Modos de Jogo:**

> * _Modo clássico: Jogo padrão com bordas fixas._

> * _Níveis: Diferentes níveis de dificuldade com velocidades de jogo e tamanhos de campo variáveis._

* **Configurações:**

> * _Seleção do tipo de controle (teclas)._

* **Sons e Efeitos Visuais**

> * _Sons para os movimentos da lagarta, consumo das maçãs e fim do jogo._

> * _Efeitos visuais para a colisão e o crescimento da lagarta._

**6. Requisitos Não Funcionais** 

* _Plataformas: Web (browser), dispositivos móveis (Android, iOS)._

* _Desempenho: Jogo fluido e responsivo, sem atrasos_.

* * _Usabilidade: Interface intuitiva e fácil de aprender._

* _Acessibilidade: Opções de acessibilidade para jogadores com necessidades especiais (ex: daltonismo, deficiência auditiva)._

**7. Requisitos de Design**

* _Interface Gráfica: Design clean e minimalista, com cores vibrantes e contrastantes._

* _Experiência do Usuário: Jogo divertido e desafiador, com curva de aprendizado gradual._

**8. Requisitos Técnicos**

* _Linguagens de Programação: JavaScript, HTML5, CSS3._

* _Framework: Utilizar um framework de desenvolvimento de jogos como Phaser e  PixiJS._

* _Banco de Dados: Não é necessário para este jogo simples._

* _Servidor: Não é necessário para a versão single-player._

**9. Diagrama de Casos de Uso e classes**

* _Casos de uso_

![caso de uso](https://github.com/user-attachments/assets/5041c965-d8f6-40ac-bfb7-7949c5783b5e)


* _Diagrama de classes_

![Dclasses](https://github.com/user-attachments/assets/954c4c5f-499c-42fb-9c42-ae11037e6f6e)


**10. Critérios de Aceitação**

* _O jogador consegue iniciar e finalizar o jogo com sucesso._

* _A lagarta se move de acordo com as entradas do jogador._

* * _As maçãs aparecem aleatoriamente no campo de jogo._

* _A lagarta cresce ao comer maçã._

* _O jogo termina quando a lagarta colide com ela mesma ou com as bordas._

* _A pontuação é calculada corretamente._

* _O jogo funciona em diferentes dispositivos e navegadores._






