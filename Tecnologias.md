# Git
**Acesso rápido:**

* [[Lista de comandos|Tecnologias#Tabela de comandos]]

## Instalação

Baixe e instale o Git em: [https://git-scm.com](https://git-scm.com)

Abra o **Git Bash** (ou terminal de sua preferência) e siga os passos abaixo:


## Setup
### 1. Configurar Nome e E-mail

Esses dados identificam suas contribuições nos commits.

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
```

Se já houver uma configuração anterior e você quiser substituir:

```bash
git config --global --replace-all user.name "Seu Nome"
git config --global --replace-all user.email "seu@email.com"
```

### 2. Criar e Configurar Chave SSH

A chave SSH permite autenticar sua máquina com o GitHub.

**No Git Bash**:

```bash
# Apagar chaves antigas (se existirem)
rm -rf ~/.ssh

# Iniciar o ssh-agent
eval "$(ssh-agent -s)"

# Criar nova chave SSH
ssh-keygen -t ed25519 -C "seu@email.com"

# Adicionar chave ao agente
ssh-add ~/.ssh/id_ed25519
```

**No CMD (Windows)**:

```bash
# Apagar chaves antigas (se existirem)
rm -rf ~/.ssh

# Iniciar o ssh-agent
start-ssh-agent -s

# Criar nova chave SSH
ssh-keygen -t ed25519 -C "seu@email.com"

# Adicionar chave ao agente
ssh-add ~/.ssh/id_ed25519
```


### 3. Registrar a Chave no GitHub

1. Copie o conteúdo do arquivo `~/.ssh/id_ed25519.pub`:

   ```bash
   cat ~/.ssh/id_ed25519.pub
   ```
2. Vá em [Configurações de SSH do GitHub](https://github.com/settings/keys).
3. Clique em **New SSH key** → cole a chave → **Add SSH key**.

---

## Desfazer o Setup

Se quiser remover toda a configuração:

### 1. Remover chaves do `ssh-agent`

**No Git Bash**:

```bash
eval "$(ssh-agent -s)" # inicia o ssh-agent se necessário

ssh-add -D
```

**No CMD (Windows)**:

```bash
start-ssh-agent -s # inicia o ssh-agent se necessário

ssh-add -D
```


### 2. Apagar pasta `.ssh`

Local padrão:

* Linux/Mac: `~/.ssh`
* Windows: `C:\Users\SeuUsuario\.ssh`

### 3. Remover dados do Git Config

```bash
git config --global --unset user.name
git config --global --unset user.email
```

### 4. Excluir chave do GitHub

* Vá em [Configurações de SSH do GitHub](https://github.com/settings/keys)
* Delete a chave cadastrada.

## Comandos Básicos do Git

### Tabela de comandos

| Comando        | Função                                | Exemplo                                                    |
| -------------- | ------------------------------------- | ---------------------------------------------------------- |
| `git init`     | Inicia um novo repositório Git        | `git init -b main`                                         |
| `git config`   | Configura nome e e-mail do usuário    | `git config --global user.name "Seu Nome"`                 |
| `git add`      | Prepara arquivos para commit          | `git add index.html`                                       |
| `git commit`   | Registra alterações no histórico      | `git commit -m "Mensagem"`                                 |
| `git push`     | Envia commits para repositório remoto | `git push origin main`                                     |
| `git clone`    | Clona repositório remoto              | `git clone https://github.com/usuario/repositorio`         |
| `git pull`     | Atualiza repositório local com remoto | `git pull origin main`                                     |
| `git status`   | Mostra status dos arquivos            | `git status`                                               |
| `git log`      | Exibe histórico de commits            | `git log arquivo.file`                                     |
| `git checkout` | Troca de branch ou versão             | `git checkout -b dev`                                      |
| `git remote`   | Gerencia repositórios remotos         | `git remote add origin git@github.com:usuario/repositorio` |

## Branches

### O que é um Branch?

Um **branch** (ramificação) é uma linha de desenvolvimento independente dentro do repositório Git. Imagine o projeto como uma árvore: o **branch principal** é o tronco, e cada branch criado é um galho que pode crescer em paralelo, com mudanças próprias.

Cada branch pode ter commits diferentes, permitindo trabalhar em funcionalidades, correções ou testes sem alterar o código estável.

No nosso fluxo de trabalho, os **branches** organizam o desenvolvimento em diferentes estágios e tarefas:

* **`main`** → branch principal, usada para produção. Deve sempre conter código estável.
* **`dev`** → branch de desenvolvimento, onde as tarefas concluídas são integradas antes de irem para produção.
* **Branches de tarefa** → criados a partir do `dev` para desenvolver funcionalidades, correções ou melhorias. Cada branch corresponde a uma issue/tarefa específica.

---

## Exemplo de criação de branch para uma tarefa

```bash
git checkout dev                        # muda para o branch dev
git pull                                # atualiza o branch dev
git checkout -b enhancement/issue23     # cria branch para a issue23
```

## Resumo do uso de branches

1. **Criar branch de tarefa** sempre a partir do `dev`.
2. **Desenvolver e fazer commits** seguindo os [padrões de commit](Fluxo-de-Trabalho#Padrões-de-Commit).
3. **Fazer push regularmente** para manter o trabalho salvo e visível.
4. **Abrir Pull Request** para o `dev` ao finalizar a tarefa.
5. Após revisões e integrações, o código do `dev` é consolidado no `main` para produção.

---

> Consulte o [[Fluxo de Trabalho|Fluxo-de-Trabalho]] para entender todos os passos de organização com tarefas, issues e PRs.

# Guia de Uso do Next.js

## Objetivo

Este guia tem como objetivo padronizar e documentar como utilizamos o **Next.js** nos projetos da equipe.
Aqui você encontrará desde a configuração inicial até as boas práticas de desenvolvimento.

---

## Iniciando o Projeto

Criar um novo projeto com:

```bash
npx create-next-app@latest my-app
```

Rodar em ambiente local:

```bash
npm run dev
```

Build para produção:

```bash
npm run build
npm start
```

---

## Estrutura do Projeto

Organizamos os diretórios da seguinte forma:

```
my-app/
 ├─ public/             # arquivos estáticos (imagens, ícones, fontes)
 ├─ src/                # código-fonte
 │   ├─ pages/          # páginas e rotas
 │   │    ├─ index.js   # rota "/"
 │   │    └─ api/       # rotas de API internas
 │   ├─ components/     # componentes reutilizáveis
 │   ├─ styles/         # estilos globais e CSS modules
 │   └─ utils/          # funções auxiliares
 ├─ package.json
 └─ next.config.js
```

> 📌 Dica: cada página em `pages/` vira automaticamente uma rota.

---

## Comandos Mais Usados

| Ação                | Comando                      |
| ------------------- | ---------------------------- |
| Criar novo projeto  | `npx create-next-app my-app` |
| Rodar localmente    | `npm run dev`                |
| Build produção      | `npm run build`              |
| Rodar produção      | `npm start`                  |
| Linter + Formatador | `npm run lint`               |

---

## Estilização

* Utilizamos **CSS Modules** para escopo local de estilos:

  ```jsx
  import styles from './Home.module.css';

  export default function Home() {
    return <h1 className={styles.title}>Hello World</h1>;
  }
  ```
* Também é permitido o uso de **Tailwind CSS** quando o projeto exigir velocidade no design.

---

## Data Fetching

* **SSG – Static Site Generation**

  ```js
  export async function getStaticProps() {
    const data = await fetch('https://api.example.com/data').then(r => r.json());
    return { props: { data } };
  }
  ```

* **SSR – Server Side Rendering**

  ```js
  export async function getServerSideProps() {
    const data = await fetch('https://api.example.com/data').then(r => r.json());
    return { props: { data } };
  }
  ```

---

## Extensões Recomendadas (VSCode)

* **ES7+ React/Redux/React-Native snippets** – snippets de código
* **Prettier - Code formatter** – formatação padronizada
* **Tailwind CSS IntelliSense** – autocomplete e dicas (quando aplicável)
* **Next.js snippets** – atalhos específicos

---

## Boas Práticas

* Criar **componentes reutilizáveis** em `/components`
* Separar **lógica** em `/utils` quando possível
* Usar **rotas dinâmicas** (`pages/[id].js`) para páginas dinâmicas
* Configurar **eslint + prettier** para manter padrão de código
* Sempre documentar novos componentes e APIs

---

# Storybook

O **Storybook** é uma ferramenta usada para **documentar e testar componentes de interface** de forma isolada. Ele ajuda a visualizar, organizar e validar componentes sem precisar rodar toda a aplicação.

## Instalação

No projeto com React/Next.js, instale o Storybook:

```bash
npx storybook@latest init
```

Rodar localmente:

```bash
npm run storybook
```

Acessar em: [http://localhost:6006/](http://localhost:6006)

---

## Estrutura no Projeto

Após a instalação, o Storybook cria a pasta `.storybook/` com arquivos de configuração e adiciona exemplos de stories em `src/components`.

```
my-app/
 ├─ .storybook/        # configs do storybook
 ├─ src/
 │   ├─ components/
 │   │    ├─ Button.js
 │   │    └─ Button.stories.js
```

---

## Criando um Story

Exemplo para `Button`:

```jsx
// Button.stories.js
import Button from './Button';

export default {
  title: 'Components/Button',
  component: Button,
};

export const Primary = () => <Button label="Primário" />;
export const Secondary = () => <Button label="Secundário" />;
```

---

## Boas Práticas

* Cada componente deve ter pelo menos um **story**.
* Organizar stories por pastas/temas (`Components`, `Forms`, `Layout`).
* Usar stories para **testar estados e variações** (ativo,