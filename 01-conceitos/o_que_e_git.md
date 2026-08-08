# O que é Git?

## Definição
**Git** é um sistema de controle de versão distribuído (DVCS) criado por Linus Torvalds em 2005. Ele rastreia mudanças em arquivos ao longo do tempo, permitindo colaboração entre múltiplos desenvolvedores.

## Conceitos Fundamentais

### Repositório
Um repositório (repo) é uma pasta rastreada pelo Git. Contém todo o histórico de mudanças.

### Staging Area (Área de Preparação)
Área intermediária onde você seleciona quais mudanças farão parte do próximo commit.

### Commit
Um "snapshot" (foto) do estado dos arquivos em um momento específico. Cada commit tem:
- Hash único (SHA-1)
- Autor e data
- Mensagem descritiva
- Referência ao commit anterior (pai)

### Branch
Uma "ramificação" independente do código. Permite desenvolver funcionalidades sem afetar o código principal.

### Merge
Ação de unir duas branches, combinando suas alterações.

## Fluxo de Trabalho Básico

```
Diretório de Trabalho → Staging Area → Repositório Local → Repositório Remoto
     (edit)              (git add)       (git commit)       (git push)
```

## Git vs GitHub

| Git | GitHub |
|-----|--------|
| Software/ferramenta | Plataforma/serviço |
| Roda na sua máquina | Roda na nuvem |
| Controle de versão | Hospedagem + colaboração |
| Gratuito e open source | Freemium |
