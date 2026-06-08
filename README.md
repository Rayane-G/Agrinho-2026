# 🌱 Agrinho 2026 - Agricultura Sustentável

> Um site moderno, responsivo e dinâmico sobre agricultura sustentável e inovação tecnológica para o futuro.

[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen)
![Responsive](https://img.shields.io/badge/Responsive-Mobile--First-blue)

---

## 📋 Sobre o Projeto

**Agrinho 2026** é uma plataforma web moderna que apresenta soluções inovadoras para agricultura sustentável. O site foi desenvolvido com foco em **design profissional**, **responsividade total** e **micro-interações dinâmicas** para criar uma experiência de usuário excepcional.

### Destaques Principais

✨ **Design System Completo**
- Paleta de cores harmoniosa com 4 cores principais
- Escala tipográfica profissional (9 tamanhos de fonte)
- Sistema de espaçamento consistente
- Variáveis CSS reutilizáveis

📱 **100% Responsivo (Mobile-First)**
- Otimizado para dispositivos móveis (320px+)
- Layout fluido em tablets (768px+)
- Desktop totalmente aproveitado (1024px+)
- Usa Flexbox e CSS Grid para layouts modernos

✨ **Micro-Interações Profissionais**
- Hover suave em botões com zoom e mudança de cor
- Underline animado em links de menu
- Fade-in suave ao carregar página
- Efeitos hover em cards com elevação
- Animações cascata com delay escalonado

⚡ **Performance Otimizada**
- GPU acceleration (transform + opacity)
- Animações fluidas mesmo em celulares
- Sem dependências externas (HTML5 + CSS3 + JS vanilla)

---

## 🎨 Design System

### Paleta de Cores

| Cor | Hex | Uso |
|-----|-----|-----|
| Verde Primário | `#2D7A3E` | Títulos, botões, elementos principais |
| Verde Claro | `#85C965` | Acentos, destaques, hovers |
| Cinza Escuro | `#1A1A1A` | Texto principal, headings |
| Cinza Médio | `#6B7280` | Texto secundário, descrições |

### Tipografia

- **Font Family**: `'Inter', -apple-system, sans-serif`
- **9 Tamanhos de Fonte**: Escalados de 0.75rem (12px) até 3rem (48px)
- **6 Pesos**: 300, 400, 500, 600, 700, 800
- **Line-height**: 1.6 (textos), 1.2 (headings)

### Espaçamento

Escala consistente com múltiplos de 0.5rem (8px):
```
xs: 0.5rem    sm: 1rem    md: 1.5rem    lg: 2rem
xl: 3rem      2xl: 4rem   3xl: 6rem
```

### Sombras

Desde sutil até dramática:
```
sm: 0 1px 2px    md: 0 4px 6px    lg: 0 10px 15px    xl: 0 20px 25px
```

---

## 📐 Arquitetura Responsiva

### Breakpoints

```css
Mobile (padrão):     320px - 767px
Tablet:              768px - 1023px
Desktop:             1024px+
```

### Técnicas Utilizadas

**CSS Variables** para valores reutilizáveis:
```css
:root {
  --primary-color: #2D7A3E;
  --accent-color: #85C965;
  --font-size-xl: clamp(1.5rem, 3vw, 2rem);
  --transition-base: 250ms ease-in-out;
}
```

**clamp()** para tipografia fluida:
```css
font-size: clamp(1rem, 2.5vw, 1.5rem);
/* Mínimo 1rem, cresce com viewport até 1.5rem */
```

**Flexbox e Grid** para layouts:
```css
/* Mobile: coluna única */
display: flex;
flex-direction: column;

/* Tablet+: linha horizontal */
@media (min-width: 768px) {
  flex-direction: row;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}
```

---

## ✨ Micro-Interações Implementadas

### 1️⃣ Hover em Botões (Zoom + Cor + Sombra)

```css
.button:hover {
  transform: scale(1.05) translateY(-2px);
  background: linear-gradient(135deg, #1f5530, #2d7a3e);
  box-shadow: 0 10px 15px -3px rgba(45, 122, 62, 0.3);
  transition: all 250ms ease-in-out;
}
```

**Efeito**: Botão cresce 5%, sobe 2px, muda cor e ganha sombra

### 2️⃣ Underline Animado no Menu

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

**Efeito**: Linha verde surge de baixo dos links ao passar o mouse

### 3️⃣ Fade-In Suave (Elementos Aparecem)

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

.card:nth-child(2) {
  animation-delay: 100ms;
}
```

**Efeito**: Elementos aparecem suavemente ao carregar, com delay escalonado (cascata)

### 4️⃣ Hover em Cards (Elevação + Sombra)

```css
.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
  transition: all 250ms ease-in-out;
}
```

**Efeito**: Card sobe e ganha sombra ao passar o mouse

### 5️⃣ Feedback de Clique (Compressão)

```css
.button:active {
  transform: scale(0.98);
}
```

**Efeito**: Botão comprime ao clicar, indicando interação

---

## 📂 Estrutura do Projeto

```
Agrinho-2026/
├── index.html                              # Página principal
├── style.css                               # Estilos (mobile-first + design system)
├── script.js                               # Lógica JavaScript
├── README.md                               # Este arquivo
├── LICENSE                                 # Licença MIT
│
└── 📚 Documentação Criada:
    ├── DESIGN_SYSTEM.md                    # Guia completo do design system
    ├── MOBILE_FIRST_GUIDE.md               # Explicação da arquitetura responsiva
    ├── MICRO_INTERACTIONS_GUIDE.md         # Detalhes das animações
    ├── MICRO_INTERACTIONS_CHEATSHEET.md    # Referência rápida CSS
    ├── MICRO_INTERACTIONS_SUMMARY.md       # Resumo visual
    │
    └── 🎬 Demonstradores Visuais:
        ├── MICRO_INTERACTIONS_DEMO.html    # Demonstrador interativo (ABRIR ISTO!)
        ├── MICRO_INTERACTIONS_EXAMPLES.html # Exemplos de código
        └── COMPONENTS_EXAMPLES.html        # Componentes reutilizáveis
