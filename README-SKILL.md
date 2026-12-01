---
name: readme-generator
description: >-
  Gera e padroniza arquivos README.md profissionais, visuais e completos em português (pt-BR),
  seguindo estrutura fixa com cabeçalho centralizado, badges, prévia em mockup de celular (para apps mobile)
  ou captura de tela, seções técnicas com tabelas, arquitetura, estrutura do projeto, autores e licença.
  Use sempre que o usuário pedir para criar, reescrever, melhorar ou padronizar um README.md.
---

# Guia e Padrão para Geração de `README.md`

Sempre que o usuário pedir para criar, reescrever ou padronizar o `README.md` de um projeto, siga rigorosamente a estrutura, a estética e as regras de verificação desta skill.

---

## 🔍 1. Regra de Ouro: Inspecionar Antes de Escrever

Nunca invente funcionalidades, versões, comandos, rotas, tabelas, cores ou arquivos. Antes de redigir o `README.md`, inspecione no repositório:

1. **Identidade e metadados:** `package.json`, `app.json` / `eas.json` / `pubspec.yaml` / `pom.xml`, `LICENSE` e `git remote -v` (para URL correta no `git clone`).
2. **Funcionalidades e validações reais:** arquivos de rotas/telas, validações, constantes, modelos de banco ou endpoints da API.
3. **Identidade visual real:** arquivo de tema (`theme.ts`, `global.css`, `tailwind.config.*`, variáveis CSS) para extrair os hexadecimais exatos.
4. **Estrutura real de pastas:** listagem real dos arquivos versionados/existentes (sem citar pastas já removidas ou que não existem).
5. **Assets visuais existentes:** logo/ícone do app e capturas de tela disponíveis (ex.: `assets/`, `.github/`).

---

## 🧱 2. Estrutura Obrigatória e Ordem das Seções

Mantenha a ordem abaixo, adaptando apenas os blocos específicos do domínio do projeto (ex.: banco local vs. API back-end).

### 1) Cabeçalho Centralizado (`<div align="center">`)

Deve conter exatamente nesta sequência:

1. **Logo do projeto:** `<img src="..." alt="Logo do ..." width="120">` (use `width="100"`–`"140"` para ícones quadrados/redondos e `"200"`–`"240"` para logos horizontais).
   - **Regra do GitHub:** o GitHub remove atributos `style="..."` (como `border-radius` e `box-shadow`) no Markdown. Se o ícone original for quadrado (ex.: ícone Android) e ficar melhor arredondado no README, gere uma versão PNG arredondada com fundo transparente em `.github/logo-<projeto>.png` e **não** altere o ícone original do app.
2. **Título:** `<h1>Nome do Projeto</h1>` (ou `<h1>Nome — Subtítulo curto</h1>`).
3. **Frase de destaque em negrito:** `<p><strong>Uma frase direta explicando o valor principal do projeto.</strong></p>`
4. **Descrição sucinta:** `<p>Parágrafo curto explicando o que o sistema faz, principais tecnologias usadas e o motivo/problema que resolve.</p>`
5. **Badges (`for-the-badge`):** use `https://img.shields.io/badge/...?style=for-the-badge&logo=...&logoColor=white` para as tecnologias principais, plataforma e recursos de destaque (entre 4 e 6 badges).
6. **Navegação por âncoras:** links internos separados por `&bull;` para as seções principais (`Sobre`, `Funcionalidades`, `Tecnologias`, `Como executar`, `Estrutura`, `Autor`), conferindo sempre se o slug corresponde ao título com emoji (`## 📍 Sobre o projeto` → `#-sobre-o-projeto`).
7. **Divisor:** `---` logo após fechar `</div>`.

---

### 2) Prévia Visual em Destaque (`<p align="center">`)

Logo abaixo do `---` inicial, exiba a imagem principal do projeto centralizada:

- **Projetos Mobile (React Native, Expo, Flutter, Android/iOS):**
  - Se houver captura de tela do app, gere uma imagem PNG com a captura **emoldurada dentro de um celular simulado** (fundo transparente, cantos arredondados, barra de status discreta, câmera frontal, barra de gestos inferior e sombra suave) salva em `.github/tela-principal-celular.png`.
  - Exiba com `<img src=".github/tela-principal-celular.png" alt="Tela inicial do aplicativo ... exibida em um celular simulado" width="320">` (`width` entre `300` e `340`).
  - Se tiver Python/Node/Chrome/Edge disponíveis no ambiente, você pode gerar o PNG com fundo transparente via Chromium headless (`--headless --default-background-color=00000000 --force-device-scale-factor=2 --screenshot=...`) envolvendo a captura real sem cortá-la nem distorcer a proporção.
