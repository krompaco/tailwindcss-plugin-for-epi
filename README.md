# tailwindcss-plugin-for-epi

Boilerplate UI view for Optimizely CMS with Tailwind CSS and config somewhat mimicking Optimizely's design.

Get something with a similar look and feel without relying on setup that Optimizely has chosen.

The demo page only has static HTML, Tailwind CSS and an optional vanilla JS loading spinner.

## See how it looks
* [GitHub Pages showing the demo page](https://krompaco.github.io/tailwindcss-plugin-for-epi/)

## How to use

Set up the web fonts, don't hotlink as the demo page does.

Copy from `docs/index.html` and create as a ASP.NET layout file or use in a React component or whatever you can think of.

It should work great anywhere you want to use Tailwind CSS.

For buttons there are some extracted components added the Tailwind CSS way.

These are `epi-primary`, `epi-danger` and `epi-flat`.

To work in this repository, use node version specified in `.nvmrc` and run:

```
npm ci
npm run dev
```

Changes you do in `docs/index.html` should get CSS created and viewable directly by looking at index.html in a browser.

## Thank you!

* http://www.optimizely.com/
* https://tailwindcss.com/
* https://codepen.io/AshutoshD/pen/dMEGqM (the loading spinner)
