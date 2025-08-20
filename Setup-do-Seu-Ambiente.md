# 🛠️ Guia de Setup do Ambiente C++

Para compilar e executar os códigos deste repositório na sua máquina, você precisará de duas ferramentas essenciais: um **compilador C++** e a ferramenta **`make`**.

Pode parecer complicado, mas não se preocupe! Preparamos um guia passo a passo para o Windows, que geralmente é o sistema que exige mais configuração manual.

---

## 🖥️ Configuração no Windows (com MinGW)

A maneira mais fácil de obter o compilador `g++` e a ferramenta `make` no Windows é através do **MinGW-w64**.

### Passo 1: Instalando o MSYS2 (O Gerenciador de Pacotes)

O MSYS2 é um software que facilita a instalação de ferramentas de desenvolvimento no Windows.

1.  **Baixe o Instalador:** Acesse o site oficial do [**MSYS2**](https://www.msys2.org/) e baixe o instalador (o arquivo `...-x86_64.exe`).
2.  **Execute o Instalador:** Siga os passos da instalação. Recomendamos manter o diretório padrão (`C:\msys64`).
3.  **Primeira Atualização:** Ao final da instalação, uma janela de terminal do MSYS2 se abrirá. Digite o seguinte comando e pressione Enter para atualizar o sistema de pacotes:
    ```bash
    pacman -Syu
    ```
    * Se o terminal pedir para fechar, feche-o e abra-o novamente pelo Menu Iniciar (procure por "MSYS2 MINGW64").

### Passo 2: Instalando o Compilador e o Make

Agora que o MSYS2 está pronto, vamos instalar as ferramentas que precisamos. No terminal do MSYS2, execute o seguinte comando:

```bash
pacman -S --needed base-devel mingw-w64-ucrt-x86_64-toolchain
```
* Este comando instala um conjunto de ferramentas de desenvolvimento, que inclui o compilador `g++`, a ferramenta `make` e outros utilitários essenciais.

### Passo 3: Adicionando as Ferramentas ao PATH do Windows

Esta é a etapa mais importante! Ela permite que você use os comandos `g++` e `make` em qualquer terminal do Windows (como o Prompt de Comando ou o PowerShell), e não apenas no terminal do MSYS2.

1.  **Abra as Configurações de Ambiente:** Na barra de pesquisa do Windows, digite **"Editar as variáveis de ambiente do sistema"**.
2.  **Clique em "Variáveis de Ambiente..."**.
3.  Na seção "Variáveis do sistema" (a de baixo), encontre a variável **`Path`** e clique em **"Editar..."**.
4.  **Adicione um Novo Caminho:** Clique em **"Novo"** e adicione o seguinte caminho na nova linha:
    ```
    C:\msys64\ucrt64\bin
    ```
    *(Se você instalou o MSYS2 em outro local, ajuste o caminho de acordo.)*
5.  **Salve Tudo:** Clique em "OK" em todas as janelas para salvar as alterações.

### Passo 4: Verificando a Instalação

1.  **Abra um *NOVO* terminal** (é importante abrir um novo para que ele carregue as novas configurações).
2.  Digite os seguintes comandos, um de cada vez, e pressione Enter. Você deve ver uma resposta com a versão de cada ferramenta, e não uma mensagem de erro.
    ```bash
    g++ --version
    ```
    ```bash
    make --version
    ```

Se ambos os comandos funcionarem, parabéns! Seu ambiente Windows está pronto para o rock!

---

## 🐧 Configuração no Linux (Debian/Ubuntu)

Em distribuições baseadas em Debian (como o Ubuntu), a instalação é muito mais simples. Abra seu terminal e execute:

```bash
sudo apt update && sudo apt install build-essential
```
O pacote `build-essential` já inclui o `g++`, o `make` e tudo o que você precisa.

---

## 🍎 Configuração no macOS

O macOS geralmente já vem com as ferramentas necessárias se você tiver o **Xcode** ou as **Command Line Tools** instaladas. Abra seu terminal e verifique as versões com `g++ --version` e `make --version`.

Se os comandos não forem encontrados, instale as Command Line Tools com:

```bash
xcode-select --install
```