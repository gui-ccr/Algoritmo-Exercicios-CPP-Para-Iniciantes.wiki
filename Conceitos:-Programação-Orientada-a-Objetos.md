# 📖 Conceitos: Programação Orientada a Objetos (POO)

Bem-vindo ao paradigma que revolucionou o desenvolvimento de software! A Programação Orientada a Objetos, ou POO, é uma forma de pensar e estruturar nosso código que se aproxima mais do mundo real.

Em vez de pensar em um programa como uma sequência de tarefas, começamos a pensar nele como um conjunto de **objetos** que interagem entre si. Pense em um carro: ele tem **características** (cor, marca, ano) e pode realizar **ações** (acelerar, frear, ligar). Em POO, é exatamente assim que modelamos nossos sistemas.

### A Ideia Central: Classes e Objetos

* **Classe:** É a **planta baixa** ou o **molde**. É a definição de como um objeto será. Uma classe `Carro` define que todo carro terá uma cor, uma marca e poderá acelerar.
* **Objeto:** É a **construção real** feita a partir da planta. `meuFusca` e `suaFerrari` são dois objetos diferentes, mas ambos foram criados a partir da classe `Carro`.

---

## Os 3 Pilares Fundamentais da POO

### 1. Encapsulamento

**A ideia:** Proteger os dados de um objeto e controlar o acesso a eles.

Em vez de deixar as características de um objeto (seus dados, ou **atributos**) expostas para qualquer parte do código modificar, nós as tornamos `private`. O acesso a elas é feito através de métodos públicos (`public`), que funcionam como a "interface" do nosso objeto.

**Exemplo Prático:** Uma classe `ContaBancaria`.
```cpp
#include <iostream>

class ContaBancaria {
private: // Os atributos estão protegidos. Ninguém de fora pode alterá-los diretamente.
    double saldo;

public: // Os métodos são a interface pública e segura.
    // Construtor: chamado quando o objeto é criado.
    ContaBancaria() {
        saldo = 0.0;
    }

    // Método para depositar dinheiro.
    void depositar(double valor) {
        if (valor > 0) {
            saldo += valor;
        }
    }

    // Método para consultar o saldo.
    double getSaldo() {
        return saldo;
    }
};

int main() {
    ContaBancaria minhaConta;
    // minhaConta.saldo = 1000000; // ERRO! Não podemos acessar o saldo diretamente.

    minhaConta.depositar(100.50);
    std::cout << "Saldo atual: " << minhaConta.getSaldo() << std::endl;

    return 0;
}
```

### 2. Herança

**A ideia:** Criar novas classes a partir de outras já existentes, aproveitando código e criando uma relação de "é um".

Podemos ter uma classe base `Animal` e criar classes derivadas como `Cachorro` e `Gato`. `Cachorro` **é um** `Animal`, então ele herda as características e ações de `Animal`, mas também pode ter as suas próprias.

**Exemplo Prático:**
```cpp
#include <iostream>
#include <string>

// Classe Base
class Animal {
public:
    void comer() {
        std::cout << "Este animal está comendo." << std::endl;
    }
};

// Classe Derivada
class Cachorro : public Animal { // Cachorro herda de Animal
public:
    void latir() {
        std::cout << "Au au!" << std::endl;
    }
};

int main() {
    Cachorro meuCachorro;
    meuCachorro.comer(); // Método herdado da classe Animal!
    meuCachorro.latir(); // Método próprio da classe Cachorro.

    return 0;
}
```

### 3. Polimorfismo

**A ideia:** "Muitas formas". É a capacidade de tratar objetos de classes diferentes como se fossem do mesmo tipo (o tipo da classe base), mas cada um respondendo de sua própria maneira.

Isso é geralmente alcançado com **funções virtuais (`virtual`)**.

**Exemplo Prático:** Animais diferentes fazem barulhos diferentes.
```cpp
#include <iostream>
#include <string>
#include <vector>

class Animal {
public:
    // Uma função virtual pode ser sobrescrita pelas classes derivadas.
    virtual void fazerBarulho() {
        std::cout << "O animal faz um barulho..." << std::endl;
    }
};

class Cachorro : public Animal {
public:
    // Sobrescrevemos a função da classe base.
    void fazerBarulho() override {
        std::cout << "Au au!" << std::endl;
    }
};

class Gato : public Animal {
public:
    void fazerBarulho() override {
        std::cout << "Miau!" << std::endl;
    }
};

int main() {
    // Criamos um vetor de ponteiros para a classe base Animal.
    std::vector<Animal*> animais;
    animais.push_back(new Cachorro());
    animais.push_back(new Gato());
    animais.push_back(new Animal());

    // Percorremos o vetor e chamamos o mesmo método para todos.
    for (Animal* animal : animais) {
        animal->fazerBarulho(); // Cada objeto executa sua própria versão do método!
    }

    // (Em um código real, precisaríamos liberar a memória com delete)
    return 0;
}
```
**Saída do programa acima:**
```
Au au!
Miau!
O animal faz um barulho...
```

---

A POO é um mundo vasto, mas com o domínio desses três pilares, você está pronto para construir sistemas muito mais complexos e organizados.

* **[➡️ Acessar os Exercícios Práticos](https://github.com/gui-ccr/Exercicios-Resolvidos-CPP--Para-Iniciantes/tree/main/POO)**
* **[Próximo Tópico: Leitura de Codigo](https://github.com/gui-ccr/Exercicios-Resolvidos-CPP--Para-Iniciantes/wiki/Habilidade-Essencial:-Leitura-de-C%C3%B3digo)** 