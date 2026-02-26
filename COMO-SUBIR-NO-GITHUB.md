# Como subir o site da Grillato no GitHub

## ⚠️ Primeiro: instalar o Git

O Git não está instalado no seu PC. Escolha uma opção:

### Opção A – Subir sem instalar Git (mais rápido)

1. Acesse **https://github.com** e faça login (ou crie uma conta).
2. Clique no **+** (canto superior direito) → **New repository**.
3. Nome sugerido: `grilato` ou `grillato-site`.
4. Deixe **Public** e **não** marque "Add a README".
5. Clique em **Create repository**.
6. Na página do repositório vazio, clique em **"uploading an existing file"** (ou arraste arquivos).
7. Arraste para a página do GitHub **todos** os arquivos da pasta `grilato`:
   - `index.html`
   - `styles.css`
   - `README.md`
   - `versao-black-edition.html`
   - `versao-premium.html`
   - `marketing-assets.md`
8. **Não** inclua o arquivo `.gitignore` se você não estiver usando Git (ou pode incluir, não atrapalha).
9. Role até o final e clique em **Commit changes**.

Pronto. O site estará no GitHub. Para publicar como site estático, veja a seção **GitHub Pages** abaixo.

---

### Opção B – Instalar Git e usar o terminal

1. **Baixar e instalar o Git**
   - Acesse: https://git-scm.com/download/win  
   - Baixe e instale (pode deixar as opções padrão).

2. **Abrir um novo PowerShell ou CMD** (para carregar o Git no PATH).

3. **Criar o repositório no GitHub**
   - Acesse https://github.com/new  
   - Nome: `grilato` (ou outro).  
   - **Não** marque "Add a README".  
   - Clique em **Create repository**.

4. **No terminal, na pasta do projeto**, rode:

```powershell
cd "c:\Users\Windows 10\Desktop\grilato"

git init
git add .
git commit -m "Site Grillato - landing page inicial"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/grilato.git
git push -u origin main
```

Substitua **SEU-USUARIO** pelo seu nome de usuário do GitHub e **grilato** pelo nome do repositório, se for diferente.

Se o GitHub pedir login, use seu usuário e (como senha) um **Personal Access Token** em:  
GitHub → Settings → Developer settings → Personal access tokens.

---

## Publicar como site (GitHub Pages)

Depois do repositório no ar:

1. No repositório no GitHub, vá em **Settings** → **Pages** (menu lateral).
2. Em **Source**, escolha **Deploy from a branch**.
3. Em **Branch**, selecione **main** e a pasta **/ (root)**.
4. Salve (**Save**).

Em alguns minutos o site ficará em:  
`https://SEU-USUARIO.github.io/grilato/`

---

Qualquer dúvida, é só dizer em qual passo você parou.
