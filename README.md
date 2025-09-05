# ISA IKEA CV — Astro + React + Tailwind

Web CV interactivo (sin foto) inspirado en wodniack.dev. Ready para Vercel. Contenido temporal en código; luego puedes moverlo a Notion CMS.

## 🚀 Uso local
```bash
npm i
npm run dev
```

Abre http://localhost:4321

## 📦 Estructura
- `src/pages/index.astro` → página principal.
- `src/components/CVInteractive.jsx` → componente con tu contenido (editable).
- `src/styles/main.css` → Tailwind.
- `public/cv/isabella-bustamante-cv.pdf` → coloca aquí tu CV PDF para el botón “Descargar CV”.

## ☁️ Deploy en Vercel
1) Crea un repo en GitHub y sube estos archivos.
2) En https://vercel.com importa tu repo → Framework **Astro** (build por defecto).
3) Abre la URL pública y prueba (formulario, links, etc.).

## 🧠 (Opcional) Notion CMS
- Crea una integración en https://www.notion.so/my-integrations y copia el **Internal Integration Token**.
- Crea bases para `Perfil`, `Experiencia`, `Proyectos`, `Habilidades`, `Valores`.
- Comparte las páginas con tu integración.
- Añade variables en Vercel → Settings → Environment Variables:
  - `NOTION_TOKEN` = tu token
  - `NOTION_DATABASE_PROFILE` = id base Perfil
  - `NOTION_DATABASE_EXPERIENCE` = id base Experiencia
  - `NOTION_DATABASE_PROJECTS` = id base Proyectos
  - `NOTION_DATABASE_SKILLS` = id base Habilidades
  - `NOTION_DATABASE_VALUES` = id base Valores
- Luego reemplaza el objeto `cmsData` por un fetch a la API de Notion.

## ✅ Checklist
- [ ] Subir PDF a `public/cv/isabella-bustamante-cv.pdf`
- [ ] Revisar textos (Sobre mí, bullets, métricas)
- [ ] Probar formulario (FormSubmit)
- [ ] Conectar dominio (opcional)
