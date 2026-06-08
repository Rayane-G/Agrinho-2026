# ⚡ Cheat Sheet - Micro-Interações Implementadas

## 🎬 Animações CSS Ativas

### 1. **Hover em Botões Primários**
```css
.button.primary:hover {
  transform: scale(1.05) translateY(-2px);
  box-shadow: var(--shadow-lg);
  background: linear-gradient(135deg, #1f5530, #2d7a3e);
}
```
**Resultado**: Botão cresce 5%, sobe 2px, muda cor e sombra aumenta

### 2. **Hover em Botões Secundários**
```css
.button.secondary:hover {
  transform: scale(1.02);
  background-color: #2d7a3e;
  color: white;
}
```
**Resultado**: Botão cresce 2%, fundo muda para verde

### 3. **Click em Botões (Feedback)**
```css
.button:active {
  transform: scale(0.98);
}
```
**Resultado**: Botão comprime levemente ao clicar

### 4. **Underline Animado no Menu**
```css
nav a::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 2px;
  background: linear-gradient(90deg, #2d7a3e, #85c965);
  transition: width 250ms ease-in-out;
}

nav a:hover::after {
  width: 100%;
}
```
**Resultado**: Linha verde surge por baixo do link

### 5. **Fade-In na Página**
```css
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.section {
  animation: fadeInUp 350ms ease-out forwards;
}
```
**Resultado**: Seções aparecem suavemente do fundo

### 6. **Delay Escalonado em Cards**
```css
.feature-card:nth-child(1) { animation-delay: 0ms; }
.feature-card:nth-child(2) { animation-delay: 100ms; }
.feature-card:nth-child(3) { animation-delay: 200ms; }
```
**Resultado**: Cards entram um após o outro

### 7. **Hover em Cards**
```css
.feature-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-lg);
}
```
**Resultado**: Card sobe e sombra aumenta

### 8. **Underline Animado em Links do Footer**
```css
.footer-links a::after {
  content: '';
  position: absolute;
  bottom: -2px;
  left: 0;
  width: 0;
  height: 1px;
  background: #2d7a3e;
  transition: width 250ms ease-in-out;
}

.footer-links a:hover::after {
  width: 100%;
}
```
**Resultado**: Linha verde surge sob links do footer

---

## 🎯 Elementos com Animações

| Elemento | Animação | Duração | Easing |
|----------|----------|---------|--------|
| `.section` | fadeInUp | 350ms | ease-out |
| `.hero-text` | fadeInUp | 350ms | ease-out |
| `.hero-card` | fadeInUp + delay | 350ms | ease-out |
| `.feature-card` | fadeInUp + delay | 350ms | ease-out |
| `.process-card` | fadeInUp + delay | 350ms | ease-out |
| `.image-card` | fadeInUp + delay | 350ms | ease-out |
| `.impact-card` | fadeInUp + delay | 350ms | ease-out |
| `.tech-visual` | fadeInUp | 350ms | ease-out |
| `.tech-list li` | fadeInUp + delay | 350ms | ease-out |
| `.footer` | fadeIn | 350ms | ease-out |
| `.button.primary:hover` | scale + translateY | 250ms | ease-in-out |
| `.button.secondary:hover` | scale | 250ms | ease-in-out |
| `nav a` | color + underline | 150ms / 250ms | ease-in-out |
| `nav a:hover` | underline grows | 250ms | ease-in-out |
| `.footer-links a:hover` | underline grows | 250ms | ease-in-out |

---

## 📊 Variáveis de Transição

```css
--transition-fast: 150ms ease-in-out    /* Links, color changes */
--transition-base: 250ms ease-in-out    /* Botões, cards */
--transition-slow: 350ms ease-in-out    /* Animações entrada */
```

---

## 🚀 Performance

✅ **GPU Acelerado**
- `transform`: Usa GPU (mais rápido)
- `opacity`: Usa GPU (mais rápido)

❌ **Evitar**
- `top`, `left`, `width`, `height`: Causam reflow
- Animações > 500ms: Muito lentas

---

## 🧪 Como Testar

### Botões
```bash
1. Passe o mouse no botão
2. Veja o zoom + cor + sombra
3. Clique e veja o feedback (compressão)
```

### Menu
```bash
1. Passe o mouse nos links
2. Veja a linha verde surgir por baixo
```

### Fade-In
```bash
1. Pressione F5 (recarregar)
2. Veja os elementos aparecendo suavemente
```

### Cards
```bash
1. Passe o mouse nos cards
2. Veja a elevação + sombra aumentada
```

---

## 💡 Customize Conforme Necessário

### Mudar Velocidade
```css
/* Mais rápido */
nav a::after {
  transition: width 150ms ease-in-out; /* de 250ms para 150ms */
}

/* Mais lento */
.section {
  animation: fadeInUp 500ms ease-out forwards; /* de 350ms para 500ms */
}
```

### Mudar Intensidade
```css
/* Zoom menor */
.button.primary:hover {
  transform: scale(1.02) translateY(-2px); /* de 1.05 para 1.02 */
}

/* Zoom maior */
.button.primary:hover {
  transform: scale(1.10) translateY(-3px); /* de 1.05 para 1.10 */
}
```

### Mudar Cor do Underline
```css
nav a::after {
  background: linear-gradient(90deg, #3b82f6, #0ea5e9); /* Azul */
}
```

---

## 🎨 Keyframes Disponíveis

```css
@keyframes fadeInUp { /* De baixo para cima */
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes fadeIn { /* Só opacity */
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes slideInUp { /* Mais movimento */
  from { opacity: 0; transform: translateY(30px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes scaleIn { /* Crescendo */
  from { opacity: 0; transform: scale(0.95); }
  to { opacity: 1; transform: scale(1); }
}
```

---

## 📱 Responsividade

Todas as animações funcionam em:
- ✅ **Desktop** (1024px+)
- ✅ **Tablet** (768px-1023px)
- ✅ **Mobile** (320px-767px)

---

## 🔗 Referências

- **W3C CSS Animations**: https://www.w3.org/TR/css-animations-1/
- **MDN Transform**: https://developer.mozilla.org/en-US/docs/Web/CSS/transform
- **Cubic-bezier**: https://cubic-bezier.com/

---

## ✅ Checklist Implementado

- [x] Hover suave em botões (scale + zoom)
- [x] Underline animado no menu
- [x] Fade-in ao carregar página
- [x] Delay escalonado em cards
- [x] Hover em cards (elevação)
- [x] Click feedback em botões
- [x] Underline em footer links
- [x] Performance otimizada (GPU)
- [x] Suporte mobile/tablet/desktop

---

**Status**: 🟢 Todas as micro-interações ativas e prontas!
**Última atualização**: Junho 2026
