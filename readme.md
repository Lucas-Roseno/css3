# 🎨 Estudo e Prática de CSS3

![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white) ![Status](https://img.shields.io/badge/Status-Em_Desenvolvimento-yellow?style=for-the-badge)

Bem-vindo à secção do repositório dedicada ao **CSS3**. Aqui encontras a evolução da estilização das páginas web, desde o uso de estilos em linha (*inline*) até à organização profissional com folhas de estilo externas, seletores avançados e o modelo de caixa (*box model*).

---

## 🚀 Projetos de Destaque

Estes projetos demonstram a aplicação prática de diferentes métodos de inserção de CSS e a estruturação de layouts.

### 1. 🛍️ Clone Americanas (CSS Externo e Seletores)
**Arquivos:** `css3/index-americanas.html` & `css3/celulares-americanas.html`
Simulação da página inicial e de categoria de uma loja, focada na reutilização de código.
- **Conceitos:** Uso de **Folhas de Estilo Externas** (`<link>`) para manter a consistência visual entre múltiplas páginas.
- **Técnicas:** Aplicação de **IDs** (`#topo`, `#promocao`) para elementos únicos e **Classes** (`.destaque`) para estilizar grupos de produtos repetidos.

### 2. 📱 Detalhes do Produto - iPhone (CSS Interno)
**Arquivo:** `css3/desafio-aula50.html`
Uma página de detalhes de produto focada na apresentação visual.
- **Conceitos:** Uso de **CSS Interno** (`<style>`) para formatações específicas de uma única página.
- **Estilização:** Bordas personalizadas, manipulação de fontes (`font-family`) e espaçamento do corpo da página.

### 3. 🏷️ Clone Magalu (CSS Inline)
**Arquivo:** `css3/magalu.html`
Um exercício introdutório simulando um layout de e-commerce.
- **Conceitos:** Aplicação de **CSS Inline** (atributo `style=""`) diretamente nas tags HTML.
- **Objetivo:** Compreender a precedência de estilos e fazer ajustes rápidos de cores de fundo e texto para criar faixas visuais (cabeçalho, banner, rodapé).

---

## 📂 Descrição dos Arquivos e Aprendizados

Abaixo, os exercícios divididos pelos fundamentos teóricos do CSS aplicados:

### 📦 Box Model (Modelo de Caixa)
O conceito fundamental de layout no CSS.
* **`css3/modelo-caixa.html`**: Explicação prática e visual de como funcionam as propriedades `border` (borda), `padding` (espaçamento interno) e `margin` (espaçamento externo).
* **`css3/margin-padding.html`**: Testes de espaçamento para compreender o distanciamento entre elementos.

### 🎯 Seletores e Especificidade
* **`css3/classe-id-exercicio.html`**: Exercício focado na diferença hierárquica entre **IDs** (identificadores únicos) e **Classes** (grupos de elementos). Demonstra como selecionar e estilizar cursos e rodapés de forma independente.

### 📏 Unidades de Medida
* **`css3/unidades-medidas/`**: Pasta dedicada ao estudo de unidades absolutas e relativas:
    * `px`: Pixeis (absoluto).
    * `%`: Porcentagem (relativo ao pai).
    * `em` / `rem`: Relativos ao tamanho da fonte.
    * `vw` / `vh`: Relativos ao tamanho da janela de visualização (*viewport*).

### 🧱 Estrutura e Tags de Agrupamento
* **`css3/div-span.html`**: Diferença entre elementos de bloco (`<div>`) e elementos de linha (`<span>`) e como o CSS se comporta em cada um.
* **`css3/bordas.html`**: Estudo aprofundado de estilos, espessuras e cores de bordas.

---

## 🛠️ Tecnologias Utilizadas

* **CSS3**:
    * **Seletores**: Classes, IDs, Tags.
    * **Inserção**: Inline, Interno e Externo.
    * **Propriedades**: Background, Color, Border, Margin, Padding, Font-family.
* **HTML5**: Estruturação semântica para receber os estilos.

---

## 💻 Como Executar

1.  Clone este repositório.
2.  Navegue até a pasta `css3/`.
3.  Abra qualquer arquivo `.html` (ex: `index-americanas.html`) no seu navegador.
4.  Para ver o código CSS externo, consulte a pasta `css3/css/`.

---

<div align="center">
    <sub>Estudo de Estilização e Design Web com CSS3.</sub>
</div>