# mini_proj

**Identificação:**
Integrantes do grupo:
* Miguel Qualhato Dias Rocha
* Gabriel de Melo Araújo 
* Arthur Fellipe Oliveira Faria

**Instruções de compilação e execução:**

* Para executar programa utilize o compilador de C: **GCC**.
* Para compilar o código, digite no terminal: gcc "NOME_DO_ARQUIVO".c -o "NOME_DO_EXECUTÁVEL"

**Visão geral do sistema:**

Na função main, o fluxo começa exibindo a interface que mostra ao usuário 6 opções de modificação que ele pode fazer na string e, logo em seguida, pede para digitar essa string. Com a string escaneada, o programa pede ao usuário para digitar um número e escolher qual modificação ele quer fazer. Ao digitar o número, a função correspondente será chamada e fará as devidas modificações na string. Após uma modificação ser feita, o programa irá pedir outro número a ser digitado e, enquanto o usuário continuar digitando números correspondentes às modificações (1 a 6), o programa continuará rodando e modificando a string. Caso o usuário digite um número inválido (n < 1 ou n > 6), o programa mostrará a nova string descriptografada e encerrará.

**Decisões de implementação:**

Para realizar as operações, implementamos as seguintes lógicas em nossas funções:

* **inver_str:** Descobrimos o tamanho da string e, em seguida, usamos um laço for indo apenas até a metade da palavra, utilizando uma variável temporária temp para trocar as posições opostas.

* **desloc_let:** Para evitar que deslocamentos muito grandes quebrassem a tabela ASCII, usamos o operador de módulo (n % 26 para letras e n % 10 para números). Dividimos a lógica em blocos if/else para garantir que letras minúsculas, maiúsculas e números dessem a volta apenas em seus respectivos intervalos. Aliás, caracteres especiais são ignorados pelos if/else.

* **trocarParesImpares:** Utilizamos vetores auxiliares para evitar a sobrescrita de dados. Dividimos a lógica para tamanhos pares e ímpares: caso a string seja par, as posições se invertem perfeitamente. Caso seja ímpar, iteramos de forma a deixar o último caractere intacto na sua posição original.

* **inverterCaixa:** Optamos por fazer a manipulação direta na tabela ASCII. Se o caractere estiver entre 'A' e 'Z', somamos 32 para virar minúscula. Se estiver entre 'a' e 'z', subtraímos 32 para virar maiúscula.

* **rotaciona:** Para lidar com os sentidos da rotação (valores positivos e negativos), usamos aritmética modular. Para rotações à direita (positivas), a nova posição é (i + n) % tam. Para rotações à esquerda (negativas), adaptamos a fórmula para (i - n + tam) % tam para garantir que o índice nunca seja um número negativo na linguagem C. Usamos arrays auxiliares para mapear as novas posições antes de reescrever no ponteiro original.

* **trocasMetade:** Contamos o tamanho da string e usamos vetores auxiliares para a inversão. Se o tamanho for par, a troca das metades é direta. Se for ímpar, fizemos um tratamento especial avançando o ponteiro de gravação duas casas de uma vez (s+=2) quando chegamos ao centro, o que nos garante pular o caractere central e mantê-lo exatamente onde estava
