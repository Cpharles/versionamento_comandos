# Principais Comando usado no Git Bash

Aqui está um guia passo a passo, do zero, para iniciar o versionamento do seu projeto local e enviá-lo para o GitHub.

Para efetuar a instalação [Git](https://git-scm.com/)

> [!NOTE]
> [Git Cheat Sheet](https://git-scm.com/cheat-sheet)

### Pré-requisitos
1.  **Git instalado** no seu computador.
2.  Uma **conta no GitHub**.
3.  Uma **pasta com seu projeto** (arquivos de código, etc.).

---

### Passo 1: Configurar sua identidade no Git
Antes de começar, o Git precisa saber quem você é para registrar as alterações. Abra o terminal (ou Git Bash) e digite:

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu_email@exemplo.com"
```
> [!NOTE] *(Use o mesmo e-mail da sua conta do GitHub).*
> Este procedimento é executado apenas uma vez.

### Passo 2: Iniciar o Git na sua pasta do projeto
Navegue até a pasta onde estão os arquivos do seu projeto usando o comando `cd`:

```bash
cd caminho/para/sua/pasta
```

Agora, inicialize o repositório Git:

```bash
git init
```
> *Isso cria uma pasta oculta `.git` que contém todo o histórico do seu projeto.*

### Passo 3: Verifica o status dos arquivos no seu projeto
O git status é uma das etapas mais importantes, mostra seus arquivos de código que será enviado para o repositório.
```bash
git status
```

### Passo 4: O Primeiro Commit (Salvar a versão local)
Agora vamos dizer ao Git para monitorar seus arquivos e salvar a primeira "foto" do projeto.

1.  **Adicionar os arquivos à área de preparação (Staging):**
    ```bash
    git add .
    ```
    > *(O ponto `.` significa "todos os arquivos".
    > Se quiser adicionar apenas um arquivo específico, use `git add nome_do_arquivo`).*

2.  **Criar o Commit (Salvar a versão com uma mensagem):**
    ```bash
    git commit -m "Primeiro commit - Estrutura inicial do projeto"
    ```
3. **Vamos verificar se os conectores da URL são as mesmas**
    ```bash
    `git remote -v`
    ```
    > [!NOTE] Se não retornar nada no terminal, significa que o nosso projeto ainda não esta conectado ao nosso repositório.

### Passo 5: Criar o Repositório no GitHub
Agora vamos preparar o "lugar" na nuvem para receber seus arquivos.

1.  Acesse [github.com](https://github.com) e faça login.
2.  No canto superior direito, clique no **+** e selecione **New repository**.
3.  **Repository name:** Dê um nome (ex: `meu-projeto`).
4.  **⚠️ IMPORTANTE:** **NÃO** marque a opção *"Add a README file"* (nem .gitignore, nem licença).
    *   *Por que?* Porque seu repositório local já tem arquivos. Se o GitHub criar um README, haverá um conflito de histórico na hora de enviar.
5.  Clique em **Create repository**.

### Passo 5: Conectar o Local ao GitHub e Enviar
O GitHub mostrará uma tela com comandos "quick setup". Vamos usar a opção **"...or push an existing repository from the command line"**.

Copie e execute os comandos abaixo no seu terminal (substitua a URL pela que aparece na sua tela):

1.  **Definir o endereço remoto (apelido de "origin"):**
    ```bash
    git remote add origin https://github.com/SEU_USUARIO/nome-do-repositorio.git
    ```

2.  **Renomear a branch principal para "main" (padrão do GitHub):**
    ```bash
    git branch -M main
    ```

3.  **Enviar (Push) os arquivos:**
    ```bash
    git push -u origin main
    ```
---

### Resumo Visual do Fluxo
1.  `git init` (Começa o controle local)
2.  `git add .` (Prepara os arquivos)
3.  `git commit -m "msg"` (Salva a versão local)
4.  `git remote add origin <URL_DO_SEU_REPOSITORIO>` (Aponta para o GitHub)
5.  `git push` (Envia para o GitHub)

Pronto! Se você atualizar a página do GitHub, seus arquivos estarão lá.

---

## Atualizações do Versionamento para o repositório no GitHub

Após o primeiro commit e o envio inicial para o GitHub, o seu fluxo de trabalho diário fica muito mais simples. Você não precisa mais usar `git init` nem configurar o `remote`. 

### Passo 1: Fazer as alterações
Edite, crie ou apague arquivos no seu projeto usando seu editor de código (VS Code, etc.) normalmente.

### Passo 2: Verificar o que mudou (O "Raio-X")
Antes de salvar, é uma excelente prática perguntar ao Git o que ele notou de diferente.
```bash
git status
```
* **O que ele mostra:** Ele listará os arquivos modificados, criados ou apagados. 
* *Dica:* Arquivos em **vermelho** estão modificados mas ainda não estão prontos para o commit. Arquivos em **verde** estão na área de preparação (staging) e prontos para o commit.

### Passo 3: Preparar os arquivos (Staging)
Agora você diz ao Git *quais* alterações você quer incluir no próximo "salvamento".

* **Para adicionar TUDO que foi alterado:**
  ```bash
  git add .
  ```
* **Para adicionar apenas um arquivo específico** (recomendado se você fez várias coisas diferentes e quer separar os commits):
  ```bash
  git add nome_do_arquivo.js
  ```

### Passo 4: Criar o Commit (O "Salvamento")
Agora você efetiva as alterações no histórico local, deixando uma mensagem explicando o que foi feito.
```bash
git commit -m "Mensagem clara do que foi alterado"
```
* *Dica de ouro:* Evite mensagens como "ajustes" ou "corrige tudo". Prefira mensagens como `"Adiciona botão de login na tela inicial"` ou `"Corrige bug no cálculo do carrinho"`.

### Passo 5: Enviar para o GitHub (Push)
Como você já conectou o seu projeto ao GitHub no primeiro passo (usando o `git push -u origin main`), agora basta enviar as novidades.
```bash
git push
```
*Pronto! Se você abrir o GitHub e der um F5, suas alterações estarão lá.*

---

### Resumo Visual do Fluxo Diário
Sempre que terminar uma tarefa no código, a sequência é:
1. `git status` *(O que eu mudei?)*
2. `git add .` *(Preparar as mudanças)*
3. `git commit -m "mensagem"` *(Salvar as mudanças localmente)*
4. `git push` *(Enviar para o GitHub)*

---

## Retirando uma pasta/documento do controle de versionamento

Aqui estão os passos para remover uma pasta do versionamento e adicioná-la ao `.gitignore`:

**1. Adicione o nome da pasta ao arquivo `.gitignore`:**
```bash
echo "nome_da_pasta/" >> .gitignore
```

**2. Remova a pasta do índice do Git (mantendo os arquivos locais):**
```bash
git rm -r --cached nome_da_pasta
```

**3. Commit as mudanças:**
```bash
git add .gitignore
git commit -m "Remove nome_da_pasta do versionamento"
```

**4. Push para o repositório remoto (se aplicável):**
```bash
git push
```

---

**Explicação rápida:**
- `--cached` remove apenas do controle de versão, mantendo os arquivos no disco
- A barra `/` no `.gitignore` indica que é uma pasta
- Os arquivos continuam existindo localmente, mas não serão mais rastreados pelo Git

Qual é o nome da pasta que você deseja remover?

---

## Voltando Etapas (Stage)

**1. Após o Commit**
Algo muito comum de ocorrer é após fazer o commit dos arquivos (antes de fazer o `push` para o repo) você percebe que esqueceu de adicionar algum arquivo ou commitou algum arquivo que não deveria ter sido commitado.
Nestes casos você pode voltar as etapas do stage usando o comando:

```bash
git reset HEAD <nome_do_arquivo>
```
> Retira o arquivo da fila de commit, ou seja, cancela a ação do comando add

Se você quiser remover todos os arquivos do stage, use:
```bash
git reset HEAD .
```

Se você já fez o commit, mas ainda não enviou para o GitHub (`push`), e percebeu que errou (esqueci um arquivo, commitou errado, etc.), você pode **desfazer o commit** (voltando apenas para a etapa do `add`).

Neste cenário, o comando é:
```bash
git reset --soft HEAD~1
```
* `--soft`: Mantém as alterações nos arquivos (você não perde o trabalho).
* `HEAD~1`: Refere-se ao último commit (movendo o ponteiro "para trás" em um passo).

**O que acontece depois:**
1.  Seus arquivos voltam para o estado "pronto para adicionar".
2.  Você pode rodar `git add .` novamente (para incluir o que faltou).
3.  E então, faz um novo `git commit` com a mensagem correta.
4.  Finalmente, `git push`.

---

### ⚠️ Cenário Extra: E se eu trabalhar em dois computadores ou em equipe?
Se você alterou o código no **Computador A**, fez o `push`, e depois foi para o **Computador B** (ou um colega de equipe fez alterações), o GitHub terá versões que o seu Computador B não conhece.

Antes de começar a trabalhar (ou antes de fazer o `push`) no Computador B, você deve **baixar as atualizações**:
```bash
git pull
```
*O `git pull` baixa as alterações do GitHub e as mistura com o seu código local.*

### 💡 Dica Bônus: O arquivo `.gitignore`
No seu fluxo diário, você vai gerar arquivos que **não** devem ir para o GitHub (como pastas `node_modules`, `__pycache__`, senhas em arquivos `.env`, ou builds de compilação). 

Para evitar enviar lixo ou dados sensíveis, crie um arquivo chamado `.gitignore` na raiz do seu projeto e coloque o nome das pastas/arquivos que o Git deve ignorar. O Git vai simplesmente fingir que eles não existem!

---

### Autenticação (O "Pulo do Gato")
Quando você executar o último comando (`git push`), o GitHub pedirá sua senha. **Senhas normais não funcionam mais.**

Você tem duas opções:

**Opção A: Usar um Personal Access Token (Mais fácil para iniciantes)**
1.  No GitHub, vá em **Settings** > **Developer settings** > **Personal access tokens** > **Tokens (classic)**.
2.  Gere um novo token, dê permissão total para "repo".
3.  Copie o token gerado.
4.  Quando o terminal pedir **Password**, cole o **Token** (ele não aparecerá enquanto você digita, é normal).

**Opção B: Usar SSH (Mais avançado e prático para o futuro)**
Envolve criar uma chave criptográfica e adicionar a parte pública no GitHub. Se você for desenvolver com frequência, recomendo aprender a configurar SSH depois.