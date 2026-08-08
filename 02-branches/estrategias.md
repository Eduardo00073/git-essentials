# Branches — Estratégias e Fluxo de Trabalho

## Comandos de Branch

```bash
git branch -a
git switch -c feature/nova-funcionalidade
git switch main
git branch -d feature/concluida
git push -u origin HEAD            # publica branch atual
```

## Merge

```bash
git switch main
git merge --no-ff feature/login -m "merge: integrar login"
git merge --abort                  # cancela merge em conflito
```

## Rebase Interativo

```bash
git rebase -i HEAD~3               # edita últimos 3 commits
# pick = manter
# squash = juntar com anterior
# reword = editar mensagem
# drop = remover commit
```

## Git Flow

```
main    → produção
develop → integração
feature → novas funcionalidades
release → preparação de versão
hotfix  → correção urgente em prod
```

## GitHub Flow (Simplificado)

```bash
git switch -c feature/minha-feature
git commit -m "feat: implementar X"
git push -u origin feature/minha-feature
# Abra Pull Request no GitHub
```
