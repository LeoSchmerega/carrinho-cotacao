# Carrinho de Cotação – Induslab

Protótipo de interface do **carrinho de cotação** do site da [Induslab](https://www.induslab.com.br), distribuidora de produtos para laboratório com matriz em Londrina (PR).

O objetivo é definir e aprovar o visual do carrinho antes da implementação na loja Magento 2, que é gerida pela Bis2Bis.

---

## 1. Contexto

O site da Induslab **não vende com preço nem permite compra direta**. Os equipamentos e insumos de laboratório têm preço que varia com a quantidade, o frete, a região e as condições comerciais de cada cliente. Por isso, o cliente usa a loja para:

1. navegar pelo catálogo e escolher os produtos;
2. adicionar os produtos a um **carrinho de cotação**;
3. enviar o pedido de orçamento;
4. receber da equipe comercial uma **proposta por e-mail**, com preço, prazo e condições.

Na loja, esse fluxo funciona com o módulo **Cart2Quote**, que substitui o carrinho de compras padrão do Magento.

### Problema

O carrinho de cotação atual segue o visual padrão do módulo: parece um carrinho de compras com os preços removidos e não deixa claro para o cliente que ele está **pedindo um orçamento**, e não comprando.

### Proposta

Um carrinho próprio para cotação, que:

- destaca o produto, o **SKU** e a **quantidade**, que é o que a equipe precisa para orçar;
- não mostra nenhum campo de preço;
- deixa claro que o próximo passo é **solicitar o orçamento**;
- segue a identidade visual da nova home (Projeto 3, azul dominante).

---

## 2. Escopo deste protótipo

| Incluído | Fora do escopo |
|---|---|
| Layout do painel "Minha cotação" | Lógica de quantidade e remoção (JS) |
| Estados de hover (item, lixeira, botão) | Integração com Magento / Cart2Quote |
| Responsivo (mobile e desktop) | Formulário de dados do cliente (próxima etapa) |
| 2 produtos de exemplo | E-mails transacionais do Cart2Quote |

> É **HTML + CSS puro**, sem JavaScript. Os botões e os controles de quantidade são apenas visuais.

---

## 3. Estrutura de arquivos

```
/
├── index.html      # Marcação do painel
├── style.css       # Estilos (prefixo h3-)
├── README.md
└── img/
    ├── leitor-microplacas-victor-kira.png
    └── microscopio-panthera-e2-moticam-bti10.jpg
```

**Para visualizar:** abra a pasta no VS Code e rode o Live Server em `index.html`.

---

## 4. Anatomia da tela

```
┌─────────────────────────────────────┐
│ ←                                   │  Topo: voltar à navegação
│ Minha cotação                       │
│ 2 produtos · 3 unidades             │  Resumo
│                                     │
│ ┌─────────────────────────────────┐ │
│ │ [foto]  Nome do produto         │ │  Item (cartão)
│ │         Marca · descrição   [x] │ │  [x] = lixeira
│ │         SKU IN10000000          │ │
│ │         −  1  +                 │ │  Quantidade
│ └─────────────────────────────────┘ │
│ ┌─────────────────────────────────┐ │
│ │ [foto]  ...                 [x] │ │
│ │         −  2  +                 │ │
│ └─────────────────────────────────┘ │
│        + Adicionar mais produtos    │
│ ─────────────────────────────────── │
│ Total na cotação  [Solicitar orçam.]│  Rodapé + CTA
│ 3 unidades                          │
└─────────────────────────────────────┘
```

### Dados de cada item

| Campo | Origem prevista no Magento | Observação |
|---|---|---|
| Foto | Imagem base do produto | Padrão do site: 800×800, fundo branco (as fotos de exemplo deste protótipo não seguem esse tamanho) |
| Nome | Nome do produto | Até 2 linhas, depois corta com reticências |
| Marca · descrição | Atributo de marca + texto curto | 1 linha, corta com reticências |
| SKU | SKU do produto | Fonte monoespaçada, destaque em azul |
| Quantidade | Quantidade do item na cotação | Controles `−` e `+`, abaixo do SKU |
| Remover | Ação de excluir item da cotação | Lixeira pequena, à direita do cartão |

### Produtos de exemplo

| Produto | Marca | SKU |
|---|---|---|
| Leitor de Microplacas VICTOR Kira | Revvity | IN10000000 |
| Microscópio Panthera E2 com Moticam BTI10 | Motic | C2+BMH4000X |

---

## 5. Decisões de design

- **Sem preço em nenhum lugar.** No lugar do valor fica o **SKU**, que é a referência usada pela equipe comercial.
- **O total é em unidades**, não em reais.
- **Botão "Solicitar orçamento".** O verbo deixa claro que é um pedido, não uma compra. Alternativas avaliadas: "Pedir orçamento", "Enviar cotação", "Continuar para seus dados". Não foram usados "Cotar" (vago) nem "Ir para orçamento" (parece só navegação).
- **A lixeira é discreta** (cinza, vermelha só no hover), para remover um item não competir com o botão principal.
- **O hover não move nem esconde conteúdo.** O cartão inteiro ganha destaque, sem deslizar e sem cortar a foto.
- **Painel estreito (máx. 420px).** Funciona como página no celular e pode virar um mini-carrinho lateral (gaveta) no desktop.

---

## 6. Especificações técnicas

### Tecnologias
- HTML5 semântico (`main`, `section`, `header`, `ul/li`, `footer`)
- CSS3: Grid, Flexbox, `transition`, `transform`, `-webkit-line-clamp`
- Ícones em **SVG inline** (sem biblioteca externa nem fonte de ícones)
- Sem dependências, sem build e sem JavaScript

### Convenção de nomes
- Prefixo **`h3-`** em todas as classes, para não conflitar com o tema Magento nem com os outros protótipos (`ind-`, `h2-`).
- Padrão no estilo BEM: `bloco__elemento`. Variações seguiriam `bloco--variação`, mas ainda não há nenhuma neste protótipo.

| Classe | Função |
|---|---|
| `.h3-cart-page` | Fundo da página, centraliza o painel |
| `.h3-cart` | Painel (máx. 420px, raio 32px, sombra) |
| `.h3-cart__top` / `__icon` | Topo e botão de voltar |
| `.h3-cart__title` / `__sub` | Título e resumo |
| `.h3-cart__list` | Lista de itens |
| `.h3-cart-item` / `__card` | Item e cartão (grid: foto · info e qtd · lixeira) |
| `.h3-cart-item__img` / `__info` / `__name` / `__desc` / `__sku` | Conteúdo do item |
| `.h3-cart-qty` | Controle de quantidade |
| `.h3-cart-item__remove` | Botão remover |
| `.h3-cart__more` | Link "Adicionar mais produtos" |
| `.h3-cart__foot` / `__bar` / `__total` / `__cta` | Rodapé, total e botão principal |

### Paleta

| Token | Cor | Uso |
|---|---|---|
| 900 | `#16264D` | Botão principal, título |
| 700 | `#1F3466` | SKU |
| 600 | `#2F4A8B` | Cor principal, hover do botão, links |
| 300 | `#9FB3E0` | Contorno do item no hover |
| 100 | `#E8EDF7` | Fundo da página |
| 75 | `#EEF2FA` | Hover dos botões de quantidade |
| 50 | `#F4F6FA` | Fundo dos cartões |
| Texto | `#374151` / `#1F2937` / `#6B7280` | Corpo / títulos / secundário |
| Borda | `#E3E6EC` | Divisores |
| Erro | `#C62828` / `#FDECEC` | Hover da lixeira |

**Fonte:** Arial, Helvetica, sans-serif (padrão do site, sem web font).

### Estados de interação (só CSS)

| Elemento | Estado | Efeito |
|---|---|---|
| Cartão do item | `:hover` | Fundo branco + contorno interno de 1,5px `#9FB3E0` + sombra suave |
| Lixeira | `:hover` | Ícone `#C62828`, fundo `#FDECEC` |
| Botão principal | `:hover` | `scale(1.04)` + fundo `#2F4A8B` + sombra |
| Botões de quantidade | `:hover` | Fundo `#EEF2FA`, cor `#2F4A8B` |

### Responsividade
- Painel fluido até 420px.
- Até **440px**: foto de 64px e espaçamentos menores no cartão.
- Até **380px**: painel com menos espaçamento interno, raio de 24px e espaço de 8px entre as colunas do cartão.
- Testado em larguras de 380px, 420px e no desktop.

### Acessibilidade
- Botões e links de ícone com `aria-label` ("Voltar", "Diminuir", "Aumentar", "Remover item").
- SVGs decorativos com `aria-hidden="true"`.
- Imagens com `alt` descritivo.
- Contraste AA atendido no título, nome, SKU, link e botão principal (texto branco sobre `#16264D`, 14,8:1). **Exceção:** a descrição do item (`#6B7280` sobre o fundo do cartão `#F4F6FA`, 12px) fica em 4,47:1, um pouco abaixo dos 4,5:1 exigidos; sobre fundo branco (hover) chega a 4,83:1.
- Elementos clicáveis com `<button>` ou `<a>` (não com `div`).

---

## 7. Notas para implementação (Bis2Bis)

1. **Template:** aplicar a marcação no template do carrinho de cotação do Cart2Quote, substituindo o layout padrão e mantendo as ações nativas do módulo (atualizar quantidade, remover item, enviar cotação).
2. **CSS:** incluir o `style.css` no tema, ou incorporar ao LESS do tema mantendo o prefixo `h3-`.
3. **Quantidade:** os botões `−`/`+` devem atualizar a quantidade do item pelo mecanismo do próprio Cart2Quote. Precisa de JS para isso.
4. **Remover:** ligar a lixeira à ação de remover item do módulo, com confirmação ou opção de desfazer.
5. **Botão "Solicitar orçamento":** leva para a etapa de dados do cliente / envio da cotação do Cart2Quote.
6. **Carrinho vazio:** criar o estado vazio (mensagem + link para o catálogo). Não está neste protótipo.
7. **Cor do tema:** alinhar a cor principal do tema (`#3762AB`) para `#2F4A8B`, conforme pendência já aberta.

---

## 8. Próximos passos

- [ ] Aprovar o layout com a direção
- [ ] Definir o texto final do botão
- [ ] Desenhar o estado de carrinho vazio
- [ ] Decidir sobre o mini-carrinho lateral (gaveta) no desktop
- [ ] Desenhar a etapa seguinte (dados do cliente)
- [ ] Repassar para implementação na Bis2Bis

---

**Induslab** · 0800 444 0009 · [induslab.com.br](https://www.induslab.com.br)
