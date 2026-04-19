# 📚 MANUAL COMPLETO - COMO EDITAR O HTML SEM PROGRAMADOR

**Arquivo Principal:** `versao 1 . 5 .html`

---

## 📋 ÍNDICE DE CONTEÚDO

1. [ESTRUTURA GERAL DO SITE](#estrutura-geral-do-site)
2. [COMO ABRIR E EDITAR O ARQUIVO](#como-abrir-e-editar-o-arquivo)
3. [ALTERAÇÕES SIMPLES - TEXTOS E TÍTULOS](#alterações-simples---textos-e-títulos)
4. [ADICIONAR/EDITAR PRODUTOS](#adicionaredit-produtos)
5. [EDITAR LINKS DE AFILIADOS](#editar-links-de-afiliados)
6. [COMO ADICIONAR NOVAS CATEGORIAS](#como-adicionar-novas-categorias)
7. [COMO ADICIONAR NOVAS PLATAFORMAS](#como-adicionar-novas-plataformas)
8. [EDITAR CORES E ESTILOS](#editar-cores-e-estilos)
9. [ADICIONAR/REMOVER IMAGENS](#adicionarremover-imagens)
10. [SOLDADOS E DESCONTOS](#soldados-e-descontos)
11. [DICAS DE SEGURANÇA](#dicas-de-segurança)
12. [TROUBLESHOOTING - ERROS COMUNS](#troubleshooting---erros-comuns)

---

## 🔍 ESTRUTURA GERAL DO SITE

```
Arquivo HTML = 1 arquivo que contém TODO O SITE
├── CSS (Estilos visuais - cores, tamanhos, posições)
├── HTML (Estrutura - layout, botões, textos)
└── JavaScript (Lógica - filtros, carregamento, interatividade)
```

**OBS:** Tudo está em um arquivo único. Quando você edita, está editando CSS + HTML + JavaScript ao mesmo tempo.

---

## 💻 COMO ABRIR E EDITAR O ARQUIVO

### ✅ PASSO 1: ABRA COM EDITOR DE TEXTO

```
NÃO USE: Microsoft Word, Google Docs
USE: Notepad++, VS Code, Sublime Text, ou Notepad do Windows
```

**Opção 1 - Notepad (Mais fácil para iniciantes):**

1. Clique com botão direito no arquivo
2. Selecione "Abrir com" → "Notepad"

**Opção 2 - Notepad++ (Recomendado):**

1. Baixe: https://notepad-plus-plus.org/downloads/
2. Instale e abra com Notepad++
3. Clique em Arquivo → Abrir

### ✅ PASSO 2: SALVAR MUDANÇAS

```
Atalho: Ctrl + S
Importante: Salve sempre após fazer mudanças!
```

### ✅ PASSO 3: VISUALIZAR NO NAVEGADOR

```
1. Depois de salvar, abra o arquivo no navegador (Chrome, Firefox, Edge)
2. Clique com botão direito → "Abrir com" → Chrome/Firefox
3. Ou arraste o arquivo para a janela do navegador
```

---

## 📝 ALTERAÇÕES SIMPLES - TEXTOS E TÍTULOS

### 🎯 ALTERAR TÍTULO DO SITE

**PROCURE POR:**

```html
<title>Ter Saúde e Sabedoria</title>
```

**PARA ALTERAR:**

- Encontre o texto entre `<title>` e `</title>`
- Mude para o que desejar
- **Exemplo:** `<title>Minha Loja de Produtos Premium</title>`

**Onde encontrar:**

- Está nos primeiros 50 linhas do arquivo

---

### 🎯 ALTERAR O CABEÇALHO/LOGO DO SITE

**PROCURE POR:**

```html
<h1>Ter Saúde e Sabedoria</h1>
```

**PARA ALTERAR:**

- Encontre este texto no arquivo
- Mude para: `<h1>Seu Novo Título Aqui</h1>`

**Exemplo de busca rápida:**

1. Abra o editor
2. Pressione `Ctrl + F`
3. Digite: `<h1>Ter Saúde`
4. Clique para encontrar

---

### 🎯 ALTERAR O SUBTÍTULO

**PROCURE POR:**

```html
<div class="subtítulo">
  Bem-vindo ao site de produtos afiliados com as melhores ofertas
</div>
```

**PARA ALTERAR:**

- Mude apenas o texto entre a `<div>` e `</div>`
- **Exemplo:** `<div class="subtítulo">Encontre os melhores produtos aqui!</div>`

---

## 🛍️ ADICIONAR/EDITAR PRODUTOS

### 📍 ONDE ESTÃO OS PRODUTOS

**Localização no arquivo:**

- Procure por: `fallbackProducts()` (por volta da linha 2114)
- É uma lista de todos os produtos vistos no site

### ✅ ESTRUTURA DE UM PRODUTO

Cada produto é assim:

```javascript
{
  id: "P1",                                    // ID único do produto
  name: "Whey Protein Isolado 900g",           // Nome que aparece no site
  category: "saude",                           // Categoria (ex: saude, beleza)
  price: "R$ 99,90",                           // Preço atual
  priceOld: "R$ 149,90",                       // Preço anterior (para mostrar desconto)
  link: "https://amzn.to/3OJvixx",             // Link de afiliado
  bestPlatform: "amazon",                      // Plataforma (amazon, shopee, mercadolivre)
  platformLabel: "Compra via Amazon",          // Texto que aparece no botão
  badge: "-30%",                               // Badge/Etiqueta (ex: "-30%", "NOVO!")
  image: "https://via.placeholder.com/250x250/...",  // URL da imagem
  soldText: "🔥 75% vendidos!",                // Texto de vendas
  shippingTag: "✅ Frete Grátis",              // Tag de frete
}
```

### 🔄 COMO EDITAR UM PRODUTO EXISTENTE

**Exemplo: Editar o Whey Protein**

1. **Procure por:** `"name": "Whey Protein Isolado 900g"`

2. **Altere qualquer campo:**
   - **Nome:** `"name": "Novo Nome do Produto"`
   - **Preço:** `"price": "R$ 59,90"`
   - **Desconto:** `"priceOld": "R$ 89,90"`
   - **Link:** `"link": "https://seu-link-novo.com"`
   - **Desconto visual:** `"badge": "-50%"`

3. **Salve com Ctrl + S**

4. **Recarregue a página no navegador**

---

### ➕ COMO ADICIONAR UM NOVO PRODUTO

**Passo 1: Localize a seção de produtos**

- Procure por: `function fallbackProducts() {`
- Esta função começa por volta da linha 2114

**Passo 2: Encontre o final da lista**

- Procure pela última entrada de produto
- Veja onde termina com `} // FIM DO ÚLTIMO PRODUTO`

**Passo 3: Adicione um novo produto antes do `];`**

**TEMPLATE (Copie e Cole):**

```javascript
{
  id: "P99",
  name: "Nome do Seu Novo Produto",
  category: "saude",
  price: "R$ 129,90",
  priceOld: "R$ 199,90",
  link: "https://seu-link-aqui.com",
  bestPlatform: "amazon",
  platformLabel: "Compra via Amazon",
  badge: "-35%",
  image: "https://via.placeholder.com/250x250/2d5f4c/ffffff?text=Novo+Produto",
  soldText: "Mais vendidos",
  shippingTag: "✅ Frete Grátis",
},
```

**Valores importantes:**

- `id`: Use P1, P2, P3... (diferente de todos os outros)
- `category`: Escolha entre: `saude`, `beleza`, `fitness`, `alimentos`, `outros`
- `bestPlatform`: Escolha entre: `amazon`, `shopee`, `mercadolivre`, `aliexpress`
- `badge`: Coloque `""` (vazio) se não quiser mostrar badge

---

## 🔗 EDITAR LINKS DE AFILIADOS

### 📍 ONDE ESTÃO OS LINKS

Os links estão em cada produto dentro do campo:

```javascript
"link": "https://seu-link-aqui"
```

### ✅ ALTERAR LINK DE UM PRODUTO

**Exemplo: Alterar link do produto "Whey Protein"**

1. Procure por: `"name": "Whey Protein Isolado 900g"`
2. Encontre nessa seção: `"link": "..."`
3. Mude para seu link: `"link": "https://seu-novo-link-afiliado.com"`
4. Salve com `Ctrl + S`

### 💡 EXEMPLO DE LINKS

**Amazon:**

```
https://amzn.to/3OJvixx
```

**Shopee:**

```
https://shopee.com.br/produto-aqui
```

**Mercado Livre:**

```
https://mercadolivre.com.br/item-aqui
```

---

## ➕ COMO ADICIONAR NOVAS CATEGORIAS

### 📍 ONDE ESTÃO AS CATEGORIAS

Procure por: `CATEGORY_LABELS = {` (por volta da linha 1600)

```javascript
const CATEGORY_LABELS = {
  todos: "🏪 Todos",
  saude: "💊 Saúde",
  beleza: "💄 Beleza",
  fitness: "🏋️ Fitness",
  alimentos: "🥗 Alimentos",
  outros: "🧩 Outros",
};
```

### ✅ ADICIONAR UMA NOVA CATEGORIA

**Passo 1: Encontre o local**

- Procure por: `const CATEGORY_LABELS = {`

**Passo 2: Antes da chave `}`, adicione:**

```javascript
minhaCategoria: "🎯 Minha Categoria",
```

**Exemplo completo:**

```javascript
const CATEGORY_LABELS = {
  todos: "🏪 Todos",
  saude: "💊 Saúde",
  beleza: "💄 Beleza",
  fitness: "🏋️ Fitness",
  alimentos: "🥗 Alimentos",
  outros: "🧩 Outros",
  eletronicos: "📱 Eletrônicos", // ← NOVA CATEGORIA
};
```

**Passo 3: Use essa categoria em um produto**

```javascript
{
  id: "P99",
  name: "Meu Produto",
  category: "eletronicos",  // ← Use o nome exato que criou
  ...
}
```

### 📌 REGRAS PARA NOVAS CATEGORIAS

- **Nome:** Use uma palavra, sem espaços
  - ✅ `eletronicos`
  - ❌ `eletrônicos novos`
  - ❌ `eletronicos-importados`

- **Emoji:** Escolha um emoji representativo
  - Exemplos: 📱 💻 🎮 🏠 👗 👠 🎒

- **Texto:** O que aparecerá no botão

---

## ➕ COMO ADICIONAR NOVAS PLATAFORMAS

### 📍 ONDE ESTÃO AS PLATAFORMAS

Procure por: `PLATFORM_INFO = {` (por volta da linha 1608)

```javascript
const PLATFORM_INFO = {
  amazon: { label: "Compra via Amazon", className: "amazon" },
  shopee: { label: "Compra via Shopee", className: "shopee" },
  mercadolivre: {
    label: "Compra via Mercado Livre",
    className: "mercadolivre",
  },
};
```

### ✅ ADICIONAR UMA NOVA PLATAFORMA

**Passo 1: Encontre `PLATFORM_INFO`**

**Passo 2: Adicione antes da chave `}`:**

```javascript
meusite: { label: "Compra via Meu Site", className: "meusite" },
```

**Exemplo completo:**

```javascript
const PLATFORM_INFO = {
  amazon: { label: "Compra via Amazon", className: "amazon" },
  shopee: { label: "Compra via Shopee", className: "shopee" },
  mercadolivre: {
    label: "Compra via Mercado Livre",
    className: "mercadolivre",
  },
  aliexpress: { label: "Compra via AliExpress", className: "aliexpress" },
  hotmart: { label: "Compra via Hotmart", className: "hotmart" },
  meusite: { label: "Compra via Meu Site", className: "meusite" }, // ← NOVA
};
```

**Passo 3: Adicione o botão no HTML**

Procure por: `<!-- FILTROS POR PLATAFORMA -->` (por volta da linha 1212)

Antes do `</nav>` final, adicione:

```html
<button
  type="button"
  class="menu-item filtro-plataforma"
  data-plat="meusite"
  onclick="filtrarPorPlataforma('meusite')"
  title="Produtos Meu Site"
>
  🌐 Meu Site
</button>
```

**Passo 4: Use em um produto**

```javascript
{
  id: "P99",
  name: "Meu Produto",
  bestPlatform: "meusite",  // ← Use o nome exato
  platformLabel: "Compra via Meu Site",
  ...
}
```

---

## 🎨 EDITAR CORES E ESTILOS

### 📍 ONDE ESTÃO AS CORES

Procure por: `:root {` (por volta da linha 2)

```css
:root {
  --verde-medio: #2d5f4c;
  --verde-escuro: #1a3a2e;
  --verde-claro: #4a8b76;
  --branco: #ffffff;
  --cinza-claro: #f5f5f5;
  --cinza-escuro: #333333;
  --amarelo: #fbbf24;
  --vermelho: #dc2626;
}
```

### ✅ ALTERAR UMA COR

**Exemplo: Alterar verde principal para azul**

1. Procure por: `--verde-medio: #2d5f4c;`
2. Mude para: `--verde-medio: #1e40af;` (azul)
3. Salve e recarregue

### 📌 CORES POPULARES (CÓDIGO HEX)

```
Verde: #2d5f4c
Azul: #1e40af
Vermelho: #dc2626
Rosa: #ec4899
Roxo: #a855f7
Laranja: #f97316
Amarelo: #eab308
Preto: #000000
Branco: #ffffff
Cinza: #6b7280
```

---

## 🖼️ ADICIONAR/REMOVER IMAGENS

### 📍 IMAGENS DOS PRODUTOS

Cada produto tem:

```javascript
"image": "https://via.placeholder.com/250x250/2d5f4c/ffffff?text=Nome+Produto"
```

### ✅ OPÇÃO 1: USAR PLACEHOLDER (RÁPIDO)

A imagem é um placeholder (imagem genérica).

**Alterar texto do placeholder:**

1. Encontre a imagem do produto
2. Mude: `text=Nome+Produto`
3. Exemplo: `text=Meu+Novo+Produto`

**Alterar cores do placeholder:**

1. Encontre: `/2d5f4c/ffffff` (cor de fundo / cor do texto)
2. `2d5f4c` = cor de fundo (verde)
3. `ffffff` = cor do texto (branco)

**Exemplo:**

```
// Original
https://via.placeholder.com/250x250/2d5f4c/ffffff?text=Whey+Protein

// Com cores diferentes (azul fundo, branco texto)
https://via.placeholder.com/250x250/1e40af/ffffff?text=Whey+Protein

// Com outro fundo (vermelho)
https://via.placeholder.com/250x250/dc2626/ffffff?text=Whey+Protein
```

### ✅ OPÇÃO 2: USAR IMAGEM REAL (MAIS PROFISSIONAL)

1. **Hospede a imagem**: Coloque em um site grátis como:
   - Imgur.com
   - Cloudinary.com
   - Google Drive (compartilhado)
   - Seu servidor web

2. **Obtenha o URL da imagem** (ex: `https://imgur.com/abc123.jpg`)

3. **Use no produto:**

```javascript
"image": "https://imgur.com/abc123.jpg"
```

---

## 🏷️ SOLDADOS E DESCONTOS

### ✅ ADICIONAR BADGE (ETIQUETA)

```javascript
"badge": "-30%"        // Desconto de 30%
"badge": "NOVO!"       // Novo produto
"badge": "-50%"        // Desconto de 50%
"badge": ""            // Sem badge (deixe vazio)
```

### ✅ MOSTRAR DESCONTO COM DOIS PREÇOS

```javascript
"price": "R$ 99,90",       // Preço ATUAL
"priceOld": "R$ 149,90",   // Preço ANTIGO (riscado)
"badge": "-33%"            // Percentual de desconto
```

### ✅ MOSTRAR QUANTO FOI VENDIDO

```javascript
"soldText": "🔥 75% vendidos!"
```

### ✅ MOSTRAR FRETE

```javascript
"shippingTag": "✅ Frete Grátis"
```

---

## ⚠️ DICAS DE SEGURANÇA

### ❌ NÃO FAÇA ISSO

1. **Não delete as chaves `{` `}`**
   - Quebra o código
2. **Não mude nomes de variáveis importantes**
   - `id`, `name`, `category`, `bestPlatform`
3. **Não adicione `"` ou `'` sem fechar**
   - Quebra tudo

4. **Não apague linhas de código que não entende**

### ✅ SALVE ANTES DE FAZER MUDANÇAS GRANDES

1. **Backup do arquivo:**
   - Clique direito no arquivo
   - Copie para "versao 1 . 5 . BACKUP.html"
   - Assim você tem uma cópia segura

2. **Salve frequentemente:**
   - Ctrl + S após cada mudança

---

## 🐛 TROUBLESHOOTING - ERROS COMUNS

### ❌ ERRO: "Produtos não aparecem"

**Causa possível:** Produto com erro de sintaxe

**Solução:**

1. Procure por: `function fallbackProducts() {`
2. Verifique se cada produto tem `,` no final (exceto o último)
3. Verifique se não faltam aspas `"` ou `'`

**Exemplo errado:**

```javascript
{
  id: "P1,  // ← FALTA aspas no final
  name: "Whey"  // ← FALTA vírgula no final
  price: "R$ 99,90"
}
```

**Exemplo correto:**

```javascript
{
  id: "P1",
  name: "Whey",
  price: "R$ 99,90"
}
```

---

### ❌ ERRO: "Botões de filtro não aparecem"

**Causa possível:** Chaves `{` `}` ou parênteses desbalanceados

**Solução:**

1. Procure por: `const CATEGORY_LABELS = {`
2. Verifique se tem fechamento: `}`
3. Procure por: `const PLATFORM_INFO = {`
4. Verifique se tem fechamento: `}`

---

### ❌ ERRO: "Cor não muda"

**Causa possível:** Sintaxe errada da cor

**Solução:**

- Verifique se a cor é um HEX válido
- Deve começar com `#`
- Deve ter 6 caracteres: `#abc123`

**Errado:**

```
--verde-medio: 2d5f4c;    // ← FALTA #
--verde-medio: #2d5f4;    // ← FALTAM dígitos
```

**Correto:**

```
--verde-medio: #2d5f4c;
```

---

### ❌ ERRO: "Links não funcionam"

**Causa possível:** URL incompleta ou mal formatada

**Solução:**

- Verifique se começa com `https://` ou `http://`
- Use `https://` (mais seguro)

**Errado:**

```javascript
"link": "amzn.to/3OJvixx"  // ← FALTA https://
```

**Correto:**

```javascript
"link": "https://amzn.to/3OJvixx"
```

---

### ❌ ERRO: "Imagem aparece quebrada"

**Causa possível:** URL da imagem inválida ou servidor fora do ar

**Solução:**

1. Teste o URL em um navegador
2. Verifique se a imagem existe
3. Use HTTPS (não HTTP)

---

## 🎯 RESUMO RÁPIDO - PRINCIPAIS SEÇÕES

### 1️⃣ TEXTOS PRINCIPAIS

- **Título do site:** Procure por `<title>`
- **Cabeçalho:** Procure por `<h1>`
- **Subtítulo:** Procure por `class="subtítulo"`

### 2️⃣ PRODUTOS

- **Seção:** `function fallbackProducts() {` (linha ~2114)
- **Para editar:** Mude os valores dentro do `{}`
- **Para adicionar:** Copie um produto inteiro antes do `];`

### 3️⃣ CATEGORIAS

- **Seção:** `CATEGORY_LABELS = {` (linha ~1600)
- **Para adicionar:** Adicione `novaCategoria: "🎯 Nova Categoria",`

### 4️⃣ PLATAFORMAS

- **Seção:** `PLATFORM_INFO = {` (linha ~1608)
- **Para adicionar:** Adicione `novaPlataforma: { label: "...", className: "..." },`

### 5️⃣ CORES

- **Seção:** `:root {` (linha ~2)
- **Para alterar:** Mude os valores das cores HEX

### 6️⃣ LINKS

- **Localização:** Dentro de cada produto
- **Campo:** `"link": "sua-url-aqui"`

---

## 📞 DÚVIDAS FREQUENTES

**P: Posso usar Copiar/Colar?**
R: Sim! Use Ctrl+C para copiar e Ctrl+V para colar.

**P: Quantos produtos posso adicionar?**
R: Ilimitados! Quanto mais, melhor (se o navegador aguentar).

**P: Preciso de programador para fazer mudanças?**
R: Não! Com este manual você consegue fazer 90% das tarefas.

**P: O que fazer se quebrou tudo?**
R: Use o backup! Substitua o arquivo pela versão BACKUP que você fez.

**P: Como voltar ao original?**
R: Delete o arquivo e coloque a versão original de novo.

---

## ✅ VERIFICAÇÃO FINAL

Antes de publicar seu site com mudanças:

- [ ] Salvi o arquivo? (Ctrl + S)
- [ ] Recarreguei a página? (F5)
- [ ] Testei os filtros?
- [ ] Testei os links?
- [ ] Os produtos aparecem?
- [ ] Verificei as cores?
- [ ] Fiz backup da versão anterior?

---

**Pronto! Você agora consegue editar o HTML sem programador! 🎉**

Qualquer dúvida, volte neste manual e procure pela seção correspondente.
