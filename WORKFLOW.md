# WORKFLOW.md

## 1. Modelo adotado

Este projeto adota uma variação simplificada do **GitHub Flow**, com uma branch principal sempre estável (`main`) e branches de trabalho de vida curta criadas a partir dela para cada tarefa.

Motivo da escolha: o GitHub Flow é mais leve que o Git Flow (que usa `develop`, `release/*`, `hotfix/*` etc.), o que combina com um projeto pequeno, sem múltiplas versões em produção ao mesmo tempo.

## 2. Estratégia de branches

| Branch | Origem | Destino do merge | Uso |
|---|---|---|---|
| `main` | — | — | Sempre estável, pronta para "produção". Nunca recebe commit direto. |
| `feature/<nome-curto>` | `main` | `main` | Nova funcionalidade ou conteúdo (ex.: `feature/pagina-inicial`). |
| `fix/<nome-curto>` | `main` | `main` | Correção de um problema específico. |
| `docs/<nome-curto>` | `main` | `main` | Alterações apenas de documentação (README, WORKFLOW). |

**Convenção de nomes:** minúsculas, palavras separadas por hífen, sem acento (`feature/menu-navegacao`, não `feature/Menu_Navegação`).

**Fluxo de merge:** `branch de trabalho → main`, sempre por *merge* (ou *pull request*, quando há mais de uma pessoa no time), nunca commitando direto na `main`.

## 3. Regras de atualização da branch principal

- A `main` só é atualizada por merge de uma branch de trabalho já revisada.
- Antes de abrir o merge, a branch de trabalho deve ser atualizada com a `main` (`git merge main` ou `git rebase main`) para reduzir conflitos.
- Só entra na `main` código que builda/roda sem erros óbvios (no caso deste projeto: a página abre corretamente no navegador).

## 4. Política de revisão e integração

- Toda branch de trabalho deve ser revisada (por outro integrante do time, ou autorrevisão em projetos individuais) antes do merge.
- Revisão mínima: ler o `git diff` entre a branch e a `main`, conferir se a mensagem dos commits segue a convenção, e testar a página.
- Conflitos são resolvidos localmente por quem está integrando, nunca "forçando" a versão de uma branch sobre a outra sem análise.
- Reversões (`git revert`) são preferidas a `reset` forçado quando o commit problemático já foi publicado no remoto, para preservar o histórico.

## 5. Commits semânticos

Sintaxe: `tipo(escopo opcional): descrição`

Exemplos: `feat(header): adiciona menu de navegação`, `fix: corrige caminho da imagem no index.html`.

### Tipos comuns

| Tipo | Quando usar |
|---|---|
| `feat` | Nova funcionalidade ou novo conteúdo visível |
| `fix` | Correção de bug/erro |
| `docs` | Alterações em documentação (README, WORKFLOW) |
| `style` | Mudanças que não alteram lógica (formatação, espaçamento, CSS puramente estético) |
| `refactor` | Reorganização de código/arquivos sem mudar comportamento |
| `chore` | Tarefas de manutenção (configuração, `.gitignore`, dependências) |

### Tipos inéditos deste projeto

| Tipo | Quando usar |
|---|---|
| `assets` | Adição, substituição ou reorganização de imagens/mídia (ex.: mover arquivos da pasta `img/`), quando isso não é nem `feat` nem `refactor` de código |
| `revert-doc` | Reversão específica de uma decisão documentada no `WORKFLOW.md`/`README.md` (diferente de um `revert` de código, deixa explícito que é uma mudança de processo) |
| `conflict` | Commit que registra a resolução de um conflito de merge, deixando explícito no histórico que aquele ponto exigiu decisão manual entre duas branches |

## 6. Reversão de commits

Quando um commit publicado precisa ser desfeito, o time usa `git revert <hash>`, que cria um novo commit desfazendo as mudanças, em vez de reescrever o histórico com `reset --hard`. Isso mantém o histórico completo e rastreável, inclusive para quem já puxou aquele commit.
