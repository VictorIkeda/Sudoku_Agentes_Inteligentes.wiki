# Projeto 01 de Agentes Inteligentes

Projeto construído na linguagem Python🐍

Alunos: 
Mikael Talvany Antonio Mazzei  
Victor Ikeda

### Definição da Linguagem dos Estados válidos do jogo

tabuleiro = {posição(x,y,valor)}

Onde:
x e y representam coordenadas dentro das células do tabuleiro de Sudoku.
valor representa o número que se localiza naquela posição, com 0 indicando vazio.

Assim, um jogo de sudoku poderia ser representado da seguinte maneira:

		t1 = {posição(0,0,0), posição(0,1,0), posição(0,2,0), posição(0,3,0), posição(0,4,0), posição(0,5,0), posição(0,6,0), posição(0,7,0), posição(0,8,0), posição(1,0,0), posição(1,1,0), posição(1,2,0), posição(1,3,0), posição(1,4,0), posição(1,5,0), posição(1,6,0), posição(1,7,0), posição(1,8,0), posição(2,0,0), posição(2,1,0), posição(2,2,0), posição(2,3,0), posição(2,4,0), posição(2,5,0), posição(2,6,0), posição(2,7,0), posição(2,8,0), posição(3,0,0), posição(3,1,0), posição(3,2,0), posição(3,3,0), posição(3,4,0), posição(3,5,0), posição(3,6,0), posição(3,7,0), posição(3,8,0), posição(4,0,0), posição(4,1,0), posição(4,2,0), posição(4,3,0), posição(4,4,0), posição(4,5,0), posição(4,6,0), posição(4,7,0), posição(4,8,0), posição(5,0,0), posição(5,1,0), posição(5,2,0), posição(5,3,0), posição(5,4,0), posição(5,5,0), posição(5,6,0), posição(5,7,0), posição(5,8,0), posição(6,0,0), posição(6,1,0), posição(6,2,0), posição(6,3,0), posição(6,4,0), posição(6,5,0), posição(6,6,0), posição(6,7,0), posição(6,8,0), posição(7,0,0), posição(7,1,0), posição(7,2,0), posição(7,3,0), posição(7,4,0), posição(7,5,0), posição(7,6,0), posição(7,7,0), posição(7,8,0), posição(8,0,0), posição(8,1,0), posição(8,2,0), posição(8,3,0), posição(8,4,0), posição(8,5,0), posição(8,6,0), posição(8,7,0), posição(8,8,0)}

A seguir, encontram-se exemplos de alguns estados nesta representação:

### Estado Inicial:

		t1 = {posição(0,0,3), posição(0,1,4), posição(0,2,0), posição(0,3,0), posição(0,4,2), posição(0,5,6), posição(0,6,0), posição(0,7,8), posição(0,8,0), posição(1,0,0), posição(1,1,0), posição(1,2,1), posição(1,3,0), posição(1,4,7), posição(1,5,7), posição(1,6,0), posição(1,7,0), posição(1,8,0), posição(2,0,7), posição(2,1,2), posição(2,2,0), posição(2,3,8), posição(2,4,0), posição(2,5,0), posição(2,6,4), posição(2,7,3), posição(2,8,9), posição(3,0,4), posição(3,1,0), posição(3,2,9), posição(3,3,6), posição(3,4,0), posição(3,5,0), posição(3,6,3), posição(3,7,0), posição(3,8,2), posição(4,0,0), posição(4,1,0), posição(4,2,0), posição(4,3,0), posição(4,4,1), posição(4,5,9), posição(4,6,0), posição(4,7,7), posição(4,8,0), posição(5,0,1), posição(5,1,0), posição(5,2,0), posição(5,3,0), posição(5,4,0), posição(5,5,4), posição(5,6,9), posição(5,7,0), posição(5,8,0), posição(6,0,0), posição(6,1,0), posição(6,2,0), posição(6,3,5), posição(6,4,6), posição(6,5,8), posição(6,6,0), posição(6,7,0), posição(6,8,7), posição(7,0,0), posição(7,1,0), posição(7,2,0), posição(7,3,0), posição(7,4,0), posição(7,5,2), posição(7,6,0), posição(7,7,0), posição(7,8,5), posição(8,0,2), posição(8,1,5), posição(8,2,4), posição(8,3,0), posição(8,4,9), posição(8,5,7), posição(8,6,8), posição(8,7,6), posição(8,8,3)}