- **Projetos Web / Desktop:**
  - Exiba a captura limpa (preferencialmente em `.github/telaPrincipal.png`) com `width="700"` a `"100%"`.

---

### 3) `## 📍 Sobre o projeto` + `### Objetivos`

- 1 ou 2 parágrafos curtos explicando o contexto, o público-alvo, o problema resolvido e a abordagem técnica (ex.: offline-first, sem framework, arquitetura cliente-servidor).
- Subseção `### Objetivos` com 4 a 6 bullet points começando com verbos no infinitivo (`Substituir...`, `Garantir...`, `Facilitar...`), terminados com `;` e ponto final apenas no último item.

---

### 4) `## ✨ Funcionalidades`

- Divida em subseções `###` por **tela**, **módulo** ou **área funcional** (ex.: `### Painel inicial (Início)`, `### Listagem, busca e filtros`, `### Backup e planilhas`).
- Use listas objetivas destacando conceitos-chave em **negrito**.

---

### 5) `## 🛠️ Tecnologias utilizadas`

Tabela Markdown com exatamente duas colunas:

```markdown
| Tecnologia | Utilização |
| --- | --- |
| **Nome da Tecnologia** | Papel concreto no projeto |
```

Inclua nota em citação (`> ...`) abaixo da tabela caso alguma biblioteca/fonte dependa de internet ou CDN.

---

### 6) `## 🚀 Como executar`

Sempre estruturada em subseções claras:

- `### Pré-requisitos` (versões/ferramentas necessárias: Node.js, Git, JDK, Expo Go, etc.)
- `### 1. Clone o repositório` (usando a URL real do `git remote` quando existir)
- `### 2. Instale as dependências` (ou configure o servidor/variáveis de ambiente)
- `### 3. Inicie o projeto` (comando principal + URL/forma de abrir)
- `### 4. Verificações e build` (opcional: comandos de lint, typecheck, testes e build de produção/APK)

---

### 7) `## 🧩 Como o projeto funciona`

- Breve explicação da separação de camadas/responsabilidades do código.
- Um **diagrama em bloco ```` ```text ````** mostrando de forma visual o fluxo entre entrada/rotas, módulos de negócio e armazenamento/API.

---

### 8) Seções Técnicas do Projeto (incluir o que se aplicar)

Escolha e preencha com dados reais do código:

- `## 🧪 Regras de validação`: tabela `| Campo | Regra |` para projetos com formulários ou regras de negócio rígidas.
- `## 💾 Persistência dos dados` (ou `## 🔌 Endpoints da API`): tabela detalhando tabelas SQLite / chaves de `localStorage` / endpoints REST + callout `> [!IMPORTANT]` ou `> [!NOTE]` sobre backups, segurança ou limitações locais.
- `## 🎨 Identidade visual`: tabela `| Token | Hexadecimal | Uso principal |` com as cores reais do tema/CSS.

---

### 9) `## 📁 Estrutura do projeto`

Árvore de diretórios em bloco ```` ```text ```` contendo apenas pastas e arquivos relevantes **que realmente existem**, com comentários breves alinhados à direita:

```text
nome-do-projeto/
├── .github/                              # Imagens e mockups exibidos no README
├── src/                                  # Código-fonte principal
│   └── ...
├── LICENSE                               # Licença do projeto
└── README.md
```

---

### 10) Seções Finais: Autor(es), Contribuição (quando aplicável), Licença e Rodapé

- `## 👤 Autor` (ou `## 👥 Autores`): lista com link direto para o GitHub de quem desenvolveu (`- [Nome](https://github.com/usuario)`).
- `## 🤝 Como contribuir` *(opcional — incluir quando o repositório for aberto a contribuições ou em equipe)*: passo a passo curto de fork, branch (`feature/...`), commit padronizado e Pull Request.
- `## 📄 Licença`: referência explícita à licença do projeto (ex.: MIT com link `[LICENSE](LICENSE)`), ou aviso claro caso não haja arquivo de licença.
- **Rodapé centralizado** após `---`:

```markdown
---

<div align="center">
  Feito com 💚 em [Tecnologia Principal].
</div>
```

---

## 🎨 3. Regras de Estilo e Qualidade Visual

