# 📖 Conceitos: Sintaxe Básica e o Primeiro Programa

Bem-vindo ao ponto de partida de toda a programação em C++! Nesta página, vamos desmistificar a estrutura de um programa básico, entender o que são variáveis e como podemos interagir com o usuário.

## A Anatomia de um "Hello, World!"

Todo programa C++ precisa de uma estrutura mínima para funcionar. Vamos analisar o código do nosso primeiro exercício, o famoso "Hello, World!":

```cpp
// Em: /Fundamentos/ex001.cpp

// 1. Inclusão de Bibliotecas
#include <iostream>

// 2. A Função Principal (main)
int main() {
    // 3. Comando de Saída
    std::cout << "Hello, World!" << std::endl;

    // 4. Retorno da Função
    return 0;
}
```

Vamos quebrar em partes:

1.  **`#include <iostream>`**: Esta linha é uma diretiva de pré-processador. Ela diz ao compilador para incluir a biblioteca `iostream`, que contém as ferramentas para entrada (`cin`) e saída (`cout`) de dados. Sem ela, não conseguiríamos exibir texto no console.

2.  **`int main() { ... }`**: Esta é a **função principal**. Todo programa C++ começa a sua execução aqui. O `int` antes de `main` significa que a função deve retornar um número inteiro no final. As chaves `{}` delimitam o corpo da função, ou seja, onde nosso código de fato vai ficar.

3.  **`std::cout << "Hello, World!" << std::endl;`**: Este é o comando que efetivamente imprime o texto.
    * `std::cout`: É o "console output" (saída do console).
    * `<<`: É o operador de inserção. Ele "insere" o que está à direita dele no `cout`.
    * `"Hello, World!"`: O texto que queremos exibir, sempre entre aspas duplas.
    * `std::endl`: É um manipulador que insere uma nova linha e "limpa o buffer" (basicamente, garante que o texto apareça imediatamente). É como pressionar a tecla "Enter".
    * `;`: Todo comando em C++ deve terminar com um ponto e vírgula.

4.  **`return 0;`**: Como nossa função `main` foi declarada como `int`, ela precisa retornar um inteiro. Por convenção, `return 0;` significa que o programa executou com sucesso.

## O Que São Variáveis?

Variáveis são "caixinhas" na memória do computador onde guardamos informações. Cada caixinha tem um **tipo** (que define o que pode ser guardado ali) e um **nome**.

### Tipos Primitivos Mais Comuns

* **`int`**: Para números inteiros (ex: `10`, `-5`, `0`).
* **`double`** ou **`float`**: Para números com casas decimais (ex: `3.14`, `-0.5`). `double` tem mais precisão.
* **`char`**: Para um único caractere (ex: `'A'`, `'b'`, `'!'`). Note as aspas simples.
* **`bool`**: Para valores de verdadeiro ou falso (`true` ou `false`).
* **`std::string`**: Para textos (sequências de caracteres). Requer a inclusão da biblioteca `<string>`.

### Declarando e Usando Variáveis

```cpp
#include <iostream>
#include <string> // Necessário para usar std::string

int main() {
    // Declaração de variáveis
    int idade = 25;
    double altura = 1.75;
    char tipoSanguineo = 'A';
    std::string nome = "Guilherme";

    // Exibindo o conteúdo das variáveis
    std::cout << "Nome: " << nome << std::endl;
    std::cout << "Idade: " << idade << " anos" << std::endl;

    return 0;
}
```

## Interagindo com o Usuário (`std::cin`)

Assim como o `std::cout` envia dados para o console, o `std::cin` ("console input") recebe dados do usuário.

```cpp
#include <iostream>
#include <string>

int main() {
    int idadeUsuario;
    std::string nomeUsuario;

    std::cout << "Por favor, digite seu primeiro nome: ";
    std::cin >> nomeUsuario; // Lê o texto digitado até o primeiro espaço

    std::cout << "Agora, digite sua idade: ";
    std::cin >> idadeUsuario; // Lê o número digitado

    std::cout << "Olá, " << nomeUsuario << "! Você tem " << idadeUsuario << " anos." << std::endl;

    return 0;
}
```

---

Agora que você dominou o básico, está pronto para explorar como fazer seu programa tomar decisões!

**[Próximo Tópico: Estruturas de Controle Condicional](https://github.com/gui-ccr/Exercicios-Resolvidos-CPP--Para-Iniciantes/wiki/Conceitos:-Estruturas-Condicionais)** 