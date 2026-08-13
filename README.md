# Aula01 - Variáveis

**Nome:** _(coloque seu nome aqui)_
**Matéria:** _(coloque a matéria aqui)_
**Data:** _(coloque a data aqui)_

---

## 📘 Manual de Markdown (.md)

Este arquivo serve como guia rápido de formatação em Markdown, além de conter as informações do projeto acima.

### 1. Títulos

Use `#` para criar títulos. Quanto mais `#`, menor o título.

```markdown
# Título 1
## Título 2
### Título 3
#### Título 4
```

### 2. Texto em negrito, itálico e riscado

```markdown
**negrito**
*itálico*
***negrito e itálico***
~~riscado~~
```

Resultado: **negrito**, *itálico*, ***negrito e itálico***, ~~riscado~~

### 3. Listas

**Lista não ordenada:**
```markdown
- Item 1
- Item 2
  - Subitem 2.1
- Item 3
```

**Lista ordenada:**
```markdown
1. Primeiro item
2. Segundo item
3. Terceiro item
```

**Lista de tarefas:**
```markdown
- [x] Tarefa concluída
- [ ] Tarefa pendente
```

### 4. Links

```markdown
[Texto do link](https://www.exemplo.com)
```

### 5. Imagens

```markdown
![Texto alternativo](caminho-ou-url-da-imagem.png)
```

### 6. Citações (blockquote)

```markdown
> Esta é uma citação.
> Pode ter várias linhas.
```

> Exemplo de citação renderizada.

### 7. Código

**Código inline:** use crase simples: \`variavel = 10\`

**Bloco de código** (com destaque de sintaxe, indicando a linguagem após as três crases):

````markdown
```python
variavel = 10
print(variavel)
```
````

### 8. Tabelas

```markdown
| Coluna 1 | Coluna 2 | Coluna 3 |
|----------|----------|----------|
| Dado A   | Dado B   | Dado C   |
| Dado D   | Dado E   | Dado F   |
```

Resultado:

| Coluna 1 | Coluna 2 | Coluna 3 |
|----------|----------|----------|
| Dado A   | Dado B   | Dado C   |
| Dado D   | Dado E   | Dado F   |

### 9. Linha horizontal

```markdown
---
```

### 10. Emojis

Podem ser usados diretamente ou pelo código `:nome_do_emoji:` (depende da plataforma): 🚀 ✅ 💡 📌

---

## 🎞️ Exemplo de GIF

```markdown
![Exemplo de gif animado](https://media.giphy.com/media/xT0xeJpnrWC4XWblEk/giphy.gif)
```

![Exemplo de gif animado](https://media.giphy.com/media/xT0xeJpnrWC4XWblEk/giphy.gif)

> Basta trocar o link acima pela URL de qualquer gif (ex: do Giphy ou Tenor) para exibi-lo no seu README.

---

## ✏️ Exemplo de Desenho (diagrama Mermaid)

O Markdown também permite diagramas usando blocos de código `mermaid` (renderizados no GitHub e em vários editores):

````markdown
```mermaid
flowchart TD
    A[Início] --> B{Variável foi declarada?}
    B -- Sim --> C[Atribuir valor]
    B -- Não --> D[Declarar variável]
    D --> C
    C --> E[Usar variável no programa]
    E --> F[Fim]
```
````

```mermaid
flowchart TD
    A[Início] --> B{Variável foi declarada?}
    B -- Sim --> C[Atribuir valor]
    B -- Não --> D[Declarar variável]
    D --> C
    C --> E[Usar variável no programa]
    E --> F[Fim]
```

---

## 📌 Resumo rápido

| Elemento       | Sintaxe                  |
|----------------|---------------------------|
| Título         | `# Título`                |
| Negrito        | `**texto**`               |
| Itálico        | `*texto*`                 |
| Lista          | `- item`                  |
| Link           | `[texto](url)`            |
| Imagem         | `![alt](url)`             |
| Código inline  | `` `código` ``            |
| Bloco de código| ` ```linguagem `          |
| Citação        | `> texto`                 |
| Tabela         | `\| col \| col \|`        |
| Linha divisória| `---`                     |