- **Idioma:** Português do Brasil (`pt-BR`), claro, técnico na medida certa e sem floreios genéricos.
- **Emojis nos títulos `##`:** use exatamente 1 emoji semântico antes do texto nos títulos principais (`## 📍`, `## ✨`, `## 🛠️`, `## 🚀`, `## 🧩`, `## 🧪`, `## 💾`, `## 🎨`, `## 📁`, `## 👤`/`## 👥`, `## 🤝`, `## 📄`) para manter identidade visual uniforme entre todos os repositórios, e **sem emojis** nos subtítulos `###`.
- **Alertas do GitHub:** use `> [!IMPORTANT]` ou `> [!NOTE]` quando houver avisos críticos (ex.: persistência apenas local, necessidade de servidor HTTP, riscos de perda de dados ao desinstalar).
- **Zero CSS quebrado:** nunca confie em `style="..."` em HTML dentro do `README.md` (o sanitizador do GitHub descarta estilos inline). Use apenas atributos HTML suportados pelo GitHub (`align="center"`, `width="..."`, `alt="..."`, `src="..."`, `href="..."`).
- **Links de âncora válidos:** confira todas as âncoras do menu superior. No GitHub, `## 📍 Sobre o projeto` vira `#-sobre-o-projeto` (emoji removido mantém o hífen inicial após o espaço).

---

## 📋 4. Checklist Final Antes de Entregar

Antes de concluir o `README.md`, verifique:

- [ ] Todas as âncoras do cabeçalho apontam exatamente para os respectivos `##` do documento?
- [ ] Todos os caminhos de imagem (`.github/...`, `assets/...`) existem de fato no repositório?
- [ ] Em app mobile com captura de tela, a imagem está dentro de um celular simulado com fundo transparente?
- [ ] Se a logo original era quadrada e pedia cantos arredondados, foi gerado um PNG arredondado em `.github/` sem modificar o asset do app?
- [ ] Todos os comandos (`git clone`, `install`, `start`, `lint`, `build`), nomes de arquivos, regras de validação, tabelas e cores foram conferidos diretamente no código?
- [ ] A árvore de estrutura reflete o estado atual do repositório após limpezas/alterações?

---

## 📝 5. Modelo Base de Referência

````markdown
<div align="center">
  <img src=".github/logo-projeto.png" alt="Logo do Projeto" width="120">

  <h1>Nome do Projeto</h1>

  <p><strong>Frase de impacto resumindo o propósito da aplicação.</strong></p>

  <p>Descrição curta explicando o que o projeto faz, com quais tecnologias foi construído e por que foi criado.</p>

  <p>
    <img alt="Tech 1" src="https://img.shields.io/badge/Tech_1-000000?style=for-the-badge&logo=react&logoColor=white">
    <img alt="Tech 2" src="https://img.shields.io/badge/Tech_2-3178C6?style=for-the-badge&logo=typescript&logoColor=white">
  </p>

  <p>
    <a href="#-sobre-o-projeto">Sobre</a> &bull;
    <a href="#-funcionalidades">Funcionalidades</a> &bull;
    <a href="#-tecnologias-utilizadas">Tecnologias</a> &bull;
    <a href="#-como-executar">Como executar</a> &bull;
    <a href="#-estrutura-do-projeto">Estrutura</a> &bull;
    <a href="#-autor">Autor</a>
  </p>
</div>

---

<p align="center">
  <img src=".github/tela-principal-celular.png" alt="Prévia da tela principal do projeto" width="320">
</p>

## 📍 Sobre o projeto

Descrição do contexto e da solução.

### Objetivos

- Objetivo 1;
- objetivo 2;
- objetivo 3.

## ✨ Funcionalidades

### Módulo / Tela principal

- Funcionalidade 1;
- funcionalidade 2.

## 🛠️ Tecnologias utilizadas

| Tecnologia | Utilização |
| --- | --- |
| **Tecnologia** | Descrição de uso |

## 🚀 Como executar

### Pré-requisitos

- Pré-requisito 1;
- pré-requisito 2.

### 1. Clone o repositório

```bash
git clone https://github.com/usuario/repositorio.git
cd repositorio
```

### 2. Instale as dependências

```bash
npm install
```

### 3. Inicie o projeto

```bash
npm start
```

## 🧩 Como o projeto funciona

```text
Entrada / Rotas
  └── Camada de Domínio / Serviços ──► Banco / API
```

## 🧪 Regras de validação

| Campo | Regra |
| --- | --- |
| **Campo** | Regra aplicada |

## 💾 Persistência dos dados

| Tabela / Chave | Finalidade |
| --- | --- |
| `tabela` | Descrição |

> [!IMPORTANT]
> Observação crítica sobre armazenamento ou ambiente.

## 🎨 Identidade visual

| Token | Hexadecimal | Uso principal |
| --- | --- | --- |
| `primary` | `#000000` | Uso principal |

## 📁 Estrutura do projeto

```text
repositorio/
├── .github/
├── src/
└── README.md
```

## 👤 Autor

Desenvolvido por:

- [Seu Nome](https://github.com/usuario)

## 📄 Licença

Este projeto está sob a licença **MIT** — veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

<div align="center">
  Feito com 💚 em [Tecnologia Principal].
</div>
````
