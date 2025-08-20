# 📖 Conceitos: Estruturas Condicionais

Até agora, nossos programas executam uma linha após a outra, sempre na mesma ordem. Mas a verdadeira magia da programação começa quando ensinamos o computador a **tomar decisões**. É para isso que servem as estruturas condicionais.

Elas permitem que um bloco de código seja executado **se (if)** uma determinada condição for verdadeira.

## A Estrutura `if`

A estrutura `if` (que significa "se" em inglês) é a forma mais simples de controle de fluxo. A sintaxe é:

```cpp
if (condição) {
    // Bloco de código a ser executado
    // se a condição for verdadeira (true).
}
```

* **`condição`**: É uma expressão que resulta em `true` (verdadeiro) ou `false` (falso). Geralmente usamos operadores de comparação (`==`, `!=`, `<`, `>`, `<=`, `>=`).

**Exemplo Prático:** Verificar se um aluno foi aprovado.
```cpp
#include <iostream>

int main() {
    double nota = 7.5;

    // Se a nota for maior ou igual a 7.0, o bloco de código é executado.
    if (nota >= 7.0) {
        std::cout << "Parabéns! Você foi aprovado." << std::endl;
    }

    std::cout << "Fim do programa." << std::endl;
    return 0;
}
```

## A Estrutura `if-else`

E se quisermos executar um código diferente caso a condição seja falsa? Usamos o `else` (que significa "senão").

```cpp
if (condição) {
    // Executado se a condição for verdadeira.
} else {
    // Executado se a condição for falsa.
}
```

**Exemplo Prático:** Verificar aprovação ou reprovação.
```cpp
#include <iostream>

int main() {
    double nota = 5.0;

    if (nota >= 7.0) {
        std::cout << "Parabéns! Você foi aprovado." << std::endl;
    } else {
        std::cout << "Que pena, você foi reprovado. Estude mais!" << std::endl;
    }

    return 0;
}
```

## Encadeando Condições com `else if`

Para testar múltiplas condições em sequência, podemos usar o `else if`.

**Exemplo Prático:** Sistema de notas com "Aprovado", "Recuperação" e "Reprovado".
```cpp
#include <iostream>

int main() {
    double nota = 6.0;

    if (nota >= 7.0) {
        std::cout << "Aprovado!" << std::endl;
    } else if (nota >= 5.0) {
        std::cout << "Recuperação." << std::endl;
    } else {
        std::cout << "Reprovado." << std::endl;
    }

    return 0;
}
```

## A Estrutura `switch-case`

Quando você precisa comparar uma **única variável** com **vários valores constantes**, a estrutura `switch` pode ser mais limpa e legível do que vários `else if`.

A sintaxe é:
```cpp
switch (variavel) {
    case valor1:
        // Código para o valor1
        break;
    case valor2:
        // Código para o valor2
        break;
    default:
        // Código se nenhum dos casos acima for verdadeiro
}
```
* **`break`**: É crucial! Ele impede que o código "caia" para o próximo `case`. Sem ele, todos os casos abaixo do que for verdadeiro seriam executados.
* **`default`**: É opcional, e funciona como o `else` final.

**Exemplo Prático:** Um menu de opções.
```cpp
#include <iostream>

int main() {
    int opcao = 2;

    switch (opcao) {
        case 1:
            std::cout << "Você selecionou 'Novo Jogo'." << std::endl;
            break;
        case 2:
            std::cout << "Você selecionou 'Carregar Jogo'." << std::endl;
            break;
        case 3:
            std::cout << "Você selecionou 'Opções'." << std::endl;
            break;
        default:
            std::cout << "Opção inválida!" << std::endl;
    }

    return 0;
}
```

---

Agora que você sabe como controlar o fluxo do seu programa, está pronto para praticar!

* **[➡️ Acessar os Exercícios Práticos](https://github.com/gui-ccr/Exercicios-Resolvidos-CPP--Para-Iniciantes/tree/main/Estrutura_Condicional)**
* **[Próximo Tópico: Estruturas de Repetição](https://github.com/gui-ccr/Exercicios-Resolvidos-CPP--Para-Iniciantes/wiki/Conceitos:-Estruturas-de-Repeticao)**