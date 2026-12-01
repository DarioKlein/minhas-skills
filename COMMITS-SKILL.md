---
name: conventional-commits
description: >-
  Recomenda mensagens de commit formatadas estritamente seguindo o Conventional Commits,
  organizadas por escopo e especificando exatamente os arquivos que devem ser adicionados via 'git add'.
---

# Guia e Regras para Recomendação de Commits (Conventional Commits)

Quando o usuário pedir sugestões ou mensagens de commit (ex: "sugira os commits", "qual a mensagem de commit", "como comitar"), siga estritamente esta metodologia:

## 📋 Regras de Formatação das Respostas de Commit

1. **Inspeção do Estado Git**:
   - Sempre verifique os arquivos modificados e untracked rodando `git status` e `git diff`.
   - Agrupe as alterações por contexto ou escopo lógico (ex: `auth`, `layout`, `config`, `routes`).

2. **Detalhamento Obrigatório por Escopo/Bloco**:
   Para cada bloco de alterações sugerido, informe:
   - **O que foi feito**: Breve explicação humanizada das alterações.
   - **Comando `git add` exato**: Apontando exatamente para os arquivos específicos daquele bloco (evitando `git add .` desnecessário).
   - **Mensagem no padrão Conventional Commits**: `<tipo>(<escopo>): <descrição clara e objetiva em português>`.

3. **Tipos do Conventional Commits**:
   - `feat`: Nova funcionalidade para o usuário ou sistema.
   - `fix`: Correção de um bug.
   - `refactor`: Mudança no código que não altera funcionalidade nem corrige bug.
   - `style`: Ajustes visuais, CSS, formatação ou alinhamentos de layout.
   - `chore`: Alterações em configurações, build, dependências ou ferramentas.
   - `docs`: Alterações na documentação.

4. **Estrutura das Opções**:
   - Apresente **Commits Fracionados/Atômicos** (separados por escopo/arquivos).
   - Apresente a opção de **Commit Único** (caso o usuário prefira comitar tudo de uma vez).
   - Forneça o comando final `git push origin <branch>` ao término das sugestões.

---

## 💡 Modelo de Saída Esperado

### 🟢 Opção 1: Commits Fracionados/Atômicos (Recomendado)

#### 1️⃣ [Nome da Funcionalidade / Escopo 1]
> **O que foi feito:** Breve descrição da alteração realizada.

```bash
git add arquivo1.ts arquivo2.ts
git commit -m "feat(escopo1): descricao clara da mudanca"
```

#### 2️⃣ [Nome da Funcionalidade / Escopo 2]
> **O que foi feito:** Breve descrição da alteração realizada.

```bash
git add layout.html layout.css
git commit -m "style(layout): ajustar estrutura visual"
```

---

### 🔵 Opção 2: Commit Único

```bash
git add .
git commit -m "feat(escopo): descricao geral das alteracoes"
```

---

### 🚀 Enviar para o repositório remoto

```bash
git push origin <branch-atual>
```
