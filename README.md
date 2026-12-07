# 🎬 Catálogo de Filmes

> Aplicação web front-end desenvolvida para a exibição organizada de um catálogo cinematográfico contendo 3 filmes principais e 1 lançamento, com foco em semântica HTML5, acessibilidade, áudio-descrição por IA e arquitetura CSS modular.

---

## 📋 Descrição

Este projeto consiste na construção de um **Catálogo de Filmes** estruturado seguindo boas práticas de desenvolvimento front-end, organização de diretórios por responsabilidade e versionamento padronizado com Git/GitHub[cite: 10].

A plataforma reúne informações detalhadas de **4 produções** (3 títulos em destaque e 1 lançamento)[cite: 11], incluindo:
* Título e cartaz promocional[cite: 11].
* Sinopse textual adaptada (baseada em dados públicos do **TMDb**)[cite: 10, 11].
* **Narração em áudio da sinopse** gerada por Inteligência Artificial (acessibilidade auditiva)[cite: 11].
* Trailer oficial, elenco principal, data de lançamento e período em cartaz[cite: 11].

---

## 🛠️ Tecnologias Utilizadas

* **HTML5 Semântico & Acessibilidade:**
  * Uso de tags semânticas estruturais[cite: 11].
  * Organização de informações tabulares com o atributo `scope` (ex.: `scope="col"`)[cite: 11].
  * Implementação de atributos `aria-label` para leitores de tela[cite: 11].
  * Inclusão obrigatória da `<meta name="description">` para SEO[cite: 11].
* **CSS3 Modular & Arquitetura:**
  * **Reset CSS:** Normalização inicial dos estilos padrão dos navegadores[cite: 11].
  * **Design System (Variáveis CSS):** Tokens globais para cores, tipografia, bordas e sombras[cite: 11].
  * **Metodologia BEM:** Nomenclatura de classes seguindo estritamente o padrão `bloco__elemento--modificador`[cite: 11].
  * **Separação de Responsabilidades:** Estilização dividida em múltiplos arquivos dentro de `src/css/`[cite: 11].
* **Recursos Multimídia e APIs:**
  * **TMDb (The Movie Database):** Fonte de referência para consulta de sinopses, elenco e datas[cite: 10, 11].
  * **Placehold.co:** Utilizado para prototipagem e exibição de cartazes[cite: 11].
  * **Áudio por IA:** Arquivos internos de áudio (`.mp3`/`.wav`) gerados a partir da transcrição das sinopses[cite: 11].
* **Ferramentas de Ambiente e Versionamento:**
  * **Node.js / NPM:** Inicialização da estrutura de metadados do projeto (`package.json` via `npm init`)[cite: 10].
  * **Git & GitHub:** Controle de versão utilizando *Conventional Commits* (`feat`, `fix`, `refactor`, `style`, `chore`)[cite: 10, 12].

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