# Nuxt 4.6.4 + Vite 8.4.0: build fails on `unctx`

```sh
npm install
npm run build
```

The server build fails with `EXTERNAL_MODULES_CANNOT_BE_TRANSFORMED_TO_MODULES` on `unctx`.

It builds if you:

- remove `app/pages/index.vue` or `app/middleware/check.global.ts`, or
- pin Vite to 8.3.8: `npm install vite@8.3.8`
