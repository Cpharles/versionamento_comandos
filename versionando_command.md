# Principais Comando usado no Git Bash

Aqui está um guia passo a passo, do zero, para iniciar o versionamento do seu projeto local e enviá-lo para o GitHub.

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
*(Use o mesmo e-mail da sua conta do GitHub).*

---

### Passo 2: Iniciar o Git na sua pasta do projeto
Navegue até a pasta onde estão os arquivos do seu projeto usando o comando `cd`:

```bash
cd caminho/para/sua/pasta
```

Agora, inicialize o repositório Git:

```bash
git init
```
*Isso cria uma pasta oculta `.git` que contém todo o histórico do seu projeto.*

---
### Passo 3: Verifica o status dos arquivos no seu projeto
O git status é uma das etapas mais importantes, mostra seus arquivos de código que será enviado para o repositório.
```bash
git status
```
---

### Passo 4: O Primeiro Commit (Salvar a versão local)
Agora vamos dizer ao Git para monitorar seus arquivos e salvar a primeira "foto" do projeto.

1.  **Adicionar os arquivos à área de preparação (Staging):**
    ```bash
    git add .
    ```
    *(O ponto `.` significa "todos os arquivos". Se quiser adicionar apenas um arquivo específico, use `git add nome_do_arquivo`).*

2.  **Criar o Commit (Salvar a versão com uma mensagem):**
    ```bash
    git commit -m "Primeiro commit - Estrutura inicial do projeto"
    ```

---

### Passo 5: Criar o Repositório no GitHub
Agora vamos preparar o "lugar" na nuvem para receber seus arquivos.

1.  Acesse [github.com](https://github.com) e faça login.
2.  No canto superior direito, clique no **+** e selecione **New repository**.
3.  **Repository name:** Dê um nome (ex: `meu-projeto`).
4.  **⚠️ IMPORTANTE:** **NÃO** marque a opção *"Add a README file"* (nem .gitignore, nem licença).
    *   *Por que?* Porque seu repositório local já tem arquivos. Se o GitHub criar um README, haverá um conflito de histórico na hora de enviar.
5.  Clique em **Create repository**.

---

### Passo 5: Conectar o Local ao GitHub e Enviar
O GitHub mostrará uma tela com comandos "quick setup". Vamos usar a opção **"...or push an existing repository from the command line"**.

Copie e execute os comandos abaixo no seu terminal (substitua a URL pela que aparece na sua tela):

1.  **Definir o endereço remoto (apelido de "origin"):**
    ```bash
    git remote add origin https://github.com/SEU_USUARIO/nome-do-repositorio.git
    ```
    ou
    ```bash
    git remote add origin gh:SEU_USUARIO/nome-do-repositorio.git
    ```
    A instrução `gh:` substitui `https://github.com/`

2.  **Renomear a branch principal para "main" (padrão do GitHub):**
    ```bash
    git branch -M main
    ```

3.  **Enviar (Push) os arquivos:**
    ```bash
    git push -u origin main
    ```

---

### Passo 6: Autenticação (O "Pulo do Gato")
Quando você executar o último comando (`git push`), o GitHub pedirá sua senha. **Senhas normais não funcionam mais.**

Você tem duas opções:

**Opção A: Usar um Personal Access Token (Mais fácil para iniciantes)**
1.  No GitHub, vá em **Settings** > **Developer settings** > **Personal access tokens** > **Tokens (classic)**.
2.  Gere um novo token, dê permissão total para "repo".
3.  Copie o token gerado.
4.  Quando o terminal pedir **Password**, cole o **Token** (ele não aparecerá enquanto você digita, é normal).

**Opção B: Usar SSH (Mais avançado e prático para o futuro)**
Envolve criar uma chave criptográfica e adicionar a parte pública no GitHub. Se você for desenvolver com frequência, recomendo aprender a configurar SSH depois.

---

### Resumo Visual do Fluxo
1.  `git init` (Começa o controle local)
2.  `git add .` (Prepara os arquivos)
3.  `git commit -m "msg"` (Salva a versão local)
4.  `git remote add ...` (Aponta para o GitHub)
5.  `git push` (Envia para o GitHub)

Pronto! Se você atualizar a página do GitHub, seus arquivos estarão lá.


## 1. Crie um repositório no GitHub
   1. **Crie um repositório** no seu GitHub
   2. Gere um **Token de Acesso Pessoal** (Personal Access Token) com permissões de `repo`.
   3. Anote o token, você precisará dele para fazer login no Git Bash.
   4. **Copie a URL HTTPS** do repositório criado (formato: `https://github.com/usuario/nome-do-repo.git`).
   
## 2. Envie o código do projeto para o GitHub
   Dentro da pasata do projeto temos que iniciar o vercionamento e preparar os arquivos para enviar para o repositorio no Github.

   1. Inicializar o Git
      `git init`
   2. Verifica o status dos arquivos no seu projeto
      O git status é uma das etapas mais importantes, mostra seus arquivos de código que será enviado para o repositório.
      `git status`
   3. Adcione os arquivos para branch
      `git add .`
   4. Verifique novamente os arquivos que foram adcionados ao brench
      Isso permite verificar exatamente o que será incluído no commit. Essa segunda verificação é importante principalmente para projetos que utilizam .env, arquivos de configuração ou chaves de API.
      `git status`
   5. Acrescente um comentario ao commit que será feito (coloque informação referente ao commit atual)
      `git commit -m "Initial commit"`
   6. Informe a url do repositorio que será conectado
      `git remote add origin <URL_DO_SEU_REPOSITORIO>
   7. Vamos verificar se os conectores da URL são as mesmas
      `git remote -v`
   8. Prepara o **branch** em **main**
      `git branch -M main`
   9. Enviar o projeto **main** para o GitHub
      `git push -u origin main`