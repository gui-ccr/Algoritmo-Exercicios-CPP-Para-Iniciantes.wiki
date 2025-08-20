# 📖 Conceitos: Funções

À medida que nossos programas crescem, colocar todo o código dentro da função `main()` se torna confuso e insustentável. Se precisarmos repetir uma mesma lógica em vários lugares, teríamos que copiar e colar o mesmo trecho de código várias vezes.

As **funções** são a solução para isso. Pense em uma função como uma **"receita"** ou uma **"ferramenta"** que você cria para executar uma tarefa específica. Uma vez criada, você pode "chamar" ou "usar" essa ferramenta quantas vezes quiser, de qualquer lugar do seu programa.

### Por que usar Funções?

* **Organização:** Elas quebram um problema grande em partes menores e mais fáceis de entender.
* **Reutilização:** Você escreve a lógica uma vez e a usa em múltiplos lugares. Se precisar corrigir um bug, você corrige em um só lugar.
* **Legibilidade:** Um código bem dividido em funções é muito mais fácil de ler e dar manutenção.

---

## A Anatomia de uma Função

Uma função em C++ tem uma estrutura bem definida:

```cpp
//     1         2         3
tipoDeRetorno nomeDaFuncao(parâmetros) {
    // Corpo da função:
    // Onde a lógica acontece.
    
    return valor; // 4. Opcional, dependendo do tipo de retorno.
}
```

1.  **`tipoDeRetorno`**: O tipo de dado que a função vai "devolver" como resultado. Se a função não retorna nada, usamos a palavra-chave `void`.
2.  **`nomeDaFuncao`**: O nome que você dá à sua função. Deve ser descritivo (ex: `calcularMedia`, `imprimirMenu`).
3.  **`parâmetros`**: Os "ingredientes" que a função precisa para trabalhar. São variáveis que recebem valores quando a função é chamada.
4.  **`return`**: A palavra-chave que envia o resultado da função de volta para quem a chamou.

---

### Exemplo 1: Uma Função Simples (sem retorno e sem parâmetros)

Esta função apenas executa uma tarefa: imprimir uma saudação. Como ela não retorna nenhum valor, seu tipo é `void`.

```cpp
#include <iostream>

// --- Definição da Função ---
void exibirSaudacao() {
    std::cout << "------------------------" << std::endl;
    std.cout << "Bem-vindo ao programa!" << std::endl;
    std::cout << "------------------------" << std::endl;
}

int main() {
    // --- Chamando a Função ---
    exibirSaudacao(); // O código dentro da função é executado aqui.

    // ... resto do programa ...
    
    // Podemos chamar de novo!
    exibirSaudacao();

    return 0;
}
```

### Exemplo 2: Função com Parâmetros e Retorno

Esta função recebe dois números inteiros como "ingredientes" (`a` e `b`), soma-os e "devolve" o resultado, que também é um inteiro (`int`).

```cpp
#include <iostream>

// --- Definição da Função ---
// Recebe dois inteiros e retorna um inteiro.
int somar(int a, int b) {
    int resultado = a + b;
    return resultado; // Devolve o valor da variável 'resultado'.
}

int main() {
    // --- Chamando a Função e Guardando o Retorno ---
    int somaTotal = somar(5, 3); // O valor retornado por somar() será 8 e será guardado em 'somaTotal'.

    std::cout << "O resultado da soma é: " << somaTotal << std::endl; // Vai imprimir 8

    // Podemos chamar com outras variáveis
    int num1 = 10;
    int num2 = 20;
    std::cout << "Outra soma: " << somar(num1, num2) << std::endl; // Vai imprimir 30
    
    return 0;
}
```

### Importante: Declaração vs. Definição (Protótipos)

Em C++, você precisa **declarar** uma função antes de poder usá-la. É por isso que, nos exemplos acima, as funções foram escritas **antes** da `main()`.

Se você escrever uma função *depois* da `main()` e tentar chamá-la, o compilador dará um erro. Para resolver isso, você pode usar um **protótipo de função**, que é apenas a "assinatura" da função no início do arquivo:

```cpp
#include <iostream>

// Protótipo da função. Avisa ao compilador que ela existe.
int somar(int a, int b); 

int main() {
    // Agora podemos chamar a função, mesmo que ela esteja definida lá embaixo.
    std::cout << somar(10, 5) << std::endl;
    return 0;
}

// Definição completa da função.
int somar(int a, int b) {
    return a + b;
}
```

---

Agora que você sabe como organizar seu código em blocos reutilizáveis, está pronto para praticar!

* **[➡️ Acessar os Exercícios Práticos](https://github.com/gui-ccr/Exercicios-Resolvidos-CPP--Para-Iniciantes/tree/main/funcao)**
* **[Próximo Tópico: Arrays e Vetores](https://github.com/gui-ccr/Exercicios-Resolvidos-CPP--Para-Iniciantes/wiki/Conceitos:-Arrays-e-Vetores)**