# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projet

Site vitrine one-page statique de **BalBux** (import agroalimentaire Pérou → Europe, gamme QŌRI), déployé sur Vercel à `https://www.balbux.com`. Stack : Astro 6, Tailwind CSS v4, TypeScript strict. Node >= 22.12.

## Commandes

- `npm run dev` : serveur de dev sur `localhost:4321`
- `npm run build` : build statique dans `dist/`
- `npm run preview` : prévisualise le build
- `npx astro check` : vérification des types (pas de lint ni de tests dans le projet)

## Architecture

### Mode maintenance
`src/config.ts` exporte `MAINTENANCE_MODE`. Quand il vaut `true`, les deux pages affichent seulement `<Maintenance />` à la place du site complet. Il faut le repasser à `false` pour remettre le site en ligne.

### Pages et i18n
- Langues : `fr` (par défaut, sans préfixe d'URL), `es` et `en` (servies sous `/es/` et `/en/`). Le routing est configuré dans `astro.config.mjs`.
- `src/pages/index.astro` (fr) et `src/pages/[lang]/index.astro` (es/en via `getStaticPaths`) **dupliquent la même liste de sections**. Toute section ajoutée, retirée ou réordonnée doit être modifiée dans les deux fichiers.
- Chaque composant détermine lui-même sa langue avec `getLangFromUrl(Astro.url)` puis `useTranslations(lang)` (voir `src/i18n/utils.ts`). La langue n'est pas passée en prop.
- Tous les textes sont dans `src/i18n/ui.ts`, avec des clés plates du type `section.element`. Le type `TranslationKey` est dérivé des clés `fr` : une nouvelle clé doit d'abord être ajoutée en `fr`, puis en `es` et `en` (si une traduction manque, c'est le texte `fr` qui s'affiche).
- Certaines traductions contiennent du HTML (`<strong>`, etc.) et sont rendues avec `set:html`.
- Les images qui contiennent du texte ont des variantes par langue : `nom.jpg` (fr), `nom_es.webp`, `nom_en.webp`. Elles sont choisies dans le frontmatter du composant selon `lang`.

### Layout et SEO
`src/layouts/Layout.astro` centralise les meta (title et description issus de `ui.ts`), les liens hreflang, Open Graph, le JSON-LD (LocalBusiness/Organization/WebSite/WebPage avec les infos légales de l'entreprise), Google Fonts, Vercel Analytics et le composant `Toast`.

### Style
Tailwind v4 est configuré **dans le CSS** (`src/styles/global.css`, bloc `@theme`), sans `tailwind.config.js`. Les couleurs de marque (`balbux-*`, `cream-*`, `gold-*`, `slate-*`, `tricolor-*`) et les polices (`font-sans` = Plus Jakarta Sans, `font-serif` = Playfair Display) sont définies à cet endroit. Il faut réutiliser ces tokens plutôt que d'écrire des couleurs en dur.

### JS client
Le JS est minimal, écrit dans des `<script is:inline>`. `Toast.astro` expose les fonctions globales `window.showToast` et `window.copyToClipboard`, utilisées par exemple pour les boutons « copier l'email » de `Contacto.astro`.

## Conventions
- Les assets statiques sont dans `public/images/` et référencés par des chemins absolus (`/images/...`). On privilégie le format `.webp`.
- Les noms de composants et de clés mélangent le français et l'espagnol (`Histoire`, `QueHacemos`, `ParaQuienTrabajamos`, etc.) : garder les noms existants.
- `src/components/Pilares.astro` n'est importé nulle part actuellement.
- Les messages de commit suivent le format `feat/<description>`.
