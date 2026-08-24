# Projeto — Avaliação de Git/GitHub

Repositório criado para a avaliação prática de Git e GitHub. Contém uma página simples em HTML/CSS e todo o histórico de commits documentando o uso de branches, merges, resolução de conflitos e boas práticas de versionamento.

## Sumário

- [Workflow adotado](./WORKFLOW.md)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Como rodar](#como-rodar)
- [Como revisar mudanças](#como-revisar-mudanças)

## Estrutura do projeto

```
.
├── WORKFLOW.md
├── README.md
├── index.html
├── style.css
├── .gitignore
└── img/
    └── ... imagens usadas na página
```

## Como rodar

Basta abrir o arquivo `index.html` em qualquer navegador — não há dependências.

## Como revisar mudanças

Antes de integrar uma branch de trabalho na `main`, comparar as diferenças com:

```bash
git diff main..nome-da-branch
```

ou, para uma visão só dos arquivos alterados:

```bash
git diff --stat main..nome-da-branch
```

Isso mostra exatamente o que vai entrar na `main` antes do merge, permitindo revisar o conteúdo e a granularidade dos commits.

Toda a convenção de branches e commits está detalhada no [WORKFLOW.md](./WORKFLOW.md).

## Observação final

Todo o processo de branching, merge, conflito e revert está registrado no histórico de commits (git log --graph).
