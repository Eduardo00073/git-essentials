# Git Cheat Sheet — Referência Rápida

## Setup
```bash
git config --global user.name "Nome"
git config --global user.email "email@ex.com"
git init | git clone <url>
```

## Workflow Diário
```bash
git status -s              # ver estado
git add .                  # stage tudo
git add -p                 # stage interativo
git commit -m "feat: X"    # commitar
git push                   # enviar
git pull                   # receber
```

## Branches
```bash
git switch -c feature/X    # criar e mudar
git switch main            # mudar
git merge feature/X        # merge
git branch -d feature/X    # deletar
git push -u origin HEAD    # publicar atual
```

## Histórico
```bash
git log --oneline --graph --all
git diff --staged
git show abc123
git blame arquivo.js
```

## Desfazer
```bash
git restore arquivo.js      # descartar mudanças
git restore --staged .      # unstage tudo
git reset HEAD~1            # desfazer último commit
git revert HEAD             # reverter com commit (seguro)
git stash / git stash pop   # guardar/recuperar temporário
```

## Aliases Úteis
```bash
git config --global alias.lg "log --oneline --graph --all"
git config --global alias.st "status -s"
git config --global alias.pob "push -u origin HEAD"
git config --global alias.undo "reset HEAD~1 --mixed"
```

## Conventional Commits
```
feat | fix | docs | style | refactor | test | chore
feat(scope): mensagem curta no imperativo
```
