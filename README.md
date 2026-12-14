# mini_proj

**Identificação:**
Integrantes do grupo:
* Miguel Qualhato Dias Rocha
* Gabriel de Melo Araújo
* Arthur Fellipe Oliveira Faria

**Instruções de compilação e execução:**

* Para executar o programa, utilize o compilador de C **GCC**.
* O código-fonte está no arquivo `criptografia_alineginena.c`. Não use a extensão `.txt`: o compilador só reconhece arquivos `.c` como código em C.
* Para compilar, abra o terminal na pasta do arquivo e digite:

```
gcc -std=c89 -pedantic -Wall -Wextra criptografia_alineginena.c -o criptografia
```

  * `-std=c89 -pedantic` exige o padrão C89 (ANSI C), o mesmo usado nas atividades do curso.
  * `-Wall -Wextra` mostra avisos de código suspeito.
  * `-o criptografia` define o nome do executável gerado.

* Para executar:
  * Linux/macOS: `./criptografia`
  * Windows: `criptografia.exe`

**Visão geral do sistema:**

Na função main, o fluxo começa exibindo a interface que mostra ao usuário 6 opções de modificação que ele pode fazer na string e, logo em seguida, pede para digitar essa string (até 99.999 caracteres; se a linha for maior, o excedente é descartado). Com a string lida, o programa pede ao usuário para digitar um número e escolher qual modificação ele quer fazer. Ao digitar o número, a função correspondente será chamada e fará as devidas modificações na string. Após uma modificação ser feita, o programa irá pedir outro número a ser digitado e, enquanto o usuário continuar digitando números correspondentes às modificações (1 a 6), o programa continuará rodando e modificando a string. Digitar `0`, um número fora do intervalo de 1 a 6, ou algo que não seja um número encerra o programa, que mostra a string final.

**Decisões de implementação:**

Para realizar as operações, implementamos as seguintes lógicas em nossas funções:

* **inver_str:** Descobrimos o tamanho da string e, em seguida, usamos um laço for indo apenas até a metade da palavra, utilizando uma variável temporária temp para trocar as posições opostas.

* **desloc_let:** Para evitar que deslocamentos muito grandes quebrassem a tabela ASCII, usamos o operador de módulo (n % 26 para letras e n % 10 para números). Dividimos a lógica em blocos if/else para garantir que letras minúsculas, maiúsculas e números dessem a volta apenas em seus respectivos intervalos. Aliás, caracteres especiais são ignorados pelos if/else.

* **trocarParesImpares:** Percorremos a string de dois em dois caracteres (posições 0 e 1, 2 e 3, 4 e 5 e assim por diante) e trocamos cada par de posições vizinhas usando uma variável temporária. Se a string tiver tamanho ímpar, o último caractere não tem par e permanece na sua posição original.

* **inverterCaixa:** Optamos por fazer a manipulação direta na tabela ASCII. Se o caractere estiver entre 'A' e 'Z', somamos 32 para virar minúscula. Se estiver entre 'a' e 'z', subtraímos 32 para virar maiúscula.

* **rotaciona:** Para lidar com os sentidos da rotação (valores positivos e negativos), usamos aritmética modular. Primeiro reduzimos n ao intervalo de 0 a tam - 1 com n % tam (somando tam quando o resultado é negativo) e depois gravamos cada caractere da posição i na posição (i + n) % tam. Valores positivos giram para a direita e negativos para a esquerda. Como o tamanho da string varia, copiamos a mensagem para um vetor alocado com malloc, de tamanho tam + 1, e liberamos a memória ao final.

* **trocasMetade:** Contamos o tamanho da string e copiamos a mensagem para um vetor alocado com malloc. A segunda metade começa na posição tam - tam/2. Assim, se o tamanho for par, a segunda metade começa exatamente no meio. Se for ímpar, ela começa uma posição depois do meio, o que mantém o caractere central no lugar.
