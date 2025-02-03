# Template Dokumentation
## General

## Judaicalink-site
`judaicalink-site` uses [Hugo](https://gohugo.io/) as static site generator.

All the template files are unter `content/layouts`. The static assets are under `static` and then the according folder.

`npm` is not used, unlike labs.

All the three applications `site`, `labs` and `pubby-django` have their own separate templates.

If you are updating one template file you need to update all the other templates too!

The template system in site is different because of Hugo. But labs and pubby are analogous to each other.

Only in labs there is npm used to compile the static files!


The main template files are:

The Base Template in `base.html` or `index.html` in the root of the template folder.

The Main Menu/sidemenu in `partials/siedbar.html`.

The Header in `partials/header.html`.

The Footer in `partials/footer.html`.

In labs there is the pagination in `partials/pagination.html` for the search results.

There are different files for pages, like search pages and results pages.

Error pages exist for each application in their own template folders.



## Files
```
.
├── / content/
│   └── layouts/
│       ├── 400.html
│       ├── 401.html
│       ├── 403.html
│       ├── 404.html
│       ├── 408.html
│       ├── 410.html
│       ├── 500.html
│       ├── 502.html
│       ├── 503.html
│       ├── 504.html
│       ├── _default/
│       │   ├── list.html
│       │   └── single.html
│       ├── datasets/
│       │   └── single.html
│       ├── index.html
│       ├── news/
│       │   └── single.html
│       ├── partials/
│       │   ├── footer.html
│       │   ├── header.html
│       │   ├── newssidebar.html
│       │   ├── sidebar.html
│       │   └── statistics.html
│       └── section/
│           └── datasets.html
└── static/
    ├── css/
    │   ├── labs.css
    │   └── simplePagination.css
    ├── fonts/
    │   └── ...
    ├── img/
    │   └── ...
    ├── news/
    │   └── ...
    └── js/
        ├── activePageHighlighting.js
        ├── counter.js
        ├── jquery.simplePagination.js
        ├── npm.js
        └── search.js
```

### Error pages

The error pages are static and hardcoded.

## Labs

### Bulding the template

For building the template files you need to neet to use `npm`.


First install `nodejs` and `npm`.

Install webpack, the sass compiler, minify, gz, compress and vue.

`npm i` or `npm install`.


Run the build process: `npm run build`.

If you want you can enable the watchdog to compile on runtime in development: `npm run build:w`.

To compile only the sass files use: `npm run scss`.

To run `collectstatic` run: `npm run cs`, it run `python manage.py collectatic --no-input` automatically.

The build process will generate a `bundle.gz` and a source map (if in development mode) and all the source files are copies to the static folder.


#### Troubleshoot:

If the changes do not show up, clear the cache and reload.


## Files
In labs there are three apps: `search`, `cm_search` and `cm_e_search`. All use the same base template in `search`, but have differen search forms and search results pages.

```
.
└── src/
    ├── css/
    │   ├── labs.css
    │   └── simplePagination.css
    ├── img/
    │   └── ...
    ├── js/
    │   ├── activePageHighlighting.js
    │   ├── app.js
    │   ├── autocomplete.js
    │   ├── bootstrap.js
    │   ├── design.js
    │   ├── vue.config.js
    │   ├── scss
    │   ├── app.scss
    │   └── labs.scss
    ├── vue/
    │   ├── autocomplete.vue
    │   ├── filter.vue
    │   ├── filterSelect.vue
    │   └── search.vue
    └── templates/
        ├── contact/
        │   ├── contact.html
        │   ├── csrf_failure.html
        │   └── sent.html
        └── search/
            ├── all_search_nav.html
            ├── base.html
            ├── errors/
            │   ├── 400.html
            │   ├── 403.html
            │   ├── 404.html
            │   └── 500.html
            ├── partials/
            │   ├── footer.html
            │   ├── header.html
            │   ├── pagination.html
            │   └── sidebar.html
            ├── root.html
            ├── search_form.html
            ├── search_index.html
            └── search_result.html
```

## Pubby-Django

### Files

```
.
├── templates/
│   ├── errors/
│   │   ├── 400.html
│   │   ├── 403.html
│   │   ├── 404.html
│   │   └── 500.html
│   └── pubby/
│       ├── base.html
│       ├── issues.html
│       ├── object_link.html
│       ├── page.html
│       ├── partials/
│       │   ├── footer.html
│       │   ├── header.html
│       │   └── navbar.html
│       └── predicate_link.html
└── src/
    ├── css
    ├── fuseki.css
    ├── labs.css
    ├── styles.css
    ├── img/
    │   └── ...
    └── js/
        ├── design.js
        └── scripts.js
```