```

---

## 🚀 Como Usar

### Executar Localmente

1. **Clone o repositório** (se aplicável):
```bash
git clone https://github.com/Rayane-G/Agrinho-2026.git
cd Agrinho-2026
```

2. **Abra no navegador**:
   - Use um servidor local (recomendado):
     ```bash
     python -m http.server 8000
     # ou
     npx http-server
     # ou
     npx serve
     ```
   - Abra: `http://localhost:8000`

3. **Ou abra diretamente**:
   - Duplo-clique em `index.html`
   - Ou: `Ctrl+O` no navegador e selecione `index.html`

### Testar Responsividade

**Chrome/Firefox DevTools**:
1. Abra as Developer Tools (`F12`)
2. Clique no ícone "Toggle device toolbar" (`Ctrl+Shift+M`)
3. Teste em diferentes resoluções:
   - Mobile: 375x667 (iPhone)
   - Tablet: 768x1024 (iPad)
   - Desktop: 1440x900

### Testar Animações

1. **Abra o demonstrador interativo**:
   - Arquivo: `MICRO_INTERACTIONS_DEMO.html`
   - Clique em cada seção para ver os efeitos

2. **Teste na página principal**:
   - Pressione `F5` para recarregar e ver fade-in
   - Passe o mouse nos botões para ver zoom
   - Passe o mouse nos links para ver underline
   - Passe o mouse nos cards para ver elevação

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Uso |
|-----------|-----|
| **HTML5** | Estrutura semântica |
| **CSS3** | Estilos, animações, responsividade |
| **JavaScript** | Interatividade (vanilla - sem frameworks) |
| **CSS Grid & Flexbox** | Layouts modernos |
| **CSS Custom Properties** | Design system |
| **@keyframes** | Animações suaves |
| **Media Queries** | Mobile-first responsiveness |
| **CSS Gradients** | Efeitos visuais |
| **Transform & Opacity** | GPU acceleration |

**Sem dependências externas** ✨ (Puro HTML5, CSS3, JavaScript)

---

## 📊 Seções do Site

### 1. **Header/Navigation** 
- Logo e navegação responsiva
- Links com underline animado

### 2. **Hero Section**
- Imagem de destaque
- Chamada à ação (CTA)
- Animação fade-in ao carregar

### 3. **Futuro Sustentável**
- 3 cards com ícones
- Hover com elevação
- Animações em cascata

### 4. **Tecnologia**
- Apresentação das soluções
- Grid responsivo
- Animações fade-in

### 5. **Galeria de Imagens**
- Layout grid
- Hover interativo
- Responsivo em todos os tamanhos

### 6. **Impacto**
- Estatísticas em cards
- Animações cascata
- Design minimalista

### 7. **Processo**
- Timeline visual
- 4 etapas com ícones
- Animações escalonadas

### 8. **Valores**
- Cards com valores da marca
- Hover com transformação
- Layout grid

### 9. **Footer**
- Links com underline animado
- Copyright e redes sociais
- Animação ao carregar

