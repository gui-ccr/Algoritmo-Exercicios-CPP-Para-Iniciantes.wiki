# 📖 Conceitos: Estruturas de Repetição (Loops)

Imagine que você precise imprimir na tela os números de 1 a 100. Você poderia escrever `std::cout` cem vezes, mas isso não seria nada eficiente. É para isso que existem as estruturas de repetição, também conhecidas como **loops**.

Elas permitem que um bloco de código seja executado múltiplas vezes, seja um número fixo de vezes ou **enquanto (while)** uma condição for verdadeira.

## O Loop `for`

O loop `for` é ideal quando você sabe **exatamente quantas vezes** quer que um bloco de código se repita. Sua estrutura é um pouco mais complexa, mas muito poderosa, pois agrupa três partes em uma única linha:

1.  **Inicialização:** Uma variável de controle é criada (geralmente `int i = 0;`). É executada apenas uma vez, no início.
2.  **Condição:** O loop continuará executando **enquanto** esta condição for verdadeira (ex: `i < 10;`).
3.  **Incremento/Decremento:** O que acontece com a variável de controle ao final de cada repetição (ex: `i++`).

```cpp
for (inicialização; condição; incremento) {
    // Bloco de código a ser repetido.
}
```

**Exemplo Prático:** Imprimir os números de 1 a 5.
```cpp
#include <iostream>

int main() {
    // 1. Inicializa i com 1.
    // 2. Enquanto i for menor ou igual a 5, executa o bloco.
    // 3. Ao final de cada execução, incrementa i.
    for (int i = 1; i <= 5; i++) {
        std::cout << "O número é: " << i << std::endl;
    }

    return 0;
}
```

## O Loop `while`

O loop `while` (enquanto) é mais simples. Ele executa um bloco de código repetidamente **enquanto uma condição for verdadeira**. É perfeito para situações onde você não sabe de antemão quantas repetições serão necessárias.

```cpp
while (condição) {
    // Bloco de código a ser repetido.
    // IMPORTANTE: Algo aqui dentro deve, eventualmente,
    // tornar a condição falsa, ou o loop será infinito!
}
```

**Exemplo Prático:** Um menu que só fecha quando o usuário digita a opção de sair.
```cpp
#include <iostream>

int main() {
    int opcao = 0;

    // Enquanto a opção for diferente de 4, o menu continua aparecendo.
    while (opcao != 4) {
        std::cout << "\n--- MENU ---" << std::endl;
        std::cout << "1. Novo Jogo" << std::endl;
        std::cout << "2. Carregar Jogo" << std::endl;
        std::cout << "3. Opções" << std::endl;
        std::cout << "4. Sair" << std::endl;
        std::cout << "Escolha uma opção: ";
        std::cin >> opcao;
    }

    std::cout << "Obrigado por jogar!" << std::endl;
    return 0;
}
```

## O Loop `do-while`

O `do-while` é uma variação do `while`. A única diferença é que a condição é verificada **no final** do bloco, em vez de no início. Isso garante que o bloco de código será executado **pelo menos uma vez**, independentemente da condição.

```cpp
do {
    // Bloco de código que sempre executa na primeira vez.
} while (condição);
```

**Exemplo Prático:** Pedir uma senha até que o usuário acerte. O programa precisa pedir a senha pelo menos uma vez.
```cpp
#include <iostream>
#include <string>

int main() {
    std::string senha;
    const std::string SENHA_CORRETA = "1234";

    do {
        std::cout << "Por favor, digite a senha: ";
        std::cin >> senha;
    } while (senha != SENHA_CORRETA);

    std::cout << "Acesso concedido!" << std::endl;
    return 0;
}
```

---

Agora você já sabe como automatizar tarefas repetitivas! Está pronto para praticar?

* **[➡️ Acessar os Exercícios Práticos](https://github.com/gui-ccr/Exercicios-Resolvidos-CPP--Para-Iniciantes/tree/main/Estruturas_repeticao)**
* **[Próximo Tópico: Funções](https://github.com/gui-ccr/Exercicios-Resolvidos-CPP--Para-Iniciantes/wiki/Conceitos:-Fun%C3%A7%C3%B5es)**