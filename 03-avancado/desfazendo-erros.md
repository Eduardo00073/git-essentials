# Desfazendo Erros no Git

> Regra de Ouro: Nunca reescreva histórico que já foi publicado em branches compartilhadas!

## Mapa de Situações

| Situação | Solução |
|----------|---------|
| Arquivo modificado, não staged | git restore file |
| Arquivo staged, não commitado | git restore --staged file |
| Commit local, não pushado | git reset / git commit --amend |
| Commit pushado, compartilhado | git revert (seguro!) |
| Branch deletada acidentalmente | git reflog + checkout |

## Comandos

```bash
# Desfazer mudanças
git restore arquivo.txt
git restore --staged arquivo.txt

# Reset (commits locais)
git reset --soft HEAD~1    # mantém staged
git reset HEAD~1            # mantém working dir
git reset --hard HEAD~1    # descarta tudo (PERIGOSO)

# Revert (commits publicados - SEGURO)
git revert HEAD
git revert abc1234

# Corrigir último commit
git commit --amend -m "mensagem corrigida"
git commit --amend --no-edit   # mantém mensagem

# Reflog - recuperar "perdidos"
git reflog
git reset --hard HEAD@{2}

# Stash
git stash push -m "WIP: feature X"
git stash pop
git stash list
```
