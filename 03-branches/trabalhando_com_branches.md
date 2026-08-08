# Trabalhando com Branches

## O que é uma Branch?
Uma branch é uma linha independente de desenvolvimento. A branch principal é a `main`.

## Comandos Essenciais

### Criar e navegar
```bash
# Criar nova branch
git branch feature/login

# Mudar para a branch
git checkout feature/login

# Atalho: criar e mudar ao mesmo tempo
git checkout -b feature/login

# Listar todas as branches
git branch -a
```

### Merge (mesclar)
```bash
# Voltar para main
git checkout main

# Mesclar a feature
git merge feature/login

# Deletar a branch (não precisa mais)
git branch -d feature/login
```

## Boas Práticas de Nomenclatura

| Prefixo | Uso | Exemplo |
|---------|-----|---------|
| `feature/` | Nova funcionalidade | `feature/login` |
| `fix/` | Correção de bug | `fix/botao-quebrado` |
| `hotfix/` | Correção urgente em produção | `hotfix/seguranca` |
| `docs/` | Documentação | `docs/readme` |
| `refactor/` | Refatoração | `refactor/api-client` |

## Resolvendo Conflitos

Quando o Git não consegue mesclar automaticamente:

1. Abra o arquivo com conflito
2. Procure os marcadores: `<<<<<<< HEAD`, `=======`, `>>>>>>>`
3. Escolha qual versão manter (ou combine ambas)
4. Remova os marcadores
5. `git add` e `git commit`
