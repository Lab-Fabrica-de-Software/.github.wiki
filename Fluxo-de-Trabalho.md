**Acesso rápido:**

* [[Lista de emojis para commit|Fluxo-de-Trabalho#2-padrões-de-emoji]]

# Começando uma nova tarefa
## 1. Iniciar uma nova tarefa

- Fazer o “Assign” da tarefa
- Mover a tarefa/issue para a coluna “In Progress”

## 2. Criar o branch da tarefa/issue

- Crie um branch para desenvolver a tarefa a partir do branch dev
- Exemplo para a tarefa/issue23:

```bash
git checkout dev                        # (faz o checkout do branch dev)
git pull                                # (atualiza o branch dev)                          
git checkout -b enhancement/issue23     # (Cria o branch para o issue23)
```
[[Mais comandos gits|tecnologias#git]]

![image](https://github.com/user-attachments/assets/2dad477d-1b8a-4b1b-bcaa-fe45d5e99c8b)

## 3. Atualize os comentários e status da tarefa/issue no GitHub Project

Você deve reportar:

- Travamento ou problemas com a tarefa
- Potenciais melhorias
- Comentários permites
- Links
- Troca de status ou labels
- Marcar os envolvidos nos comentários

## 4. Fazer commits seguindo os padrões de commits:

Veja os [[Padrões de Commit|Fluxo-de-Trabalho#Padrões-de-Commit]] 

## 5. Fazer push ao  final do dia ou de uma tarefa

Não esquecer de fazer um push das suas tarefas no final do dia ou quando você achar necessário:
```bash
git push --set-upstream origin enchancement/issue24
```
[[Mais comandos gits|tecnologias#git]]

## 6. Ao finalizar a tarefa:

- Mover a tarefa para a coluna Review
- Fazer o Pull Request para a branch dev

## 7. Verifique depois se o seu pull request foi aceito ou se existem comentários.

# Padrões de Commit
Commits Semânticos seguem a convenção do **Conventional Commits**, facilitando o entendimento das alterações realizadas por meio de mensagens padronizadas com palavras-chave e emojis. Isso torna o histórico de commits mais claro e permite automações.

## 1. Tipo e Descrição

O commit semântico possui os elementos estruturais abaixo (tipos), que informam a intenção do seu commit ao utilizador(a) de seu código.

- `feat`Commits do tipo feat indicam que seu trecho de código está incluindo um **novo recurso** (se relaciona com o MINOR do versionamento semântico).
- `fix` - Commits do tipo fix indicam que seu trecho de código commitado está **solucionando um problema** (bug fix), (se relaciona com o PATCH do versionamento semântico).
- `docs` - Commits do tipo docs indicam que houveram **mudanças na documentação**, como por exemplo no Readme do seu repositório. (Não inclui alterações em código).
- `test` - Commits do tipo test são utilizados quando são realizadas **alterações em testes**, seja criando, alterando ou excluindo testes unitários. (Não inclui alterações em código)
- `build` - Commits do tipo build são utilizados quando são realizadas modificações em **arquivos de build e dependências**.
- `perf` - Commits do tipo perf servem para identificar quaisquer alterações de código que estejam relacionadas a **performance**.
- `style` - Commits do tipo style indicam que houveram alterações referentes a **formatações de código**, semicolons, trailing spaces, lint... (Não inclui alterações em código).
- `refactor` - Commits do tipo refactor referem-se a mudanças devido a **refatorações que não alterem sua funcionalidade**, como por exemplo, uma alteração no formato como é processada determinada parte da tela, mas que manteve a mesma funcionalidade, ou melhorias de performance devido a um code review.
- `chore` - Commits do tipo chore indicam **atualizações de tarefas** de build, configurações de administrador, pacotes... como por exemplo adicionar um pacote no gitignore. (Não inclui alterações em código)
- `ci` - Commits do tipo ci indicam mudanças relacionadas a **integração contínua** (*continuous integration*).

## 2. Padrões de emoji
| Tipo de commit | Emojis | Palavra-chave |
| :---         |     :---:      |          ---: |
| Acessibilidade                  | ♿ `:wheelchair:`         |               |
| Adicionando um teste            | ✅ `:white_check_mark:` | test          |
| Adicionando uma dependência     | ➕ `:heavy_plus_sign:`  | build         |
| Alterações de revisão de código | 👌 `:ok_hand:`        | style         |
| Animações e transições          | 💫 `:dizzy:`            |               |
| Bugfix                          | 🐛 `:bug:`              | fix           |
| Comentários                     | 💡 `:bulb:`              | docs          |
| Commit inicial                  | 🎉 `:tada:`              | init          |
| Configuração                    | 🔧 `:wrench:`            | chore         |
| Deploy                          | 🚀 `:rocket:`            |               |
| Documentação                    | 📚 `:books:`             | docs
| Em progresso                    | 🚧 `:construction:`      | feat          |
| Estilização de interface        | 💄 `:lipstick:`          | feat          |
| Infraestrutura                  | 🧱 `:bricks:`            | ci            |
| Lista de ideias (tasks)         | 📝 `:soon:`              |               |
| Mover/Renomear                  | 🚚 `:truck:`             | chore         |
| Novo recurso                    | ✨ `:sparkles:`           | feat          |
| Package.json em JS              | 📦 `:package:`          | build         |
| Performance                     | ⚡️ `:zap:`               | perf          |
| Refatoração                     | ♻️ `:recycle:`           | refactor      |
| Removendo um arquivo            | 🔥 `:fire:`              |               |
| Removendo uma dependência       | ➖ `:heavy_minus_sign:` | build         |
| Responsividade                  | 📱 `:iphone:`            |               |
| Revertendo mudanças             | 💥 `:boom:`              | fix |
| Segurança           | 🔒 `:lock:`               |               |
| SEO                 | 🔍 `:mag:`                |               |
| Tag de versão       | 🔖 `:bookmark:`          |               |
| Teste de aprovação  | ☑️ `:heavy_check_mark:` | test          |
| Testes              | 🧪 `:test_tube:`         | test          |
| Texto               | 📝 `:pencil:`             |               |
| Tipagem             | 🏷️ `:label:`             |               |
| Tratamento de erros | 🥅 `:goal_net:`        |               |

## 3.Padrão de mensagem e exemplos

* Adicione um emoji no início da mensagem de commit representando sobre o commit.
* Adicione o tipo do commit.
* Escreva uma mensagem curta em inglês do que foi alterado.

### Exemplo

| Git command                                                            | GitHub result                                   |
| --------------------------------------------------------------------- | ----------------------------------------------- |
| `git commit -m ":tada: Initial commit"`                               | 🎉 Initial commit                               |
| `git commit -m ":books: docs: Update README"`                         | 📚 docs: Update README                          |
| `git commit -m ":bug: fix: Infinite loop on line 50"`                 | 🐛 fix: Infinite loop on line 50                |
| `git commit -m ":sparkles: feat: Login page"`                         | ✨ feat: Login page                              |
| `git commit -m ":bricks: ci: Update Dockerfile"`                      | 🧱 ci: Update Dockerfile                         |
| `git commit -m ":recycle: refactor: Convert to arrow functions"`      | ♻️ refactor: Convert to arrow functions          |
| `git commit -m ":zap: perf: Improve response time"`                   | ⚡ perf: Improve response time                   |
| `git commit -m ":boom: fix: Revert inefficient changes"`              | 💥 fix: Revert inefficient changes              |
| `git commit -m ":lipstick: feat: Style form with CSS"`                | 💄 feat: Style form with CSS                    |
| `git commit -m ":test_tube: test: Add new test"`                      | 🧪 test: Add new test                           |
| `git commit -m ":bulb: docs: Comments on LoremIpsum() function"`      | 💡 docs: Comments on LoremIpsum() function      |