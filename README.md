# Website — Menu de navegação

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css&logoColor=white) ![Status](https://img.shields.io/badge/Status-Laborat%C3%B3rio-334155?style=flat-square)

## Visão geral

Laboratório de HTML e CSS para praticar a construção de cabeçalho, navegação horizontal, submenu em dropdown e rodapé de uma interface web.

## Funcionalidades implementadas

- Cabeçalho com logotipo textual e Flexbox.
- Menu horizontal com submenu de produtos.
- Exibição do dropdown por hover, sem JavaScript.
- Rodapé e estilos de interação.

## Arquitetura

```mermaid
flowchart LR
    A[Navegador] --> B[index.html]
    B --> C[CSS]
    C --> D[Interface]
```

Aplicação estática executada no navegador, sem servidor de aplicação próprio ou banco de dados.

## Estrutura

```text
index.html
css/style.css
```

## Como executar

Pré-requisitos: Git e navegador moderno.

```bash
git clone https://github.com/LeonardoSantos01/website.github.io.git
cd website.github.io
```

Abra o arquivo `index.html` no navegador. Não há etapa de instalação ou build. Recursos externos, quando utilizados, exigem conexão à internet.

## Limitações conhecidas

- Links são demonstrativos (`#`).
- A navegação depende de hover e não está validada para toque ou teclado.
- A tag viewport precisa de correção; a responsividade não foi confirmada.

## Validação manual

Abra a página, confira o carregamento dos estilos, redimensione a janela e teste os elementos interativos. Não há suíte automatizada identificada; a execução visual não foi validada nesta revisão.

## Roadmap

- [ ] Corrigir viewport e adaptar o menu para telas pequenas.
- [ ] Implementar foco por teclado e estados acessíveis.
- [ ] Adicionar destinos reais aos links.

## Responsável pelo repositório

[Leonardo Santos](https://github.com/LeonardoSantos01) · Projeto de estudo.

Nenhuma licença explícita foi identificada na raiz; consulte os direitos dos materiais antes de reutilizá-los.
