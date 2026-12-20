# Tabela de Comparação de Planos de Assinatura

Projeto prático de **HTML5** e **CSS3** focado na construção de tabelas comparativas semânticas, listas curtas dentro de células, rodapé com botões de ação e destaque visual em uma coluna específica, sem adaptação responsiva.

## Sobre o projeto

Este projeto foi desenvolvido como parte de um percurso prático de front-end para consolidar o uso avançado de tabelas (`<thead>`, `<tbody>`, `<tfoot>`, `<th>` e `<td>`) e a combinação com listas (`<ul>`). A página apresenta uma comparação entre os planos **Básico**, **Pro** (em destaque) e **Empresa**, incluindo valores mensais, usuários, benefícios e botões de contratação.

## Funcionalidades e destaques técnicos

- **Estrutura tabular completa:** utilização de `<table>`, `<thead>`, `<tbody>`, `<tfoot>`, `<tr>`, `<th>` (com `scope="col"` e `scope="row"`) e `<td>`.
- **Listas em células:** benefícios organizados com `<ul>` sem margens ou recuos extras para manter o alinhamento interno.
- **Coluna em destaque:** classe `.destaque` aplicada ao **Plano Pro** com fundo azul claro, bordas realçadas e botão principal.
- **Layout fixo sem responsividade:** estrutura pensada para visualização em desktop com `border-collapse: collapse`.

## Estrutura de arquivos

```text
comparacao-planos/
├── index.html
├── style.css
└── README.md
