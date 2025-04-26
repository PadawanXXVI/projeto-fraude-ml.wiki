# 📦 Project Model Canvas e Estrutura do Repositório

---

## 🎯 Project Model Canvas

O **Project Model Canvas** (PMC) é uma metodologia ágil de planejamento de projetos, permitindo uma visão geral dos principais elementos do projeto de forma simplificada e organizada.

No contexto do Projeto de Detecção de Fraudes, o PMC permitiu:

- Definir claramente o **objetivo** do projeto.
- Identificar **benefícios** esperados e **riscos** potenciais.
- Mapear **recursos necessários** (datasets, bibliotecas, ambiente de desenvolvimento).
- Determinar a **equipe** e as **entregas principais**.
- Planejar um **cronograma básico** alinhado às entregas da disciplina.

**Artefatos gerados:**
- 📄 `Projeto Fraude ML.pdf`
- 🖼️ `Project Model Canvas.jpg`

*(Disponíveis na pasta `docs/` do repositório.)*

---

## 🗂️ Estrutura Inicial do Repositório

Para organizar os arquivos e o desenvolvimento, a seguinte estrutura de diretórios foi adotada:

| Pasta | Descrição |
|-------|-----------|
| `data/` | Armazenamento dos datasets utilizados (não versionados no GitHub) |
| `notebooks/` | Notebooks Jupyter para análise exploratória, modelagem e avaliação |
| `src/` | Scripts Python reutilizáveis (funções auxiliares, pré-processamento) |
| `docs/` | Documentos relacionados ao projeto (Canvas, relatórios, etc.) |
| `reports/` | Relatórios finais e apresentações |

---

## 🛠️ Configuração Inicial

A configuração do ambiente de desenvolvimento seguiu as seguintes etapas:

1. Criação de ambiente virtual:
```bash
python -m venv venv
```
2. Ativação do ambiente virtual:

. Linux/Mac:

```bash
source venv/bin/activate
```
. Windows (Git Bash):

```bash
source venv/Scripts/activate
```
3. Instalação das bibliotecas necessárias:

```bash
pip install -r requirements.txt
```

4. Criação dos arquivos iniciais:

. README.md (documentação básica do projeto)
. .gitignore (ignorar arquivos como venv/, data/, .ipynb_checkpoints/)
. requirements.txt (lista de dependências)

---

## 📦 Principais Configurações do Repositório

. Controle de versionamento via Git e hospedagem no GitHub.
. Branch principal main destinada apenas para versões estáveis.
. Branch dev utilizada como base para desenvolvimento contínuo.
. Gestão de tarefas via GitHub Projects (Kanban) e Issues.
. Planejamento de entregas vinculado a Milestones no GitHub.

---

## 📋 Observações
📋 Observações

. A pasta data/ foi incluída no .gitignore para evitar o versionamento de dados sensíveis ou de grande porte.
. O ambiente virtual venv/ também é ignorado para manter o repositório limpo e portátil.

---

# ✅ Estrutura da Página "**Project Model Canvas e Estrutura do Repositório**"

| Seção | Conteúdo |
|-------|----------|
| Project Model Canvas | Explica o PMC e a função no projeto |
| Estrutura de Pastas | Descreve as principais pastas e a organização |
| Configuração Inicial | Comandos para criar ambiente, instalar libs, etc. |
| Configurações de Git e GitHub | Explica o fluxo de trabalho padrão |
| Observações | Detalhes importantes de boas práticas |

---

