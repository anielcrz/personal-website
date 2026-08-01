---
title: Guia Markdown para Posts
date: 2024/01/15
description: Como escrever e editar posts usando Markdown
tag: tutorial
author: Aniel Cruz
---

# 📝 Guia Completo de Markdown para Posts do Blog

Este post serve como referência para criar e editar conteúdo no blog usando Markdown.

## O que é Markdown?

Markdown é uma linguagem de marcação leve que permite formatar texto de forma simples e legível. É amplamente utilizado em blogs, documentação e repositórios Git.

## Estrutura de um Post

Cada post deve começar com um **frontmatter** (metadados) entre traços:

```yaml
---
title: Título do Post
date: 2024/01/15
description: Breve descrição do post
tag: categoria
author: Seu Nome
---
```

## Formatação Básica

### Títulos

Use `#` para títulos. Quanto mais `#`, menor o nível do título:

```markdown
# Título Principal (H1)
## Subtítulo (H2)
### Seção (H3)
#### Subseção (H4)
```

### Ênfase

```markdown
**Texto em negrito** ou __também assim__
*Texto em itálico* ou _assim também_
~~Texto riscado~~
***Negrito e itálico***
```

**Resultado:**
- **Texto em negrito**
- *Texto em itálico*
- ~~Texto riscado~~

### Listas

#### Listas não ordenadas
```markdown
- Item 1
- Item 2
  - Subitem 2.1
  - Subitem 2.2
- Item 3
```

#### Listas ordenadas
```markdown
1. Primeiro item
2. Segundo item
3. Terceiro item
```

### Links e Imagens

```markdown
[Texto do link](https://exemplo.com)

![Texto alternativo](/caminho/da/imagem.jpg)
```

### Código

#### Inline
Use crases simples: `` `código` ``

#### Blocos de código
Use três crases com a linguagem:

```javascript
// JavaScript
const nome = "Aniel";
console.log(`Olá, ${nome}!`);
```

```python
# Python
def saudacao(nome):
    return f"Olá, {nome}!"
```

```typescript
// TypeScript
interface Usuario {
  nome: string;
  idade: number;
}
```

### Citações

```markdown
> Esta é uma citação em bloco.
> Pode ter múltiplas linhas.
>
> — Autor da frase
```

> Esta é uma citação em bloco.
> Pode ter múltiplas linhas.
>
> — Autor da frase

### Tabelas

```markdown
| Coluna 1 | Coluna 2 | Coluna 3 |
|----------|----------|----------|
| Dado 1   | Dado 2   | Dado 3   |
| Dado 4   | Dado 5   | Dado 6   |
```

| Coluna 1 | Coluna 2 | Coluna 3 |
|----------|----------|----------|
| Dado 1   | Dado 2   | Dado 3   |
| Dado 4   | Dado 5   | Dado 6   |

### Linhas Horizontais

Use três ou mais traços, asteriscos ou underlines:

```markdown
---
***
___
```

---

## Dicas para Posts de Qualidade

1. **Título chamativo**: Deve resumir bem o conteúdo
2. **Descrição clara**: Ajuda na indexação e SEO
3. **Estrutura organizada**: Use subtítulos para dividir seções
4. **Exemplos práticos**: Inclua códigos e exemplos reais
5. **Imagens**: Ilustre conceitos quando possível
6. **Links relevantes**: Referencie fontes e materiais complementares

## Tags Disponíveis

Use tags para categorizar seus posts:

- `tutorial` - Passo a passo e guias
- `geral` - Assuntos diversos
- `tecnologia` - Novidades tech
- `carreira` - Desenvolvimento profissional
- `projeto` - Apresentações de projetos

## Próximos Passos

Agora que você conhece o básico de Markdown, pode:

1. ✏️ Editar este post para praticar
2. 📄 Criar um novo arquivo `.md` em `/pages/posts/`
3. 🚀 Publicar seu primeiro artigo original

Bora escrever! 🎉
