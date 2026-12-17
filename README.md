# AVENQ — Digital Studio Website

A responsive React + Vite studio website inspired by the two supplied references:
- dark, warm account panel with password-strength feedback
- immersive blue/turquoise 3D fragrance product showcase

## Included
- Animated hero, navigation, hover states, scroll reveals and responsive layouts
- Interactive project cards and detail modals
- Live Three.js / WebGL fragrance bottle scene
- Services, pricing ($500–$3,000), process, studio credits and enquiry form
- Client login / registration interface prototype
- Creator credits: Benjamin Hoareau and Gabrielle Grondin

## Run locally

Install Node.js (LTS), then from this folder:

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. To create a production build:

```bash
npm run build
npm run preview
```

## Publish with GitHub + Cloudflare Pages

1. Create a new GitHub repository.
2. Upload the contents of this folder (not the enclosing ZIP).
3. In Cloudflare Pages, choose **Create a project → Connect to Git** and select the repository.
4. Framework preset: **Vite**. Build command: `npm run build`. Build output directory: `dist`.
5. Deploy. Cloudflare Pages will rebuild when you push changes to GitHub.

## Important before taking real orders

- **Authentication is currently a front-end prototype.** It does not create accounts or securely store passwords. For production, connect Supabase Auth (or another trusted authentication provider), configure email verification and password reset, and protect customer data server-side. Never store raw passwords in localStorage.
- **The contact form is currently a visual/demo form.** Connect a backend or form provider before publishing so enquiries are delivered to you.
- Replace concept portfolio content, prices, contact details and any placeholder copy with confirmed business information before launch.
- The 3D fragrance bottle is procedurally modelled in Three.js; no stock AI artwork is used for it.

## Credits
Founder / Creative Development: Benjamin Hoareau  
Collaborator / Co-creator: Gabrielle Grondin