---

## 🎬 Demonstradores & Guias

### Para Entender o Design System
📄 [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md)
- Cores, tipografia, espaçamento
- Variáveis CSS
- Padrões de design

### Para Entender Responsividade
📄 [MOBILE_FIRST_GUIDE.md](MOBILE_FIRST_GUIDE.md)
- Breakpoints explicados
- Comparação before/after
- Uso de clamp()

### Para Entender Animações
📄 [MICRO_INTERACTIONS_GUIDE.md](MICRO_INTERACTIONS_GUIDE.md)
- Explicação detalhada de cada efeito
- Quando usar cada animação
- Performance considerations

### Para Copiar Código Rápido
📄 [MICRO_INTERACTIONS_CHEATSHEET.md](MICRO_INTERACTIONS_CHEATSHEET.md)
- Snippets prontos para copiar
- Todos os keyframes
- Durations e delays

### Para Ver Visualmente
🎬 [MICRO_INTERACTIONS_DEMO.html](MICRO_INTERACTIONS_DEMO.html) ⭐ **COMECE AQUI!**
- Demonstrador interativo
- Todos os efeitos funcionando
- Instruções de teste

---

## ✅ Checklist de Funcionalidades

### Design System
- [x] Paleta de 4 cores harmoniosa
- [x] Tipografia com 9 tamanhos
- [x] Espaçamento consistente
- [x] Sombras com 4 níveis
- [x] CSS Variables reutilizáveis

### Responsividade Mobile-First
- [x] Mobile (320px-767px)
- [x] Tablet (768px-1023px)
- [x] Desktop (1024px+)
- [x] Tipografia fluida com clamp()
- [x] Layouts adaptáveis (Flex/Grid)

### Micro-Interações
- [x] Hover suave em botões (scale 1.05)
- [x] Hover com mudança de cor
- [x] Hover com aumento de sombra
- [x] Underline animado em links
- [x] Fade-in ao carregar página
- [x] Delay escalonado em cards
- [x] Hover em cards com elevação
- [x] Feedback de clique (scale 0.98)

### Performance
- [x] GPU acceleration (transform/opacity)
- [x] Sem dependências externas
- [x] Animações fluidas
- [x] Otimizado para mobile

### Documentação
- [x] README.md completo
- [x] Design System documentado
- [x] Guia Mobile-First
- [x] Guia de Micro-Interações
- [x] Cheatsheet CSS
- [x] Demonstrador interativo

---

## 📱 Compatibilidade de Navegadores

✅ **Chrome** 80+
✅ **Firefox** 75+
✅ **Safari** 13+
✅ **Edge** 80+
✅ **Mobile Safari** (iOS)
✅ **Chrome Mobile** (Android)

---

## 🎯 Próximas Ideias (Opcional)

Se quiser adicionar mais dinamismo:

1. **Animações adicionais**:
   - Rotate (360° em ícones)
   - Pulse (pulsação de atenção)
   - Bounce (quicada)
   - Shimmer (efeito de carregamento)

2. **Interatividade aprimorada**:
   - Menu mobile com hamburger
   - Scroll animations (parallax)
   - Dark mode toggle
   - Formulário de contato

3. **Performance**:
   - Lazy loading de imagens
   - Minificação CSS/JS
   - Compressão de imagens
   - ServiceWorker para PWA

---

## 📄 Licença

Este projeto está sob licença **MIT**. Veja o arquivo [LICENSE](LICENSE) para detalhes.

---

## 👤 Autor

Desenvolvido com ❤️ para **Agrinho 2026**

**Branch**: `main`
**Status**: 🟢 Concluído e testado
**Data**: Junho 2026

---

## 🤝 Como Contribuir

1. Faça um fork do repositório
2. Crie uma branch para sua feature (`git checkout -b feature/MinhaFeature`)
3. Commit suas mudanças (`git commit -m 'Adiciona MinhaFeature'`)
4. Push para a branch (`git push origin feature/MinhaFeature`)
5. Abra um Pull Request

---

## 💬 Dúvidas?

Consulte a documentação disponível:
- 📖 [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md)
- 📖 [MOBILE_FIRST_GUIDE.md](MOBILE_FIRST_GUIDE.md)
- 📖 [MICRO_INTERACTIONS_GUIDE.md](MICRO_INTERACTIONS_GUIDE.md)
- 🎬 [MICRO_INTERACTIONS_DEMO.html](MICRO_INTERACTIONS_DEMO.html)

---

**Desenvolvido com Copilot & ❤️ para o futuro da agricultura sustentável** 🌱