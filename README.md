# 🎬 Catálogo de Filmes

> Aplicação web front-end desenvolvida para a exibição organizada de um catálogo cinematográfico contendo 3 filmes principais e 1 lançamento, com foco em semântica HTML5, acessibilidade, áudio-descrição por IA e arquitetura CSS modular.

---

## 📋 Descrição

Este projeto consiste na construção de um **Catálogo de Filmes** estruturado seguindo boas práticas de desenvolvimento front-end, organização de diretórios por responsabilidade e versionamento padronizado com Git/GitHub.

A plataforma reúne informações detalhadas de **4 produções** (3 títulos em destaque e 1 lançamento), incluindo:
* Título e cartaz promocional.
* Sinopse textual adaptada (baseada em dados públicos do **TMDb**).
* **Narração em áudio da sinopse** gerada por Inteligência Artificial (acessibilidade auditiva).
* Trailer oficial, elenco principal, data de lançamento e período em cartaz.

---

## 🛠️ Tecnologias Utilizadas

* **HTML5 Semântico & Acessibilidade:**
  * Uso de tags semânticas estruturais[cite: 11].
  * Organização de informações tabulares com o atributo `scope` (ex.: `scope="col"`).
  * Implementação de atributos `aria-label` para leitores de tela.
  * Inclusão obrigatória da `<meta name="description">` para SEO.
* **CSS3 Modular & Arquitetura:**
  * **Reset CSS:** Normalização inicial dos estilos padrão dos navegadores.
  * **Design System (Variáveis CSS):** Tokens globais para cores, tipografia, bordas e sombras.
  * **Metodologia BEM:** Nomenclatura de classes seguindo estritamente o padrão `bloco__elemento--modificador`.
  * **Separação de Responsabilidades:** Estilização dividida em múltiplos arquivos dentro de `src/css/`.
* **Recursos Multimídia e APIs:**
  * **TMDb (The Movie Database):** Fonte de referência para consulta de sinopses, elenco e datas.
  * **Placehold.co:** Utilizado para prototipagem e exibição de cartazes.
  * **Áudio por IA:** Arquivos internos de áudio (`.mp3`/`.wav`) gerados a partir da transcrição das sinopses.
* **Ferramentas de Ambiente e Versionamento:**
  * **Node.js / NPM:** Inicialização da estrutura de metadados do projeto (`package.json` via `npm init`).
  * **Git & GitHub:** Controle de versão utilizando *Conventional Commits* (`feat`, `fix`, `refactor`, `style`, `chore`).

---

## 📂 Estrutura de Diretórios

```text
catalogo-de-filmes/
├── _DOC/
│   └── proj_catalogo_filmes.txt   # Arquivo documental e de apoio do projeto
├── src/
│   ├── audio/                     # Arquivos de áudio (narração das sinopses por IA)
│   ├── css/                       # Folhas de estilo modularizadas por responsabilidade
│   ├── img/                       # Cartazes e imagens das produções
│   └── index.html                 # Página principal do catálogo
├── package.json                   # Configurações e metadados do projeto (npm init)
└── README.md                      # Documentação do projeto em Markdown