# 🎯 TEMPLATE LANDING PAGE CUSTOMIZÁVEL — GlobalDocs

**Objetivo:** Replicar landing pages em 15-20 min para novos clientes adaptando cores, textos e nicho.

---

## 📋 ESTRUTURA PADRÃO

Todas as LPs usam **exatamente o mesmo código HTML/CSS** da Vigilância.

### Pastas e arquivos
```
CLIENT_NAME_LP/
  ├─ service1/
  │   └─ index.html
  ├─ service2/
  │   └─ index.html
  ├─ index.html (homepage)
  ├─ logo.png (URL ou local)
  └─ style.css (opcional — inline no HTML)
```

---

## 🎨 VARIÁVEIS CUSTOMIZÁVEIS (No :root)

```css
:root {
    --navy: #0e2a47;          /* cor primária dark */
    --navy-mid: #142f50;
    --navy-light: #1a3a6e;
    --navy-dark: #0a1f38;
    --gold: #c5a059;           /* cor secundária accent */
    --gold-dark: #b08d45;
    --green: #25D366;          /* CTA WhatsApp (não mexer) */
    --green-dark: #1fb654;
    /* ... resto das cores ... */
}
```

**Para novo cliente:**
- Muda `--navy` para cor primária do cliente
- Muda `--gold` para cor secundária (accent)
- Keep `--green` (WhatsApp é padrão)

---

## 📝 FIND & REPLACE SISTEMÁTICO

**Template base: Vigilância Sanitária**

### 1️⃣ HERO SECTION
```html
<!-- MUDAR ESTES -->
<div class="hero-badge">
    <span class="badge-dot"></span>
    BADGE TEXT · SUBTITULO
</div>

<h1>TITULO PRINCIPAL<br>em São Paulo — <em>texto gold aqui</em></h1>

<p class="hero-sub">Texto descritivo. <strong>Destaque aqui.</strong></p>
```

**Find & Replace:**
- `BADGE TEXT` → ex: "ALVARÁ · Atendimento Imediato"
- `TITULO PRINCIPAL` → ex: "Alvará de Funcionamento"
- `texto gold aqui` → ex: "Rápido, Sem Burocracia e Aprovação Garantida"
- `Texto descritivo...` → descrição do serviço

### 2️⃣ STATS (hero section footer)
```html
<div class="stat">
    <svg>...</svg>
    <span><strong>+1.200</strong> AFEs</span>
</div>
```

**Find & Replace:**
- `+1.200` → número específico do serviço
- `AFEs` → plural do serviço (ex: "Alvará", "Vigilâncias")

### 3️⃣ FORM CARD
```html
<option value="afe">AFE ANVISA</option>
<option value="avcb">AVCB Bombeiros</option>
```

**Adaptar conforme os serviços do cliente**

### 4️⃣ CASES SECTION
```html
<div class="case-card">
    <div class="case-icon" style="background:#fffbeb;">
        <svg>...</svg>
    </div>
    <h4>Título do case</h4>
    <p>Descrição breve do case.</p>
</div>
```

**Mudar:**
- Cores dos ícones (4 variações: `#fffbeb`, `#fef2f2`, `#f0fdf4`, `#eff6ff`)
- Títulos e descrições (4 cases por serviço)

### 5️⃣ QUEM PRECISA SECTION
```html
<h2>Seu [NEGÓCIO] precisa de [SERVIÇO]?</h2>

<p><strong>Quem precisa:</strong> [descrição]</p>
<p><strong>O que está incluso:</strong> [lista]</p>
<p><strong>Sem [SERVIÇO]:</strong> [consequências]</p>

<ul class="quem-list">
    <li><svg>...</svg>[item 1]</li>
    <li><svg>...</svg>[item 2]</li>
    <!-- ... 5-7 itens ... -->
</ul>
```

**Mudar conforme o serviço**

### 6️⃣ DOCUMENTOS SECTION
```html
<li>CNPJ ativo com atividade compatível</li>
<li>Contrato social ou requerimento</li>
<!-- ... 7 documentos ... -->
```

**Listar docs específicos do serviço**

### 7️⃣ COMO FUNCIONA (5 passos)
```html
<div class="step">
    <div class="step-num">1</div>
    <div class="step-content">
        <h4>Análise gratuita</h4>
        <p>Descrição do passo 1...</p>
    </div>
</div>
```

**Manter os 5 passos padrão, adaptar textos:**
1. Análise gratuita
2. Preparação/documentação
3. Protocolo/entrada
4. Acompanhamento
5. Entrega/emissão

### 8️⃣ FAQ (6 perguntas)
```html
<details>
    <summary>
        <h3>Pergunta específica do serviço?</h3>
        <svg class="faq-icon">...</svg>
    </summary>
    <div class="faq-answer">Resposta aqui...</div>
</details>
```

**Manter estrutura, mudar Q&A conforme serviço**

---

## 🔗 URLs & LINKS

**WhatsApp (não mexer):**
- Phone: `5511925631726` (GlobalDocs)
- Text base: `Olá, quero tirar minha [SERVIÇO]` (mudar serviço)

**Links internos (adaptar):**
```html
<a href="https://globaldocs.eng.br/#afe">AFE ANVISA</a>
<a href="https://globaldocs.eng.br/#avcb">AVCB Bombeiros</a>
```

**Meta tags:**
```html
<title>AFE ANVISA em São Paulo — [DESCRIÇÃO] | GlobalDocs</title>
<meta name="description" content="Tire sua [SERVIÇO] em São Paulo com a GlobalDocs. [Benefícios].">
```

---

## ⚡ CHECKLIST RÁPIDO (15 min)

- [ ] Copiar código Vigilância → novo arquivo
- [ ] Find & Replace cores (:root)
- [ ] Find & Replace badge + H1 + sub
- [ ] Find & Replace stats (números)
- [ ] Find & Replace 4 cases
- [ ] Find & Replace "Quem precisa" (texto principal)
- [ ] Find & Replace 7 itens de lista
- [ ] Find & Replace 7 documentos
- [ ] Find & Replace 5 passos "Como funciona"
- [ ] Find & Replace 6 FAQs
- [ ] Testar no Live Server
- [ ] Git init + push

---

## 📊 EXEMPLO PRÁTICO (30 segundos)

**Cliente: Clínica Odontológica (Alvará Sanitário)**

1. Copia código Vigilância
2. Find: `Vigilância Sanitária` → Replace: `Alvará Sanitário Odontológico`
3. Find: `COVISA` → Replace: `Prefeitura SP`
4. Find: cores (#0e2a47) → Replace: cor da marca (ex: #1a365d azul)
5. Update cases com exemplos de clínicas
6. Update FAQ com dúvidas odontológicas
7. Deploy

**Tempo total: 15 min**

---

## 💡 DICAS

- Use VS Code Find & Replace (Ctrl+H) para agilizar
- Mantenha sempre cópia da Vigilância como template master
- Teste responsividade no mobile antes de publicar
- Valide schema FAQ no Google Search Console
- Use mesmo WhatsApp para todos (já está integrado no T3)

---

## 🚀 PRÓXIMA PUBLICAÇÃO

1. Coloca HTML em `/SERVICE/index.html`
2. `git init` → `git push` → Cloudflare Pages
3. Google Search Console (novo site)
4. Pronto para vender como serviço recorrente

