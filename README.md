# React-Portfolio-Website

A React version of the Agency template by Start Bootstrap, split into components and pages with client-side routing. The text, names and images are the template's placeholder content.

## Features

- Home page with services, portfolio, about timeline, team, client logos, contact form and footer
- Separate pages at `/about`, `/services`, `/portfolio`, `/team` and `/contact`
- Navigation bar that collapses on small screens
- Contact form that shows a browser alert on submit

## Built with

- React (Create React App)
- React Router
- Bootstrap, jQuery and Font Awesome, included in `public/vendor`

Formik and Yup are listed in `package.json` but are not used in the code.

## Project structure

- `src/App.js`: routes
- `src/components/Page/`: one component per page
- `src/components/Common/`: shared sections such as header, services, portfolio, team, contact and footer
- `src/components/Images/`: images imported by the components
- `public/css`, `public/js`, `public/vendor`: template styles, scripts and third-party libraries

## Getting started

```bash
npm install
npm start
```

The development server runs on http://localhost:3000. `npm run build` creates a production build in `build/`.

## Status and limitations

- Learning project from 2020. It uses older library versions, and its version of `react-scripts` predates Node.js 17, so an older Node.js release may be needed.
- The contact form does not send or store messages.
- Portfolio items link to a modal that is not included, and the social and footer links are placeholders.

## Credits

The design, styles and scripts come from [Agency by Start Bootstrap](https://github.com/BlackrockDigital/startbootstrap-agency), copyright 2013-2019 Start Bootstrap, MIT license.
