# Colaboração com Pull Requests

## Fluxo de Colaboração no GitHub

### 1. Fork
Crie uma cópia do repositório na sua conta:
- Clique em "Fork" no GitHub

### 2. Clone
```bash
git clone https://github.com/SEU-USUARIO/repo-forkado.git
cd repo-forkado
```

### 3. Branch
```bash
git checkout -b feature/minha-contribuicao
```

### 4. Desenvolva e Commit
```bash
# Faça suas alterações
git add .
git commit -m "feat: adicionar funcionalidade X"
```

### 5. Push
```bash
git push origin feature/minha-contribuicao
```

### 6. Pull Request
- Acesse o repositório original no GitHub
- Clique em "Compare & pull request"
- Descreva suas alterações
- Aguarde o code review

## Boas Práticas de Commits

### Conventional Commits
```
feat: adicionar nova funcionalidade
fix: corrigir bug no formulário
docs: atualizar README
style: formatar código
refactor: refatorar lógica de autenticação
test: adicionar testes unitários
chore: atualizar dependências
```
