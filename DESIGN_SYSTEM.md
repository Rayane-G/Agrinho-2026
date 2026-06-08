# 🎨 Design System - Agrinho 2026

Sistema de design profissional para a plataforma Agricultura 5.0.

---

## 📋 Índice

1. [Paleta de Cores](#paleta-de-cores)
2. [Tipografia](#tipografia)
3. [Componentes](#componentes)
4. [Variáveis CSS](#variáveis-css)
5. [Guia de Uso](#guia-de-uso)

---

## 🎨 Paleta de Cores

### Cores Primárias

| Nome | Hex | RGB | Uso |
|------|-----|-----|-----|
| **Verde Principal** | `#2D7A3E` | rgb(45, 122, 62) | Botões, CTAs, elementos principais |
| **Verde Dark** | `#1F5530` | rgb(31, 85, 48) | Hovers, estados ativos |
| **Verde Light** | `#4A9B57` | rgb(74, 155, 87) | Accents secundários |
| **Verde Claro** | `#85C965` | rgb(133, 201, 101) | Highlights, backgrounds suaves |

### Cores Neutras

| Nome | Hex | RGB | Uso |
|------|-----|-----|-----|
| **Texto Principal** | `#1A1A1A` | rgb(26, 26, 26) | Headings, corpo principal |
| **Texto Secundário** | `#6B7280` | rgb(107, 114, 128) | Subtítulos, descrições |
| **Texto Muted** | `#9CA3AF` | rgb(156, 163, 175) | Textos desabilitados, placeholders |
| **Fundo Claro** | `#F9FAFB` | rgb(249, 250, 251) | Background padrão |
| **Fundo Lighter** | `#F3F4F6` | rgb(243, 244, 246) | Backgrounds alternados |
| **Superfície** | `#FFFFFF` | rgb(255, 255, 255) | Cards, modais |
| **Border** | `#E5E7EB` | rgb(229, 231, 235) | Linhas divisórias |

### Cores de Status

| Nome | Hex | Uso |
|------|-----|-----|
| **Erro** | `#EF4444` | Mensagens de erro, validações |
| **Aviso** | `#F59E0B` | Alertas, avisos |
| **Info** | `#3B82F6` | Informações, tooltips |

---

## 🔤 Tipografia

### Fonte Base
- **Família**: Inter (Google Fonts)
- **Pesos**: 300, 400, 500, 600, 700, 800
- **Aplicação**: Todos os textos

### Tamanhos de Fonte

| Nível | Tamanho | CSS Var | Uso |
|-------|---------|---------|-----|
| **5XL** | 48px | `--font-size-5xl` | H1, heróis |
| **4XL** | 36px | `--font-size-4xl` | H2, seções |
| **3XL** | 30px | `--font-size-3xl` | H3, cards |
| **2XL** | 24px | `--font-size-2xl` | Subtítulos |
| **XL** | 20px | `--font-size-xl` | Destaque |
| **LG** | 18px | `--font-size-lg` | H4-H6, labels |
| **Base** | 16px | `--font-size-base` | Padrão |
| **SM** | 14px | `--font-size-sm` | Eyebrow, captions |
| **XS** | 12px | `--font-size-xs` | Meta, timestamps |

### Pesos de Fonte

| Nível | Peso | CSS Var | Uso |
|-------|------|---------|-----|
| **Extrabold** | 800 | `--font-weight-extrabold` | H1, destaques máximos |
| **Bold** | 700 | `--font-weight-bold` | Headings, labels fortes |
| **Semibold** | 600 | `--font-weight-semibold` | Destaques secundários |
| **Medium** | 500 | `--font-weight-medium` | Labels, botões |
| **Regular** | 400 | `--font-weight-regular` | Corpo padrão |
| **Light** | 300 | `--font-weight-light` | Textos suaves |

### Alturas de Linha

| Nome | Valor | CSS Var | Uso |
|------|-------|---------|-----|
| **Tight** | 1.2 | `--line-height-tight` | Headings |
| **Normal** | 1.5 | `--line-height-normal` | Padrão |
| **Relaxed** | 1.75 | `--line-height-relaxed` | Corpo legível |
| **Loose** | 2 | `--line-height-loose` | Textos longos |

---

## 📦 Componentes

### Botões

#### Primário (CTA)
```html
<a href="#" class="button primary">Conheça a tecnologia</a>
```
- Fundo: Verde Principal
- Hover: Verde Dark + elevação
- Shadow: Média

#### Secundário (Alternativa)
```html
<a href="#" class="button secondary">Ver resultados</a>
```
- Fundo: Transparente
- Borda: Verde Principal
- Hover: Fundo verde com texto branco

---

## 🎛️ Variáveis CSS

### Cores
```css
var(--color-primary)           /* #2D7A3E */
var(--color-primary-dark)      /* #1F5530 */
var(--color-primary-light)     /* #4A9B57 */
var(--color-success)           /* #85C965 */
var(--color-success-light)     /* rgba(133, 201, 101, 0.15) */
var(--color-text-primary)      /* #1A1A1A */
var(--color-text-secondary)    /* #6B7280 */
var(--color-text-muted)        /* #9CA3AF */
var(--color-bg-light)          /* #F9FAFB */
var(--color-bg-lighter)        /* #F3F4F6 */
var(--color-surface)           /* #FFFFFF */
var(--color-border)            /* #E5E7EB */
var(--color-error)             /* #EF4444 */
var(--color-warning)           /* #F59E0B */
var(--color-info)              /* #3B82F6 */
```

### Tipografia
```css
var(--font-family-base)        /* Inter */
var(--font-family-heading)     /* Inter */
var(--font-size-5xl)           /* 48px */
var(--font-size-4xl)           /* 36px */
var(--font-size-3xl)           /* 30px */
var(--font-size-2xl)           /* 24px */
var(--font-size-xl)            /* 20px */
var(--font-size-lg)            /* 18px */
var(--font-size-base)          /* 16px */
var(--font-size-sm)            /* 14px */
var(--font-size-xs)            /* 12px */
var(--font-weight-extrabold)   /* 800 */
var(--font-weight-bold)        /* 700 */
var(--font-weight-semibold)    /* 600 */
var(--font-weight-medium)      /* 500 */
var(--font-weight-regular)     /* 400 */
var(--font-weight-light)       /* 300 */
var(--line-height-tight)       /* 1.2 */
var(--line-height-normal)      /* 1.5 */
var(--line-height-relaxed)     /* 1.75 */
var(--line-height-loose)       /* 2 */
```

### Espaçamento
```css
var(--spacing-xs)     /* 4px */
var(--spacing-sm)     /* 8px */
var(--spacing-md)     /* 16px */
var(--spacing-lg)     /* 24px */
var(--spacing-xl)     /* 32px */
var(--spacing-2xl)    /* 48px */
var(--spacing-3xl)    /* 64px */
```

### Border Radius
```css
var(--border-radius-sm)     /* 6px */
var(--border-radius-md)     /* 10px */
var(--border-radius-lg)     /* 14px */
var(--border-radius-xl)     /* 20px */
var(--border-radius-full)   /* 999px (pill) */
```

### Sombras
```css
var(--shadow-sm)   /* Sutil */
var(--shadow-md)   /* Média */
var(--shadow-lg)   /* Grande */
var(--shadow-xl)   /* Extra grande */
```

### Transições
```css
var(--transition-fast)   /* 150ms */
var(--transition-base)   /* 250ms */
var(--transition-slow)   /* 350ms */
```

---

## 🎯 Guia de Uso

### Exemplo: Cartão com Design System

```html
<div style="
  background: var(--color-surface);
  padding: var(--spacing-lg);
  border-radius: var(--border-radius-lg);
  box-shadow: var(--shadow-md);
  border: 1px solid var(--color-border);
">
  <h3 style="
    font-size: var(--font-size-2xl);
    font-weight: var(--font-weight-bold);
    color: var(--color-text-primary);
    margin: 0 0 var(--spacing-md) 0;
  ">
    Título do Cartão
  </h3>
  <p style="
    font-size: var(--font-size-base);
    color: var(--color-text-secondary);
    margin: 0 0 var(--spacing-lg) 0;
  ">
    Descrição do cartão com texto secundário.
  </p>
  <button class="button primary">Ação</button>
</div>
```

### Boas Práticas

1. **Use variáveis CSS em vez de valores hard-coded**
   ```css
   /* ✅ Bom */
   color: var(--color-text-primary);
   
   /* ❌ Evitar */
   color: #1A1A1A;
   ```

2. **Mantenha hierarquia visual clara**
   - H1: 48px, weight 800
   - H2: 36px, weight 700
   - Corpo: 16px, weight 400

3. **Espaçamento consistente**
   - Use múltiplos de `--spacing-md` (16px)
   - Exemplo: lg = 24px, xl = 32px

4. **Cores com propósito**
   - Verde: ações principais, progresso, sucesso
   - Cinza: textos secundários, neutral
   - Vermelho: erros e alertas críticos

5. **Transições suaves**
   - Use `--transition-base` para interações normais
   - Use `--transition-fast` para feedbacks rápidos

---

## 🎨 Paleta em Prática

```css
/* Header */
background: var(--color-surface);
border-bottom: 1px solid var(--color-border);

/* Hero Section */
background: linear-gradient(
  180deg,
  var(--color-bg-light),
  var(--color-bg-lighter)
);
color: var(--color-text-primary);

/* Feature Cards */
background: var(--color-surface);
box-shadow: var(--shadow-md);
border-radius: var(--border-radius-lg);

/* CTA Button */
background: var(--color-primary);
color: white;
transition: all var(--transition-base);

/* Hover State */
background: var(--color-primary-dark);
box-shadow: var(--shadow-lg);
```

---

## 📝 Notas

- O design system está totalmente documentado em CSS variables
- Todas as cores, fontes e espaçamentos estão centralizados em `:root`
- Mudanças globais podem ser feitas alterando apenas as variáveis
- Compatível com temas escuros (future-proof)
- Segue padrões de design moderno (baseado em sistemas como Tailwind, Material Design)

---

**Última atualização**: Junho 2026
**Status**: ✅ Ativo e em produção
