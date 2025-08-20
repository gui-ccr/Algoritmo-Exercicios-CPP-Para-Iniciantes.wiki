# 📖 Conceitos: Arrays e Vetores

Até agora, cada variável que criamos guardava apenas um valor (um número, uma letra, etc.). Mas e se precisarmos armazenar as notas de 30 alunos ou uma lista de compras com 10 itens? Criar 30 variáveis separadas seria impraticável.

É para isso que servem as **coleções de dados**. Em C++, as duas formas mais comuns de se fazer isso são os **arrays** (a maneira clássica, herdada do C) e o **`std::vector`** (a maneira moderna, segura e recomendada).

---

## O Array Clássico

Um array é uma coleção de elementos do **mesmo tipo**, armazenados em sequência na memória. Pense nele como uma "caixa de ovos": um contêiner com um número fixo de espaços, onde cada espaço guarda um "ovo" do mesmo tipo.

### Declarando um Array

A sintaxe para declarar um array é:

```cpp
tipo nomeDoArray[tamanho];
```

* **`tamanho`**: O número de elementos que o array pode conter. Este valor **deve ser fixo** e conhecido em tempo de compilação.

**Exemplo Prático:** Um array para guardar 5 notas.
```cpp
#include <iostream>

int main() {
    // Declara um array de 5 posições para guardar doubles.
    double notas[5];

    // Atribuindo valores a cada posição
    notas[0] = 8.5; // O primeiro elemento está no índice 0
    notas[1] = 9.0;
    notas[2] = 7.2;
    notas[3] = 6.8;
    notas[4] = 10.0; // O último elemento está no índice (tamanho - 1)

    // Acessando um valor
    std::cout << "A terceira nota é: " << notas[2] << std::endl; // Vai imprimir 7.2

    return 0;
}
```

### Percorrendo um Array com um Loop `for`

A combinação de arrays e loops `for` é extremamente comum e poderosa.

```cpp
#include <iostream>

int main() {
    double notas[5] = {8.5, 9.0, 7.2, 6.8, 10.0}; // Inicialização direta

    // O loop vai de i = 0 até i = 4
    for (int i = 0; i < 5; i++) {
        std::cout << "Nota " << i + 1 << ": " << notas[i] << std::endl;
    }

    return 0;
}
```

**Cuidado:** A grande desvantagem dos arrays é que eles não sabem o próprio tamanho e não te impedem de acessar uma posição que não existe (ex: `notas[10]`), o que pode causar bugs sérios e difíceis de encontrar.

---

## O `std::vector`: A Forma Moderna e Segura

O `std::vector` faz parte da Standard Template Library (STL) do C++ e é, na prática, um "array inteligente". Ele gerencia a memória automaticamente e oferece uma série de funcionalidades que tornam nosso trabalho muito mais fácil e seguro.

Para usá-lo, precisamos primeiro incluir a biblioteca `<vector>`.

### Declarando e Usando um Vetor

```cpp
#include <iostream>
#include <vector> // Necessário para usar std::vector

int main() {
    // Declara um vetor de doubles. O tamanho não precisa ser fixo.
    std::vector<double> notas;

    // Adicionando elementos ao final do vetor
    notas.push_back(8.5);
    notas.push_back(9.0);
    notas.push_back(7.2);

    // Acessando elementos da mesma forma que um array
    std::cout << "A primeira nota é: " << notas[0] << std::endl;

    // O vetor sabe o seu próprio tamanho!
    std::cout << "Atualmente temos " << notas.size() << " notas." << std::endl;

    return 0;
}
```

### Percorrendo um Vetor com um "Range-based for loop"

O C++ moderno nos oferece uma sintaxe muito mais limpa para percorrer coleções como o `std::vector`:

```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<double> notas = {8.5, 9.0, 7.2};

    // Para cada 'nota' dentro do vetor 'notas', execute o bloco.
    for (const double& nota : notas) {
        std::cout << "Nota: " << nota << std::endl;
    }

    return 0;
}
```
* **`const double& nota`**: Significa que estamos pegando uma referência constante para cada elemento. É uma forma eficiente de ler os valores sem criar cópias desnecessárias.

**Conclusão:** Salvo em raras exceções de otimização extrema, você deve **sempre preferir `std::vector` a arrays clássicos**. É mais seguro, mais flexível e mais fácil de usar.

---

Agora que você sabe como organizar coleções de dados, está pronto para o próximo grande passo no mundo do C++.

* **[➡️ Acessar os Exercícios Práticos](https://github.com/gui-ccr/Exercicios-Resolvidos-CPP--Para-Iniciantes/tree/main/Listas-Arrays)**
* **[Próximo Tópico: Programação Orientada a Objetos](https://github.com/gui-ccr/Exercicios-Resolvidos-CPP--Para-Iniciantes/wiki/Conceitos:-Programa%C3%A7%C3%A3o-Orientada-a-Objetos)**