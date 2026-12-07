# 👨‍💻 Iarley Marques · Portfólio

Portfólio pessoal de **Iarley Marques**, desenvolvedor web full stack de Cascavel (CE), focado em aplicações web e inteligência artificial aplicada.

O site reúne meus projetos em produção, habilidades, experiência, formação, certificações e formas de contato em uma página única, com tema escuro e claro.

> 🔗 **Acesse:** _adicione aqui a URL do portfólio publicado_

---

## 🚀 Projetos em destaque

| Projeto | O que é | Links |
|---|---|---|
| **CorrEnem** | Corretor de redações do ENEM com IA e OCR, com nota nas 5 competências | [Online](https://correnem.up.railway.app) · [Código](https://github.com/iarleymarques55-design/CorrEnem) |
| **AgroBot** | Assistente agronômico com IA, análise de fotos da lavoura e laudos em PDF/Word | [Online](https://agrobot.up.railway.app) · [Código](https://github.com/iarleymarques55-design/agrobot-atualizado) |
| **BemCicatri** | Sistema clínico offline-first para acompanhar o tratamento de úlceras diabéticas | [Online](https://bemcicatri-2-production-37a0.up.railway.app) |
| **Álbum de Figurinhas** | Álbum virtual com páginas que viram como um livro e API em FastAPI (Imersão Alura) | [Código](https://github.com/iarleymarques55-design/album-meu) |

---

## ✨ Sobre o site

- 🧭 **Página única** com navegação por âncoras: Início, Sobre, Projetos, Habilidades, Experiência, Formação, Certificações e Contato
- 🌗 **Tema escuro e claro**, com a escolha salva no navegador
- 📱 **Layout responsivo** para celular, tablet e desktop
- 🗂️ **Conteúdo centralizado** em um único arquivo de dados, sem precisar mexer nos componentes
- 📧 **Contato direto** por e-mail (abre o Gmail já com o destinatário), LinkedIn e GitHub

---

## 🛠️ Tecnologias

- [React 19](https://react.dev/)
- [Vite](https://vite.dev/)
- [Tailwind CSS](https://tailwindcss.com/) (via `@tailwindcss/vite`)
- [Lucide React](https://lucide.dev/) para ícones
- Google Fonts: **Inter** (textos) e **Caveat** (detalhes manuscritos)

---

## 📂 Estrutura do projeto

```text
portfolio/
├── index.html                # HTML base, fontes e metadados
├── vite.config.js
├── package.json
├── SOBRE.md                  # Conteúdo completo do portfólio em texto
├── public/                   # Foto, telas dos projetos, logos das certificações e favicon
└── src/
    ├── main.jsx              # Ponto de entrada
    ├── App.jsx               # Monta as seções da página
    ├── index.css             # Cores dos temas, fontes e estilos globais
    ├── data/
    │   └── portfolioData.js  # Todo o conteúdo do site
    └── components/
        ├── Navbar.jsx        # Menu e botão de tema
        ├── Hero.jsx          # Apresentação, "Sobre" e números em destaque
        ├── Projects.jsx
        ├── Skills.jsx
        ├── Experience.jsx    # Experiência e formação
        ├── Certifications.jsx
        ├── Contact.jsx
        ├── Footer.jsx
        └── Icons.jsx
```

---

## 💻 Como rodar localmente

**Pré-requisito:** Node.js 18 ou superior.

```bash
git clone https://github.com/iarleymarques55-design/portfolio.git
cd portfolio
npm install
npm run dev        # abre em http://localhost:5173
```

Outros comandos:

```bash
npm run build      # gera a versão de produção na pasta dist/
npm run preview    # testa a versão de produção localmente
```

---

## ✏️ Como atualizar o conteúdo

Quase tudo o que aparece no site está em **`src/data/portfolioData.js`**:

| O que mudar | Onde |
|---|---|
| Nome, bio, links e status | `personalInfo` |
| Números em destaque | `stats` |
| Projetos | `projects` |
| Experiência e formação | `experiences` e `education` |
| Certificações | `certifications` |

Dois campos opcionais em `personalInfo` ativam recursos extras:
- `whatsapp`: mostra o WhatsApp na seção de contato
- `resume`: caminho de um PDF dentro de `public/` (ex.: `"/curriculo.pdf"`) para exibir o botão **Baixar currículo**

As imagens (foto, telas dos projetos e logos) ficam em `public/`.

---

## ☁️ Deploy

O site é estático: depois de `npm run build`, a pasta `dist/` pode ser publicada em qualquer serviço como Vercel, Netlify, GitHub Pages ou Railway.

---

## 📫 Contato

| Canal | Link |
|---|---|
| 📧 E-mail | [iarleymarques028@gmail.com](mailto:iarleymarques028@gmail.com) |
| 💼 LinkedIn | [linkedin.com/in/iarley-marques23](https://linkedin.com/in/iarley-marques23) |
| 🐙 GitHub | [github.com/iarleymarques55-design](https://github.com/iarleymarques55-design) |

---

<p align="center"><b>Iarley Marques</b> · Desenvolvedor Full Stack & IA · Cascavel, CE</p>
