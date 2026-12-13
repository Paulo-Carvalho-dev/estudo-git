
# estudo-git

Guia prático e completo sobre o fluxo de trabalho com **Git**, **branches**, **Pull Requests (PR)** e **merges** entre `feature` → `dev` → `main` (aplicável tanto ao **GitHub** quanto ao **Azure DevOps**).

---

## 📌 1. Visão Geral da Estrutura de Branches

Neste fluxo, o repositório é organizado em três níveis de branches para garantir que o código em produção esteja sempre estável enquanto novas funcionalidades são desenvolvidas com segurança:

* **`main` (Produção / Estável):** É a branch principal do projeto. Ela recebe apenas alterações já revisadas, testadas e integradas na `dev`. Nunca deve ser apagada.
* **`dev` (Desenvolvimento / Integração):** É a branch compartilhada pela equipe onde todas as entregas concluídas se encontram antes de irem para a `main`. Ela continua existindo normalmente após cada merge com a `main`. **Nunca deve ser apagada após um merge.**
* **`feat/<nome-da-tarefa>` ou `docs/<nome-da-tarefa>` (Branches de Tarefa):** São branches temporárias criadas a partir da `dev` para desenvolver uma entrega específica de forma isolada, sem interferir no trabalho de outras pessoas da equipe.

```text
main  ─────────────────────────────● (Merge dev -> main)
                                  /
dev   ──────────●────────────────● (Merge feat -> dev)
                 \              /
feat/tarefa       ●─────●──────● (Commits da entrega)
```

---

## 🔄 2. Como Funcionam os Pull Requests (PR) na Prática

Um erro comum de quem está começando é achar que cada commit cria um novo Pull Request. Na prática, o Git e plataformas como Azure DevOps e GitHub funcionam assim:

* **Um PR acompanha uma branch, não um commit isolado:** Enquanto um Pull Request estiver aberto (*Active* no Azure DevOps ou *Open* no GitHub) entre uma branch de origem e uma de destino (por exemplo, `dev` → `main` ou `feat/login` → `dev`), **todo novo `git push` feito na branch de origem entra automaticamente na fila desse mesmo PR**.
* **Por que aparecem vários arquivos e commits no mesmo PR:** O Pull Request exibe a diferença acumulada entre a branch de origem e a branch de destino até aquele momento. Se você fez dois commits seguidos na mesma branch enquanto o PR estava aberto, ambos farão parte dessa mesma entrega.
* **Quando tudo faz parte da mesma entrega:** Está correto manter um único PR aberto. Basta revisar todos os arquivos acumulados na aba **Files** e concluir o merge quando estiver tudo pronto.
* **Quando as entregas são independentes:** Se duas pessoas estão trabalhando juntas ou se você quer subir tarefas separadas em momentos diferentes, crie uma branch própria para cada tarefa a partir da `dev`, abrindo um PR separado para cada branch.

---

## 🛠️ 3. Passo a Passo do Fluxo Completo (Dia a Dia)

### Etapa 1: Atualizar a `dev` e criar uma nova branch de tarefa

Sempre crie sua branch de tarefa a partir da `dev` atualizada. Como o comando `git checkout -b` tira uma "foto" exata da branch onde você está posicionado naquele momento, sua nova branch nasce como um **espelho da `dev`** (e não da `main`).

```bash
# 1. Ir para a branch dev local
git checkout dev

# 2. Baixar as últimas atualizações do servidor remoto
git pull origin dev

# 3. Criar a nova branch a partir da dev e mudar para ela automaticamente
git checkout -b feat/nome-da-sua-branch

# 4. Enviar a nova branch para o repositório remoto (no primeiro push)
git push -u origin feat/nome-da-sua-branch
```

---

### Etapa 2: Desenvolver, commitar e enviar alterações

Dentro da sua branch de tarefa, edite ou crie os arquivos necessários e envie os commits para o servidor remoto:

```bash
# Verificar quais arquivos foram criados ou modificados
git status

# Adicionar todos os arquivos alterados para a área de preparação (stage)
git add .

# Registrar o commit com uma mensagem clara e padronizada
git commit -m "feat: descricao clara do que foi feito"

# Enviar os commits para a sua branch no GitHub / Azure DevOps
git push
```

> **Nota:** Se você fizer um segundo ou terceiro commit nessa mesma branch e rodar `git push`, todos eles ficarão agrupados nessa branch até você concluir o Pull Request dela.

---

### Etapa 3: Fazer o merge da sua branch para a `dev` (`feat` → `dev`)

Quando terminar a tarefa na sua branch, leve o código para a `dev` através de um Pull Request:

1. **Abra o Pull Request:**
   * No **GitHub:** clique no botão **Compare & pull request** (ou vá na aba **Pull requests** > **New pull request**).
   * No **Azure DevOps:** acesse **Repos** > **Pull requests** > **New pull request**.
