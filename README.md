# Carrinho de Cotação – Induslab

Protótipo de interface do **carrinho de cotação** do site da [Induslab](https://www.induslab.com.br), distribuidora de produtos para laboratório com matriz em Londrina (PR).

O objetivo é definir e aprovar o visual do carrinho e da página de cotação antes da implementação na loja Magento 2, que é gerida pela Bis2Bis.

---

## 1. Contexto

O site da Induslab **não vende com preço nem permite compra direta**. Os equipamentos e insumos de laboratório têm preço que varia com a quantidade, o frete, a região e as condições comerciais de cada cliente. Por isso, o cliente usa a loja para:

1. navegar pelo catálogo e escolher os produtos;
2. adicionar os produtos a um **carrinho de cotação**;
3. **com login feito**, revisar a cotação, informar os dados e enviar ao comercial;
4. receber da equipe comercial uma **proposta por e-mail**, com preço, frete, prazo e condições.

Na loja, esse fluxo funciona com o módulo **Cart2Quote**, que substitui o carrinho de compras padrão do Magento.

### Problema

O carrinho de cotação atual segue o visual padrão do módulo: parece um carrinho de compras com os preços removidos e não deixa claro para o cliente que ele está **pedindo um orçamento**, e não comprando.

### Proposta

Um carrinho próprio para cotação, que:

- destaca o produto, o **SKU** e a **quantidade**, que é o que a equipe precisa para orçar;
- não mostra nenhum campo de preço;
- separa a **revisão dos itens** do **preenchimento dos dados**, com as etapas visíveis;
- segue a identidade visual da nova home (Projeto 3, azul dominante).

### Fluxo

```
Mini-carrinho  ──"Ver cotação"──▶  Página de cotação  ──"Continuar"──▶  Formulário
carrinho.html                      cotacao.html                         (outro repositório)
```

| Etapa exibida ao cliente | Onde acontece | O que o cliente faz |
|---|---|---|
| (antes das etapas) | `carrinho.html` | Confere rapidamente o que adicionou |
| **1. Itens** | `cotacao.html` | Revisa produtos e quantidades |
| **2. Seus dados** | Formulário "Enviar cotação" | Informa identificação, entrega, faturamento e observações |
| **3. Envio ao comercial** | Formulário "Enviar cotação" | Envia o pedido, que segue para a equipe comercial |

O formulário é um protótipo separado: [formulario-de-cadastro-e-cotacao](https://leoschmerega.github.io/formulario-de-cadastro-e-cotacao/cotacao.html). A ligação é só um link: os itens da cotação e os dados do cliente ainda não são levados de uma página para a outra.

---

## 2. Escopo deste protótipo

| Incluído | Fora do escopo |
|---|---|
| Layout do mini-carrinho "Minha cotação" e da página de cotação | Lógica de quantidade e remoção (JS) |
| Estados de hover (item, lixeira, botão) | Integração com Magento / Cart2Quote |
| Responsivo (mobile e desktop) | Formulário de dados do cliente (protótipo separado) |
| Navegação entre as telas, até o formulário | Login (o protótipo já mostra o cliente logado) |
| 2 produtos de exemplo | E-mails transacionais do Cart2Quote |

> É **HTML + CSS puro**, sem JavaScript. Os botões e os controles de quantidade são apenas visuais.

---

## 3. Estrutura de arquivos

```
/
├── index.html      # Redireciona para carrinho.html
├── carrinho.html   # Mini-carrinho
├── style.css       # Estilos do mini-carrinho
├── cotacao.html    # Página de cotação (etapa 1)
├── cotacao.css     # Estilos da página de cotação
├── README.md
└── img/
    ├── leitor-microplacas-victor-kira.png
    └── microscopio-panthera-e2-moticam-bti10.jpg
```

Cada página usa só o seu CSS. Os dois arquivos repetem classes (ex.: `.h3-cart-item__card`) com valores diferentes, por isso **não devem ser juntados**.

**Para visualizar:** abra a pasta no VS Code e rode o Live Server em `index.html`.

---

## 4. Anatomia das telas

### Mini-carrinho (`carrinho.html`)

```
┌─────────────────────────────────────┐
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
│ Total na cotação    [Ver cotação →] │  Rodapé + CTA
│ 3 unidades                          │
└─────────────────────────────────────┘
```

### Página de cotação (`cotacao.html`)

- **Etapas:** 1 Itens (ativa) · 2 Seus dados · 3 Envio ao comercial.
- **Itens:** foto, marca, nome, descrição, SKU, quantidade e lixeira.
- **Resumo:** bloco "Cotando como" com o nome do cliente logado, total de produtos e de unidades, botão "Continuar" e contato (WhatsApp e telefone).
- Até 1024px de largura, o resumo desce para baixo dos itens.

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
- **Login obrigatório para cotar.** O comercial precisa saber quem está pedindo. Por isso o resumo mostra "Cotando como" com o nome do cliente.
- **Sem cálculo de frete.** Não há escolha de método de envio nem estimativa de valor. O frete entra na proposta do comercial.
- **O prazo é informado pelo comercial**, na proposta. Nenhuma tela promete prazo de entrega.
- **Os dados são pedidos uma vez só, no formulário.** Saíram da página de cotação os campos Referência, Endereço de entrega, Método de envio e Observações para o comercial.
- **Um botão principal por tela, com o nome do próximo passo:** "Ver cotação" no mini-carrinho e "Continuar" na página de cotação. O envio só acontece no formulário, por isso "Solicitar orçamento" saiu dessas telas.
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
- Padrão no estilo BEM: `bloco__elemento`. Variações seguem `bloco--variação` (ex.: `.h3-cart__cta--block`).

| Classe | Função |
|---|---|
| `.h3-cart-page` | Fundo da página, centraliza o painel |
| `.h3-cart` | Painel (máx. 420px, raio 32px, sombra) |
| `.h3-cart__title` / `__sub` | Título e resumo |
| `.h3-cart__list` | Lista de itens |
| `.h3-cart-item` / `__card` | Item e cartão (grid: foto · info e qtd · lixeira) |
| `.h3-cart-item__img` / `__info` / `__name` / `__desc` / `__sku` | Conteúdo do item |
| `.h3-cart-qty` | Controle de quantidade |
| `.h3-cart-item__remove` | Botão remover |
| `.h3-cart__more` | Link "Adicionar mais produtos" |
| `.h3-cart__foot` / `__bar` / `__total` / `__cta` | Rodapé, total e botão principal |
| `.h3-qp__steps` | Etapas da cotação |
| `.h3-qp__grid` / `__items` / `__side` | Página de cotação: grade, itens e resumo |
| `.h3-qp__user` | Bloco "Cotando como" |
| `.h3-cart__cta--block` | Botão principal na largura toda |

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
- Página de cotação: uma coluna até **1024px**; cartões e cabeçalho compactos até **680px**.
- Fluxo completo (mini-carrinho → cotação → formulário) testado em **1366px** e **390px**.

### Acessibilidade
- Botões e links de ícone com `aria-label` ("Diminuir", "Aumentar", "Remover item").
- SVGs decorativos com `aria-hidden="true"`.
- Imagens com `alt` descritivo.
- Contraste AA atendido no título, nome, SKU, link e botão principal (texto branco sobre `#16264D`, 14,8:1). **Exceção:** a descrição do item (`#6B7280` sobre o fundo do cartão `#F4F6FA`, 12px) fica em 4,47:1, um pouco abaixo dos 4,5:1 exigidos; sobre fundo branco (hover) chega a 4,83:1.
- Elementos clicáveis com `<button>` ou `<a>` (não com `div`).

---

## 7. Notas para implementação (Bis2Bis)

1. **Template:** aplicar a marcação no template do carrinho de cotação do Cart2Quote, substituindo o layout padrão e mantendo as ações nativas do módulo (atualizar quantidade, remover item, enviar cotação).
2. **CSS:** incluir o `style.css` só no mini-carrinho e o `cotacao.css` só na página de cotação, ou incorporar ao LESS do tema mantendo o prefixo `h3-` e separando as regras por página.
3. **Quantidade:** os botões `−`/`+` devem atualizar a quantidade do item pelo mecanismo do próprio Cart2Quote. Precisa de JS para isso.
4. **Remover:** ligar a lixeira à ação de remover item do módulo, com confirmação ou opção de desfazer.
5. **Botões do fluxo:** "Ver cotação" abre a página de cotação e "Continuar" abre o formulário. Na loja, os itens da cotação precisam seguir junto até o envio.
6. **Carrinho vazio:** criar o estado vazio (mensagem + link para o catálogo). Não está neste protótipo.
7. **Cor do tema:** alinhar a cor principal do tema (`#3762AB`) para `#2F4A8B`, conforme pendência já aberta.
8. **Login:** exigir cliente logado para cotar e preencher "Cotando como" com o nome da conta (no protótipo, "Cliente Exemplo" é fixo).
9. **Frete e prazo:** não exibir cálculo de frete nem prazo nas telas de cotação; os dois vêm na proposta do comercial.

---

## 8. Próximos passos

- [ ] Aprovar o layout com a direção
- [x] Definir o texto dos botões ("Ver cotação" e "Continuar")
- [ ] Desenhar o estado de carrinho vazio
- [ ] Decidir sobre o mini-carrinho lateral (gaveta) no desktop
- [x] Desenhar a etapa seguinte (dados do cliente), em protótipo separado
- [ ] Definir em que momento o login é pedido a quem não está logado
- [ ] Repassar para implementação na Bis2Bis

---

**Induslab** · 0800 444 0009 · [induslab.com.br](https://www.induslab.com.br)
