
#  Criação de Novos Projetos

Esta página descreve o processo padrão para criação de novos projetos no **Laboratório Fábrica de Software (LFS)**.
O objetivo é garantir padronização, organização e consistência entre todos os projetos da fábrica.

---

##  Tipos de Projetos

Os projetos podem ser classificados em:
| Projetos de Software | Descrição | Prioridade | Nível de experiência |
| --- | --- | --- | --- |
| Projetos Externos (com cliente) | Projetos de clientes, com prazos e requisitos bem definidas. | Alta | Com experiência previa |
| Projetos Internos da Fábrica | Projetos feitos com intuído de promover e melhorar o Laboratório Fabrica de software, possuindo requisitos bem definidos. | Média | Iniciante |
| Projetos Internos (sem cliente) | Projetos com foco em inovação, criados desde a elaboração da ideia. | Baixa | Iniciante |


---

##  Etapas Iniciais do Projeto

1. **Criar repositório** na organização.
2. **Configurar Project** para gestão de tarefas.
3. **Rodar inicialização com o `npm init @labfs/init`** para gerar a base do projeto (estrutura de pastas, dependências e arquivos padrão).

---

##  Criação de Repositórios

1. Acesse a **organização Lab-Fabrica-de-Software no GitHub**.
2. Em caso de projeto interno, siga a convenção:

   ```
   lfs-nome-projeto
   ```
3. Configure:

   * **Descrição** clara e objetiva.
   * **Visibilidade** (privado ou público, conforme a necessidade).
   * **README inicial** (modelo disponível na Wiki).
4. Utilize o repositório **[LFS-init](https://github.com/Lab-Fabrica-de-Software/LFS-init)** como base inicial.

---

##  Criação de Projects (GitHub Projects)

Cada repositório deve conter um **Project** para organização das tarefas.

1. Acesse a aba **Projects** do repositório.
2. Crie um novo Project no formato **Board** ou **Table**.
3. Configure as colunas:

   * `Backlog`
   * `To Do`
   * `In Progress`
   * `Review`
   * `Done`

---

##  Uso do `npm init @labfs/init`

O comando `npm init @labfs/init` deve ser utilizado logo após a criação do repositório.

Ele tem como objetivo:

* Criar a estrutura de pastas padrão.
* Instalar dependências iniciais.
* Gerar arquivos de configuração comuns (linters, formatadores, etc.).

Isso garante que todos os projetos iniciem de forma padronizada.

---

##  O Arquivo `info.json`

Cada repositório deve conter um arquivo `info.json` dentro da pasta `docs/`.
Esse arquivo alimenta o **site oficial da Fábrica**, exibindo informações sobre os projetos.

###  Estrutura do Arquivo

```json
{
  "images": ["https://picsum.photos/id/237/200/300"],
  "title": "Site Project Test",
  "description": "This is a test project for the site.",
  "status": "in-progress",
  "stacks": ["Next.js", "Tailwind CSS"],
  "links": [
    {
      "name": "GitHub",
      "url": ""
    },
    {
      "name": "Live Demo",
      "url": ""
    }
  ]
}
```

###  Definições dos Campos

* **images** → Lista de URLs de imagens (screenshots, capa, etc.).
* **title** → Nome do projeto.
* **description** → Breve descrição do projeto.
* **status** → Estado atual do projeto:

  * `not-started` → não iniciado.
  * `in-progress` → em desenvolvimento.
  * `completed` → concluído.
  
* **stacks** → Tecnologias utilizadas (ex: React, Next.js, Tailwind CSS, Node.js).
* **links** → Links úteis (documentação externa, parcerias, etc.).


---

##  README.md gerado pelo Init

O **README.md** criado pelo `LFS-init` acompanha o `info.json` e serve como documentação inicial do projeto. Ele contém:

* **Título e descrição breve do projeto**
* **Visão geral** com problema, objetivo, público-alvo e benefícios
* **Funcionalidades principais** (checklist de features)
* **Tecnologias utilizadas** (badges e stacks)
* **Bibliotecas principais** com links e descrições
* **Estrutura do projeto** (pastas principais e arquivos)
* **Instalação e uso** (clone, dependências, execução)
* **Testes** (como rodar a suíte de testes)

[README-template.md](https://github.com/user-attachments/files/22413275/README-template.md)
