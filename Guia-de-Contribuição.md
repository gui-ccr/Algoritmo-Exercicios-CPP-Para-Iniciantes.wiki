# 💪 Guia de Contribuição

Ficamos extremamente felizes com seu interesse em contribuir! Este repositório é construído pela comunidade, e cada solução, sugestão ou correção de bug é um passo que damos juntos.

Para manter nosso fluxo de trabalho organizado e garantir que todos tenham uma ótima experiência, criamos este guia. Ele detalha todo o processo, desde a escolha de um desafio até a integração do seu código ao projeto.

---

## 🗺️ O Fluxo de Contribuição: Uma Visão Geral

Nosso processo é baseado no modelo padrão de projetos open-source no GitHub. A ideia é simples:

**Issues ➡️ Fork ➡️ Branch ➡️ Código ➡️ Pull Request ➡️ Code Review ➡️ Merge!**

Se parece complicado, não se preocupe! Vamos detalhar cada passo abaixo.

---

##  Passo a Passo para sua Primeira Contribuição

### 1. Encontrando uma Tarefa (A "Issue")

Tudo o que precisa ser feito no projeto está organizado na nossa [**aba de Issues**](https://github.com/gui-ccr/grupo-estudo-cpp/issues). Este é o nosso quadro de tarefas.

* **Escolha um Desafio:** Procure por issues com a label `desafio-aberto`. Elas estão prontas para serem resolvidas!
* **Filtre por Dificuldade:** Para te ajudar a encontrar algo no seu nível, usamos as seguintes labels:
    * 🟣 **Nível Básico / Básico+**: Perfeito para praticar os fundamentos.
    * 🔵 **Nível Intermediário / Intermediário+**: Desafios que exigem um pouco mais de lógica.
    * 🟢 **Nível Avançado / Avançado+**: Para quem quer testar seus limites.
* **"Peguei pra mim!":** Antes de começar a codificar, deixe um comentário na issue avisando que você vai trabalhar nela (ex: "Opa, vou resolver essa!"). Isso evita que duas pessoas trabalhem na mesma coisa.

### 2. Preparando seu Ambiente (O "Fork" e a "Branch")

Você nunca vai trabalhar diretamente no repositório principal. Em vez disso, você cria uma cópia sua (Fork) e trabalha nela.

1.  **Faça um Fork:** No topo da página principal do repositório, clique no botão "Fork". Isso criará uma cópia exata do projeto na sua conta do GitHub.
2.  **Clone seu Fork:** Agora, clone a *sua cópia* do projeto para a sua máquina local.
    ```bash
    git clone [https://github.com/SEU-NOME-DE-USUARIO/grupo-estudo-cpp.git](https://github.com/SEU-NOME-DE-USUARIO/grupo-estudo-cpp.git)
    cd grupo-estudo-cpp
    ```
3.  **Crie uma Branch:** Nunca trabalhe diretamente na branch `main`. Crie uma nova branch específica para a sua solução. Dê um nome descritivo.
    ```bash
    # Exemplo de nome de branch para a issue #15
    git checkout -b solucao-issue-15
    ```

### 3. Mão na Massa (O Código)

Agora é com você!
* Abra o projeto no seu editor de código.
* Resolva o desafio proposto na Issue.
* **Comente seu código!** Lembre-se que este é um repositório de estudos. Seus comentários ajudam outras pessoas a entenderem sua linha de raciocínio.

### 4. Enviando sua Solução (O "Pull Request")

Depois de finalizar e testar sua solução, é hora de enviá-la para revisão.

1.  **Salve suas Alterações (Commit):**
    ```bash
    # Adicione os arquivos que você modificou
    git add . 

    # Crie um "ponto de salvamento" com uma mensagem clara
    git commit -m "Resolve exercicio #15: Calculadora de IMC"
    ```
2.  **Envie para seu Fork (Push):**
    ```bash
    git push origin solucao-issue-15
    ```
3.  **Abra o Pull Request (PR):**
    * Vá para a página do **seu fork** no GitHub.
    * O GitHub geralmente mostrará um botão amarelo para "Compare & pull request". Clique nele.
    * **Título:** Dê um título claro ao seu PR.
    * **Descrição:** Na descrição, é **muito importante** que você conecte o PR à Issue. Escreva a palavra mágica: `Resolve #15` (substitua `15` pelo número real da sua issue). Isso fará com que a issue seja fechada automaticamente quando seu código for aceito!

### 5. Revisão e Merge

Agora é só aguardar! A equipe do projeto irá revisar seu código, talvez deixar alguns comentários ou sugestões. Após a aprovação, seu código será integrado (merge) à branch `main` e você oficialmente se tornará um contribuidor do projeto! 🎉