# Comandos Avançados

## Git Stash
Guarda mudanças temporariamente sem fazer commit.

```bash
# Guardar mudanças
git stash

# Listar stashes
git stash list

# Recuperar último stash
git stash pop

# Recuperar stash específico
git stash apply stash@{2}

# Deletar stashes
git stash drop stash@{0}
git stash clear  # todos
```

## Git Reflog
Histórico de TODAS as ações (até commits "perdidos").

```bash
git reflog

# Recuperar commit "perdido"
git checkout <hash-do-reflog>
```

## Git Reset

```bash
# Soft: desfaz commit, mantém mudanças no staging
git reset --soft HEAD~1

# Mixed (padrão): desfaz commit, mantém mudanças no working dir
git reset HEAD~1

# Hard: desfaz TUDO (cuidado!)
git reset --hard HEAD~1
```

## Git Tag
Marcar versões importantes.

```bash
# Criar tag
git tag v1.0.0

# Tag com mensagem
git tag -a v1.0.0 -m "Versão 1.0.0 - Release inicial"

# Listar tags
git tag

# Enviar tags para o remoto
git push origin --tags
```
