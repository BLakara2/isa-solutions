# ISA Solutions — Site vitrine

Site vitrine bilingue (FR/EN) d'**ISA Solutions**, startup malgache proposant des solutions techniques et technologiques à Antananarivo.

> « Votre imagination est la seule limite. »

## À propos

Ce dépôt contient le site officiel d'[ISA Solutions](https://isasolutions.mg). Il présente les trois pôles d'expertise de l'entreprise :

- **Outsourcing** — constitution d'équipes de développement web et logiciel dédiées, principalement pour des clients basés en Europe.
- **PaperCut** — intégration et accompagnement autour de la solution de gestion d'impression PaperCut.
- **Laser Labs** — atelier de gravure et découpe laser sur mesure (bois, acrylique, cuir, etc.).

Le site est disponible en français et en anglais, avec un sélecteur de langue intégré.

## Points forts

- **Bilingue** : parcours complet en français (`/fr/`) et en anglais (`/en/`).
- **Statique & rapide** : génération d'un site statique, léger et facile à héberger.
- **Design sur mesure** : mise en page soignée, animations d'apparition au défilement, typographies personnalisées.
- **Responsive** : expérience adaptée du mobile au grand écran.

## Stack technique

- [Astro](https://astro.build/) (v5) — générateur de site statique
- TypeScript (configuration stricte Astro)
- CSS personnalisé (sans framework)
- [pnpm](https://pnpm.io/) — gestionnaire de paquets

## Structure du projet

```text
.
├── public/                  # Assets statiques (images, icônes, favicon)
│   └── assets/img/
├── src/
│   ├── layouts/
│   │   └── BaseLayout.astro # Layout principal (header, footer, SEO de base)
│   ├── pages/
│   │   ├── index.astro      # Redirection vers /fr/
│   │   ├── fr/              # Pages en français
│   │   │   ├── index.astro
│   │   │   ├── outsourcing.astro
│   │   │   ├── papercut.astro
│   │   │   ├── laser.astro
│   │   │   └── contact.astro
│   │   └── en/              # Pages en anglais (même structure)
│   └── styles/
│       └── global.css       # Styles globaux
├── astro.config.mjs
├── package.json
└── tsconfig.json
```

## Démarrage

### Prérequis

- [Node.js](https://nodejs.org/) (version LTS recommandée)
- [pnpm](https://pnpm.io/installation)

### Installation

```bash
pnpm install
```

### Développement

Lancer le serveur de développement local :

```bash
pnpm dev
```

Le site est ensuite accessible sur `http://localhost:4321` (par défaut avec Astro).

### Build de production

Générer le site statique dans le dossier `dist/` :

```bash
pnpm build
```

### Prévisualisation du build

Prévisualiser localement le contenu de `dist/` :

```bash
pnpm preview
```

## Déploiement

Le site est configuré comme un site **statique** (`output: 'static'`) avec l'URL de production `https://isasolutions.mg` (voir `astro.config.mjs`).

Le dossier `dist/` généré peut être déployé sur n'importe quel hébergement de fichiers statiques (Netlify, Vercel, GitHub Pages, serveur Nginx/Apache, etc.).

## Contact

**ISA Solutions**  
Lot VB5A Faliarivo Ambanidia (près de Fiavo Hotel Ambatoroka)  
101 Antananarivo, Madagascar

- Téléphone : [+261 34 98 871 71](tel:+261349887171)
- Email : [contact@isasolutions.mg](mailto:contact@isasolutions.mg)
- [Facebook](https://www.facebook.com/isasolutions.mg)
- [LinkedIn](https://www.linkedin.com/company/isa-solutions-madagascar/)

---

© ISA Solutions — Antananarivo, Madagascar.