2. **Confira origem e destino (passo essencial):**
   * **Origem (`compare`):** `feat/nome-da-sua-branch`
   * **Destino (`base`):** `dev`
3. **Revise e crie:** Confira na aba **Files** se apenas os arquivos da sua tarefa estão listados e clique em **Create** / **Create pull request**.
4. **Conclua o merge:**
   * Clique em **Merge pull request** > **Confirm merge** (GitHub) ou **Complete** > **Complete merge** (Azure DevOps).
5. **Apague a branch temporária:**
   * Pode marcar/clicar para apagar a branch `feat/nome-da-sua-branch` após o merge, pois ela já cumpriu seu objetivo e o código dela agora está dentro da `dev`.

---

### Etapa 4: Levar as novidades da `dev` para a `main` (`dev` → `main`)

Depois que uma ou mais tarefas foram mescladas na `dev`, a `dev` ficará à frente da `main`. Para igualar as duas e publicar na `main`, escolha uma das duas opções abaixo:

#### Opção A: Pela interface web via Pull Request (Recomendado em equipe)

1. Abra um novo Pull Request no GitHub ou Azure DevOps.
2. Configure a direção do merge:
   * **Origem (`compare`):** `dev`
   * **Destino (`base`):** `main`
3. Revise os arquivos, crie o Pull Request e clique em **Merge pull request** (GitHub) ou **Complete** (Azure DevOps).
4. ⚠️ **Regra de ouro:** **NÃO apague a branch `dev`** ao finalizar esse merge. No Azure DevOps, certifique-se de que a opção *"Delete `dev` after merging"* esteja **desmarcada**. A `dev` continuará ativa para receber os próximos trabalhos.

#### Opção B: Diretamente pelo terminal Git (quando a `main` permite push direto)

Se o repositório não bloquear pushes diretos na `main`, você pode fazer o merge localmente pelo terminal:

```bash
# 1. Ir para a dev e puxar o merge que foi feito na web
git checkout dev
git pull origin dev

# 2. Ir para a branch main local
git checkout main

# 3. Garantir que a main local está atualizada com o servidor
git pull origin main

# 4. Mesclar tudo que está na dev dentro da main
git merge dev

# 5. Enviar a main atualizada para o servidor remoto
git push origin main
```

---

## 🧩 4. Como Resolver Conflitos de Merge (Caso Aconteça)

Se duas branches alterarem a mesma linha do mesmo arquivo, o Git exibirá um aviso de conflito durante o `git merge`. Para resolver:

1. Abra o arquivo com conflito no editor (ex.: VS Code).
2. Localize os marcadores `<<<<<<<`, `=======` e `>>>>>>>` e escolha qual versão do código deve permanecer (ou combine as duas).
3. Salve o arquivo, remova os marcadores e finalize o merge no terminal:

```bash
git add .
git commit -m "fix: resolve conflito de merge"
git push
```

---

## 🧹 5. Checklist de Boas Práticas no Dia a Dia

* **Trabalhando em equipe:** Evite commitar direto na `dev` quando várias pessoas estiverem mexendo no projeto ao mesmo tempo. Use sempre branches individuais (`feat/...`, `fix/...`, `docs/...`) apontando para a `dev`.
* **Antes de iniciar qualquer tarefa:** Rode sempre `git checkout dev` seguido de `git pull origin dev` para não trabalhar em cima de código desatualizado.
* **Sobre Squash / Rebase no Azure DevOps:** Se você concluir um PR `dev` → `main` usando *Squash commit* ou *Rebase* (em vez de *Merge commit* padrão), alinhe a `dev` com a `main` antes de continuar trabalhando para evitar conflitos falsos no futuro:
  ```bash
  git checkout dev
  git pull origin main
  git push origin dev
  ```
* **Mensagens de commit claras:** Use prefixos semânticos para facilitar a leitura do histórico:
  * `feat:` nova funcionalidade
  * `fix:` correção de bug
  * `docs:` documentação (como este `README.md`)
  * `refactor:` melhoria interna de código sem alterar comportamento

---

## 📋 6. Cola Rápida de Comandos Git

| Objetivo | Comando |
| :--- | :--- |
| Ver em qual branch você está e arquivos alterados | `git status` |
| Listar todas as branches locais e remotas | `git branch -a` |
| Trocar para uma branch existente | `git checkout nome-da-branch` |
| Atualizar a branch atual com o servidor | `git pull origin nome-da-branch` |
| Criar e entrar em uma nova branch | `git checkout -b nome-da-nova-branch` |
| Preparar todos os arquivos para commit | `git add .` |
| Criar um commit | `git commit -m "mensagem"` |
| Enviar branch nova pela primeira vez | `git push -u origin nome-da-nova-branch` |
| Enviar commits de uma branch já rastreada | `git push` |
| Mesclar uma branch dentro da branch atual | `git merge nome-da-branch-origem` |