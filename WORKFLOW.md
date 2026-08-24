-- WORKFLOW.md

-- 1. Modelo adotado:

Este projeto adota uma variação simplificada do GitHub Flow, com uma branch principal sempre estável (`main`) e branches de trabalho de vida curta criadas a partir dela para cada tarefa.

Motivo da escolha: o GitHub Flow é mais leve que o Git Flow (que usa `develop`, `release/`, `hotfix/` etc.), o que combina com um projeto pequeno, sem múltiplas versões em produção ao mesmo tempo.

-- 2. Estratégia de branches:

| Branch | Origem | Destino do merge | Uso |
|---|---|---|---|
| `main` | — | — | Sempre estável, pronta para "produção". Nunca recebe commit direto. |
| `feature/<nome-da-funcionalidade>`  | `main` | `main` | Nova funcionalidade ou conteúdo (ex.: `feature/pagina-inicial`). |
| `fix/<nome-da-funcionalidade>` | `main` | `main` | Correção de um problema específico. |
| `docs/<nome-da-funcionalidade>` | `main` | `main` | Alterações apenas de documentação (README, WORKFLOW). |

- Convenção de nomes: minúsculas, palavras separadas por hífen, sem acento (`feature/menu-navegacao`, não `feature/Menu_Navegação`).

- Fluxo de merge: `branch de trabalho → main`, sempre por merge (ou pull request, quando há mais de uma pessoa no time), nunca commitando direto na `main`.

-- 3. Regras de atualização da branch principal:

- A `main` só é atualizada por merge de uma branch de trabalho já revisada.
- Antes de abrir o merge, a branch de trabalho deve ser atualizada com a `main` (`git merge main` ou `git rebase main`) para reduzir conflitos.
- Só entra na `main` código que builda/roda sem erros óbvios (no caso deste projeto: a página abre corretamente no navegador).

-- 4. Política de revisão e integração:

- Toda branch de trabalho deve ser revisada pela equipe ou responsavel.
- Revisão mínima: ler o `git diff` entre a branch e a `main`, conferir se a mensagem dos commits segue a convenção, e testar a página.
- Conflitos são resolvidos localmente por quem está integrando, nunca "forçando" a versão de uma branch sobre a outra sem análise.
- Quando necessario desfazer um commit, deverá ser usado git revert, para que não ocorra nenhuma alteração no histórico.

-- 5. Commits semânticos:

Sintaxe: `tipo(escopo opcional): descrição`

Exemplos: `feat(header): adiciona menu de navegação`, `fix: corrige caminho da imagem no index.html`.

-- Tipos comuns:

| Tipo | Quando usar |
|---|---|
| `feat` | Nova funcionalidade ou novo conteúdo visível |
| `fix` | Correção de bug/erro |
| `docs` | Alterações em documentação (README, WORKFLOW) |
| `style` | Mudanças que não alteram lógica (formatação, espaçamento, CSS puramente estético) |
| `refactor` | Reorganização de código/arquivos sem mudar comportamento |
| `chore` | Tarefas de manutenção (configuração, `.gitignore`, dependências) |


-- 6. Reversão de commits:

Quando um commit publicado precisa ser desfeito, o time usa `git revert <hash>`, que cria um novo commit desfazendo as mudanças, em vez de reescrever o histórico com `reset --hard`. Isso mantém o histórico completo e rastreável, inclusive para quem já puxou aquele commit.
