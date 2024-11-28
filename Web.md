# Web

| **Web Language / Build Tool**             | **[Vite](https://vite.dev)** | **[Webpack](https://webpack.js.org/)** | **[Parcel](https://parceljs.org/)** | **[Rollup](https://rollupjs.org/)** | **[Snowpack](https://www.snowpack.dev/)** | **[Esbuild](https://esbuild.github.io/)** |
|-------------------------------------------|------------------------------|----------------------------------------|-------------------------------------|-------------------------------------|-------------------------------------------|-------------------------------------------|
| **Vanilla**                               | JS / TS                      | JS / TS                                | JS / TS                             | JS / TS                             | JS / TS                                   | JS / TS                                   |
| **[React](https://react.dev/)**           | JS / TS                      | JS / TS                                | JS / TS                             | JS / TS                             | JS / TS                                   | JS / TS                                   |
| **[Preact](https://preactjs.com/)**       | JS / TS                      | JS / TS                                | JS / TS                             | JS / TS                             | JS / TS                                   | JS / TS                                   |
| **[Vue](https://vuejs.org/)**             | JS / TS                      | JS / TS                                | JS / TS                             | JS / TS                             | JS / TS                                   | JS / TS                                   |
| **[Lit](https://lit.dev/)**               | JS / TS                      | JS / TS                                | JS / TS                             | JS / TS                             | JS / TS                                   | JS / TS                                   |
| **[Svelte](https://svelte.dev/)**         | JS / TS                      | -                                      | JS / TS                             | JS / TS                             | JS / TS                                   | JS / TS                                   |
| **[Angular](https://angularjs.org/)**     | -                            | JS / TS                                | -                                   | JS / TS                             | -                                         | -                                         |
| **[Ember](https://emberjs.com/)**         | -                            | JS / TS                                | -                                   | -                                   | -                                         | -                                         |
| **[Solid](https://www.solidjs.com/)**     | JS / TS                      | JS / TS                                | -                                   | JS / TS                             | -                                         | -                                         |
| **[Qwik](https://qwik.dev/)**             | JS / TS                      | -                                      | -                                   | -                                   | -                                         | -                                         |
| **[Backbone](https://backbonejs.org/)**   | -                            | JS / TS                                | -                                   | -                                   | -                                         | -                                         |
| **[Elm](https://elm-lang.org/)**          | -                            | -                                      | -                                   | -                                   | -                                         | -                                         |
| **[Inferno](https://www.infernojs.org/)** | -                            | -                                      | -                                   | -                                   | -                                         | -                                         |
| **[Nue](https://nuejs.org/)**             | -                            | -                                      | -                                   | -                                   | -                                         | -                                         |
- [Create App Dev](https://createapp.dev/): Create initial project structures.

## Create a new Project
[Create React App](https://github.com/facebook/create-react-app)
```sh
npx create-react-app
#or
npx create-react-app appName
```

[Vite](https://vitejs.dev/)
```sh
npm create vite@latest
#or
npm create vite@latest web -- --template react-ts
```

[Next.js](https://nextjs.org/) (Recommended)
```sh
npx create-next-app@latest --use-npm
#or
npx create-next-app@latest nextjs-blog --use-npm --example "https://github.com/vercel/next-learn/tree/master/basics/learn-starter"
```

[Gatsby](https://www.gatsbyjs.com/docs/)
```sh
npm init gatsby
#or
npm init gatsby -- -y -ts my-site-name
cd my-site-name
npm run develop
```

[Preact + Vite](https://preactjs.com/)
```sh
npm init preact
cd web
npm run dev
```

Install Dependencies:
```sh
npm i styled-components
npm install axios

```

Install Development Dependencies:
```sh
npm i @types/styled-components -D
npm install -D tailwindcss postcss autoprefixer
npm install @tailwindcss/forms
npx tailwindcss init
```

### Elixir Frameworks:
- [Phoenix](https://www.phoenixframework.org/)