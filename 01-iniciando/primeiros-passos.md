# Primeiros Passos com Git

## O que é o Git?

Git é um sistema de controle de versão distribuído criado por Linus Torvalds em 2005.

## Configuração Inicial

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
git config --global core.editor "code --wait"
git config --global init.defaultBranch main
git config --list
```

## Criando um Repositório

```bash
mkdir meu-projeto && cd meu-projeto && git init
git clone https://github.com/Eduardo00073/html-css-fundamentos.git
```

## O Fluxo de Trabalho

```
Working Dir → Staging Area → Local Repo → Remote
  git add       git commit     git push
                               git pull
```

## Comandos Essenciais

```bash
git status -s
git add .
git add -p                         # interativo!
git commit -m "feat: mensagem"
git log --oneline --graph --all
git diff --staged
```

## Conventional Commits

| Tipo | Uso |
|------|-----|
| feat | Nova funcionalidade |
| fix | Correção de bug |
| docs | Documentação |
| style | Formatação |
| refactor | Refatoração |
| test | Testes |
| chore | Manutenção |

```bash
git commit -m "feat(auth): implementar login com JWT"
git commit -m "fix(api): corrigir timeout na conexão"
git commit -m "docs: atualizar README com instalação"
```
