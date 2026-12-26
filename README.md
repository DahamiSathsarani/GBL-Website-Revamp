# Global Bridge Labs Website

The company website for Global Bridge Labs, covering its web development, BPO/KPO, IT infrastructure and digital marketing services.

**Live site:** https://globalbridgelabs.com · **Preview:** https://gbl-website-revamp.vercel.app

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer%20Motion-0055FF?style=flat-square&logo=framer&logoColor=white)
![React Router](https://img.shields.io/badge/React%20Router-CA4245?style=flat-square&logo=reactrouter&logoColor=white)

![Home page](docs/images/home.jpg)

## Features

- Home page with services, partners, clients and success stories
- About Us and Leadership Team pages
- A page for each service: web development, BPO/KPO, IT infrastructure and digital marketing
- Products page
- Contact page with a map and a validated form that sends email through EmailJS
- Animated sections with Framer Motion

## Screenshots

**About us**

![About GBL page](docs/images/about.jpg)

**Our products**

![Our Products page](docs/images/products.jpg)

## Run it

You need Node.js and npm.

```bash
git clone https://github.com/DahamiSathsarani/GBL-Website-Revamp.git
cd GBL-Website-Revamp/frontend
npm install
npm run dev
```

The site opens at http://localhost:3000. Use `npm run build` for a production build.

The contact form uses the EmailJS keys in `src/component/ContactUsPageComponents/mapAndFormSection.jsx`. Replace them with your own if you reuse the form.

## Structure

```text
frontend/src/
├── pages/       One file per page
├── component/   Page sections and shared components
├── data/        Services, products and partners content
└── AppRoutes.js Page routes
```

## Known limitations

- The content is written into the source files, so text changes need a code change and a new deployment.
- The contact form depends on an EmailJS account.

## Contributors

- **[Dahami Sathsarani](https://github.com/DahamiSathsarani)**
- [ShamilNirash](https://github.com/ShamilNirash)
- [KChathuranga](https://github.com/KChathuranga)
