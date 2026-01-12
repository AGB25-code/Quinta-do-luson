# Quinta do Luson - Website HTML

Website oficial da Quinta do Luson em HTML/CSS/JS puro, com design elegante e sofisticado.

## 🌿 Características

### Design & Estética
- **Design minimalista e elegante** com foco em bem-estar e natureza
- **Paleta de cores natural** (Sage Green e Earth tones)
- **Tipografia sofisticada** (Cormorant Garamond + Inter)
- **Layout totalmente responsivo** mobile-first
- **Animações suaves** e transições elegantes
- **Efeito parallax** na secção hero
- **Gradient animado** no background

### Funcionalidades Interativas
- ✅ Navegação fixa com efeito de scroll
- ✅ Menu mobile hamburger animado
- ✅ Smooth scroll para todas as secções
- ✅ Animações on scroll (AOS-like)
- ✅ Galeria com filtros dinâmicos
- ✅ Formulário de contacto funcional
- ✅ Sistema de notificações
- ✅ Efeitos hover elaborados
- ✅ Contador animado nas estatísticas
- ✅ Lazy loading de imagens

### Performance & SEO
- ✅ HTML semântico
- ✅ Meta tags otimizadas
- ✅ Open Graph tags
- ✅ Código limpo e organizado
- ✅ Otimização de performance
- ✅ Acessibilidade (ARIA labels)

## 📁 Estrutura do Projeto

```
quinta-luson-html/
├── index.html          # Página principal
├── css/
│   └── styles.css      # Todos os estilos
├── js/
│   └── script.js       # Todas as interações
├── images/             # Pasta para imagens (adicionar)
└── README.md           # Esta documentação
```

## 🚀 Como Usar

### Abrir diretamente no browser

Basta clicar duas vezes no ficheiro `index.html` ou:

```bash
open index.html
```

### Usar com servidor local (recomendado)

Para uma experiência melhor, use um servidor local:

**Opção 1: Python**
```bash
cd quinta-luson-html
python -m http.server 8000
```
Abra: `http://localhost:8000`

**Opção 2: Node.js (http-server)**
```bash
npm install -g http-server
cd quinta-luson-html
http-server
```

**Opção 3: VS Code Live Server**
- Instale a extensão "Live Server"
- Clique direito no `index.html` → "Open with Live Server"

## 🎨 Paleta de Cores

### Sage (Verde Sálvia)
```css
--sage-50: #f6f7f6
--sage-100: #e8ebe9
--sage-200: #d1d7d3
--sage-300: #a8b5ae
--sage-400: #7a8e82
--sage-500: #5c7365  /* Principal */
--sage-600: #475a4f
--sage-700: #3a4940
--sage-800: #2f3a34
--sage-900: #1f2622
```

### Earth (Terra)
```css
--earth-50: #faf8f5
--earth-100: #f0ebe3
--earth-200: #e5ddd0
--earth-300: #d4c7b3
--earth-400: #b8a68e
--earth-500: #9d8670  /* Acento */
--earth-600: #7d6b59
```

## 📝 Personalização

### Alterar Textos
Edite diretamente o ficheiro `index.html`. Todos os textos estão organizados por secções.

### Adicionar Imagens Reais

1. Coloque as imagens na pasta `images/`
2. Substitua os elementos com classe `.image-placeholder` por:

```html
<img src="images/sua-imagem.jpg" alt="Descrição">
```

### Alterar Cores

Edite as variáveis CSS no início do ficheiro `css/styles.css`:

```css
:root {
    --sage-500: #5c7365;
    --earth-500: #9d8670;
    /* ... */
}
```

### Configurar Formulário

O formulário atualmente usa JavaScript local. Para enviar emails reais:

**Opção 1: Formspree**
```html
<form action="https://formspree.io/f/SEU_ID" method="POST">
```

**Opção 2: EmailJS**
- Registe-se em emailjs.com
- Configure o template
- Atualize o JavaScript

**Opção 3: Backend próprio**
- Configure endpoint no servidor
- Atualize a função de submit no `script.js`

## 🌐 Deploy

### GitHub Pages (Gratuito)
1. Crie repositório no GitHub
2. Faça upload dos ficheiros
3. Vá em Settings → Pages
4. Selecione branch main
5. Website estará em: `username.github.io/repo-name`

### Netlify (Gratuito)
1. Arraste a pasta para netlify.com/drop
2. Ou conecte o repositório GitHub
3. Deploy automático

### Vercel (Gratuito)
```bash
npm i -g vercel
cd quinta-luson-html
vercel
```

### Servidor tradicional
Faça upload via FTP/SFTP para o seu servidor.

## 🎯 Secções do Website

1. **Hero** - Secção de impacto com gradient animado
2. **Sobre** - Apresentação da quinta com estatísticas
3. **Experiências** - 6 tipos de experiências oferecidas
4. **Espaços** - 4 espaços principais com imagens
5. **Galeria** - Fotos com filtros por categoria
6. **Contacto** - Formulário e informações
7. **Footer** - Links, contactos e redes sociais

## 💻 Compatibilidade

- ✅ Chrome/Edge (versões recentes)
- ✅ Firefox (versões recentes)
- ✅ Safari (versões recentes)
- ✅ Mobile browsers (iOS/Android)

## 🔧 Tecnologias

- **HTML5** - Estrutura semântica
- **CSS3** - Estilos modernos (Grid, Flexbox, Custom Properties)
- **JavaScript ES6+** - Interatividade
- **Google Fonts** - Tipografia premium

## 📱 Responsividade

O website é totalmente responsivo com breakpoints em:
- Mobile: < 768px
- Tablet: 768px - 968px
- Desktop: > 968px

## ⚡ Performance

- Código minimalista e otimizado
- Animações com CSS transforms (GPU accelerated)
- Lazy loading de imagens
- Debounce em eventos de scroll
- Sem dependências externas

## 🎨 Recursos Visuais

- Gradient animado no hero
- Efeito parallax
- Animações on scroll
- Hover effects elaborados
- Transições suaves
- Filtros de galeria animados

## 📄 Licença

© 2025 Quinta do Luson. Todos os direitos reservados.

## 🤝 Suporte

Para questões ou suporte:
- Email: info@quintadoluson.pt
- Telefone: +351 000 000 000

---

**Website desenvolvido com atenção ao detalhe e foco na experiência do utilizador.**
