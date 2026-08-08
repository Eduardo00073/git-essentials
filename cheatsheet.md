# 📋 Git Cheatsheet — Referência Rápida

## Configuração Inicial
```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
git config --global init.defaultBranch main
```

## Criar e Clonar
```bash
git init                          # Inicializar novo repositório
git clone <url>                   # Clonar repositório remoto
```

## Fluxo Básico
```bash
git status                        # Ver estado dos arquivos
git add <arquivo>                 # Adicionar ao staging
git add .                         # Adicionar todos os arquivos
git commit -m "mensagem"          # Fazer commit
git push                          # Enviar ao remoto
git pull                          # Baixar e mesclar do remoto
```

## Branches
```bash
git branch                        # Listar branches
git branch <nome>                 # Criar branch
git checkout <branch>             # Mudar de branch
git checkout -b <nome>            # Criar e mudar
git merge <branch>                # Mesclar branch
git branch -d <nome>              # Deletar branch
```

## Histórico
```bash
git log                           # Ver histórico
git log --oneline                 # Histórico resumido
git log --graph                   # Histórico visual
git diff                          # Ver diferenças
```

## Desfazer
```bash
git restore <arquivo>             # Descartar mudanças locais
git restore --staged <arquivo>    # Remover do staging
git reset --soft HEAD~1           # Desfazer último commit (mantém mudanças)
git reset --hard HEAD~1           # Desfazer último commit (perde mudanças)
git revert <hash>                 # Reverter commit específico
```

## Avançado
```bash
git stash                         # Guardar mudanças temporariamente
git stash pop                     # Recuperar mudanças guardadas
git reflog                        # Histórico de todas as ações
git cherry-pick <hash>            # Aplicar commit específico
git tag v1.0                      # Criar tag
git bisect start                  # Busca binária por bug
```

## Remoto
```bash
git remote -v                     # Ver remotos configurados
git remote add origin <url>       # Adicionar remoto
git push -u origin main           # Push inicial
git fetch                         # Baixar sem mesclar
```