### Estado Intermediário:

		t1 = {posição(0,0,3), posição(0,1,4), *posição(0,2,5)*, *posição(0,3,9)*, posição(0,4,2), posição(0,5,6), posição(0,6,0), posição(0,7,8), posição(0,8,0), *posição(1,0,8)*, *posição(1,1,9)*, posição(1,2,1), posição(1,3,0), posição(1,4,7), posição(1,5,7), posição(1,6,0), posição(1,7,0), posição(1,8,0), posição(2,0,7), posição(2,1,2), posição(2,2,0), posição(2,3,8), posição(2,4,0), posição(2,5,0), posição(2,6,4), posição(2,7,3), posição(2,8,9), posição(3,0,4), posição(3,1,0), posição(3,2,9), posição(3,3,6), posição(3,4,0), posição(3,5,0), posição(3,6,3), posição(3,7,0), posição(3,8,2), posição(4,0,0), posição(4,1,0), posição(4,2,0), posição(4,3,0), posição(4,4,1), posição(4,5,9), posição(4,6,0), posição(4,7,7), posição(4,8,0), posição(5,0,1), posição(5,1,0), posição(5,2,0), posição(5,3,0), posição(5,4,0), posição(5,5,4), posição(5,6,9), posição(5,7,0), posição(5,8,0), posição(6,0,0), posição(6,1,0), posição(6,2,0), posição(6,3,5), posição(6,4,6), posição(6,5,8), *posição(6,6,2)*, posição(6,7,0), posição(6,8,7), posição(7,0,0), posição(7,1,0), posição(7,2,0), *posição(7,3,3)*, *posição(7,4,4)*, posição(7,5,2), posição(7,6,0), posição(7,7,0), posição(7,8,5), posição(8,0,2), posição(8,1,5), posição(8,2,4), *posição(8,3,1)*, posição(8,4,9), posição(8,5,7), posição(8,6,8), posição(8,7,6), posição(8,8,3)}

Os asteriscos indicam as diferenças entre o estado inicial e o intermediário.

### Estado Objetivo:

		t1 = {posição(0,0,3), posição(0,1,4), posição(0,2,5), posição(0,3,9), posição(0,4,2), posição(0,5,6), posição(0,6,7), posição(0,7,8), posição(0,8,1), posição(1,0,8), posição(1,1,9), posição(1,2,1), posição(1,3,4), posição(1,4,7), posição(1,5,3), posição(1,6,5), posição(1,7,2), posição(1,8,6), posição(2,0,7), posição(2,1,2), posição(2,2,6), posição(2,3,8), posição(2,4,5), posição(2,5,1), posição(2,6,4), posição(2,7,3), posição(2,8,9), posição(3,0,4), posição(3,1,7), posição(3,2,9), posição(3,3,6), posição(3,4,8), posição(3,5,5), posição(3,6,3), posição(3,7,1), posição(3,8,2), posição(4,0,5), posição(4,1,3), posição(4,2,8), posição(4,3,2), posição(4,4,1), posição(4,5,9), posição(4,6,6), posição(4,7,7), posição(4,8,4), posição(5,0,1), posição(5,1,6), posição(5,2,2), posição(5,3,7), posição(5,4,3), posição(5,5,4), posição(5,6,9), posição(5,7,5), posição(5,8,8), posição(6,0,9), posição(6,1,1), posição(6,2,3), posição(6,3,5), posição(6,4,6), posição(6,5,8), posição(6,6,2), posição(6,7,4), posição(6,8,7), posição(7,0,6), posição(7,1,8), posição(7,2,7), posição(7,3,3), posição(7,4,4), posição(7,5,2), posição(7,6,1), posição(7,7,9), posição(7,8,5), posição(8,0,2), posição(8,1,5), posição(8,2,4), posição(8,3,1), posição(8,4,9), posição(8,5,7), posição(8,6,8), posição(8,7,6), posição(8,8,3)}

## Representação visual dos Estados

### Estado Inicial:

![](https://media.discordapp.net/attachments/747594814328930394/837229117606854696/unknown.png)

### Estado Intermediário: 

![](https://media.discordapp.net/attachments/747594814328930394/837229330047303690/unknown.png)

### Estado Objetivo:

![](https://media.discordapp.net/attachments/747594814328930394/837229524198228018/unknown.png)

## Subconjunto de Espaço de Estados:

### Linguagem para Representação de Ações:

preencher - A única e principal ação do jogo, que se trata de preencher uma coordenada(x,y) com um valor de 1 a 9.  Caso todas as coordenadas sejam preenchidas e estejam com o valor correto, o programa é finalizado.

preencher(x,y,valor), onde:  
x -> equivale à linha, indo de 0 a 8.  
y -> equivale à coluna, indo de 0 a 8.  
valor -> o valor que ocupará aquela coordenada, indo de 1 a 9.  

## Grafo representando espaço de estados:

![](https://media.discordapp.net/attachments/747594814328930394/837230459334557766/grafo1.png?width=746&height=521)

## Grafo representando espaço de estados a partir de um objetivo:

![](https://media.discordapp.net/attachments/747594814328930394/837230760795832370/grafo2.png?width=696&height=520)

Nota: Utilizar o GitHub em modo claro para ver os grafos corretamente.