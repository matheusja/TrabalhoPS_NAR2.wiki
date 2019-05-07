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

### Mnemônicos

### Modo de Endereçamento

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
* NES  - 18 - 00010010
* BES  - 19 - 00010011
* ZAR  - 0  - 00000000