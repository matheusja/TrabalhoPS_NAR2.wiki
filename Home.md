# NAR2
A máquina NAR2 é uma arquitetura hipotética criada pelo professor Nedeljko Parezanović da Universidade de Belgrado.
## Especificações da máquina
### Estrutura da instrução
A máquina NAR2 utiliza palavras de 32 bits, que também é o tamanho da instrução. Ela contém:
* 8 bits de opcode(a máquina define somente os mnemônicos, não os opcodes)
* 4 bits descrevendo qual dos registradores de índice será usado
* 4 bits com flags que descrevem o modo de acesso
* 16 bits que servem como parâmetros

### Registradores

Existem 3 tipos de registradores na máquina:
* O Program Counter(o PC, ou, em sérvio BN)
* Um registrador Acumulador
* 16 registradores índice(X0, X1, ... X15

### Mnemônicos
* MUA - Carrega algo da memória para o acumulador
* AUM - Carrega o dado do acumulador para algum endereço de memória
* PIR - Carrega um valor ao registrador índice
* SABF - Soma um valor ao acumulador 
* ODUF - Subtraí um valor do acumulador
* MNOF - Multiplica um valor pelo acumulador
* DELF - Divide o acumulador pelo parâmetro
* PZAF - Inverte o sinal do acumulador
* SAB - Soma um valor ao acumulador(ponto flutuante) (Não implementado)
* ODU - Subtraí um valor do acumulador(ponto flutuante) (Não implementado)
* MNO - Multiplica um valor ao acumulador(ponto flutuante) (Não implementado)
* DEL - Divide o acumulador por um valor(ponto flutuante) (Não implementado)
* PZA - Inverte o sinal do acumulador(ponto flutuante) (Não implementado)
* KON - E bit a bit, operar o acumulador com um valor
* DIS - OU bit bit, operar o acumulador com um valor
* NEG - NÃO bit a bit, operar o acumulador com um valor
* POL - deslocar para a esquerda
* POD - deslocar para a direita
* NES - Desvia se o acumulador for negativo
* BES - Desvio incondicional
* NUS - Desvia se o acumulador for nulo
* ZAR - Interrompe a execução
### Modo de Endereçamento
Há 4 bits, independentes entre si, por padrão, se a instrução requer um dado, ele acessa a posição da memória definido pelo 16 bits finais da instrução, enquanto que, se a instrução for um desvio, ela irá utilizar diretamente os 16 bits finais. As flags são:
* A primeira flag("P") determina se o valor no registrador índice "K"(determinado pelos bits 20 a 23 da instrução) será somado ao valor aos 16 bits finais; 
* A segunda flag("R") determina se o valor no registrador contador de instruções("PC", ou, em sérvio, "BN") será somado aos 16 bits finais; É possível que seja somado os 16 bits finais, o valor no contador de instruções e o valor de um registrador índice ao mesmo tempo.
* A terceira flag("I") determina se será feito endereçamento indireto multinível ou não.(Não implementado)
* A quarta flag("N") indica se será usado o diretamente o valor ou se será usado o valor nessa posição de memória. Não tem efeito se a instrução é um desvio.
## Especificações da máquina virtual implementada

### opcodes das instruções

* MUA  - 1  - 00000001
* AUM  - 2  - 00000010
* PIR  - 3  - 00000011
* SABF - 4  - 00000100
* ODUF - 5  - 00000101
* MNOF - 6  - 00000110
* DELF - 7  - 00000111
* PZAF - 8  - 00001000
* SAB  - 9  - 00001001
* ODU  - 10 - 00001010
* MNO  - 11 - 00001011
* DEL  - 12 - 00001100
* PZA  - 13 - 00001101
* KON  - 14 - 00001110
* DIS  - 15 - 00001111
* NEG  - 16 - 00010000
* POL  - 17 - 00010001
* POD  - 18 - 00010010
* NES  - 19 - 00010011
* BES  - 20 - 00010100
* NUS  - 21 - 00010101 
* ZAR  - 0  - 00000000