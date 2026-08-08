# Primeiros Passos com Git

## 1. Instalação

### Windows
Baixe em [git-scm.com](https://git-scm.com/) ou use:
```bash
winget install Git.Git
```

### Linux (Ubuntu/Debian)
```bash
sudo apt update && sudo apt install git
```

## 2. Configuração Inicial

```bash
# Seu nome (aparece nos commits)
git config --global user.name "Seu Nome"

# Seu e-mail (vinculado ao GitHub)
git config --global user.email "seu@email.com"

# Branch padrão
git config --global init.defaultBranch main

# Verificar configurações
git config --list
```

## 3. Primeiro Repositório

```bash
# Criar pasta do projeto
mkdir meu-projeto
cd meu-projeto

# Inicializar o Git
git init

# Criar um arquivo
echo "# Meu Projeto" > README.md

# Verificar status
git status

# Adicionar ao staging
git add README.md

# Fazer o primeiro commit
git commit -m "feat: primeiro commit"

# Conectar ao GitHub
git remote add origin https://github.com/usuario/meu-projeto.git

# Enviar ao GitHub
git push -u origin main
```
