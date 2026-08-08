# Pull Requests — Colaboração no GitHub

## Criando um PR Perfeito

### Título:
```
feat(auth): implementar autenticação com Google OAuth 2.0
```

### Descrição Template:

```markdown
## O que foi feito?
Implementa autenticação via Google OAuth 2.0.

## Por que foi feito?
Melhora onboarding, reduz fricção no cadastro. Resolve #142.

## Como testar?
1. Configurar .env com GOOGLE_CLIENT_ID
2. npm run dev
3. Clicar em "Entrar com Google"

## Checklist
- [x] Testes adicionados
- [x] Documentação atualizada
- [x] Revisado antes de submeter
```

## GitHub CLI

```bash
gh pr create --title "feat: nova funcionalidade" --base main
gh pr list
gh pr checkout 42
gh pr merge 42 --squash --delete-branch
```

## GitHub Actions CI

```yaml
name: CI
on:
  pull_request:
    branches: [main]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }
      - run: npm ci
      - run: npm test
      - run: npm run build
```
