# SvelteKit Remote Functions – Form-based filter

A small, working example of **server-side filtering with a form-based [remote function](https://svelte.dev/docs/kit/remote-functions)** in SvelteKit. Two independent components (a filter form and a results grid) share one remote function, so neither has to pass data through `+page.svelte`.

**[Live demo](https://sveltekit-remote-functions.netlify.app/form-filter)** · **[Blog post: why and how](#background)**

> ⚠️ Remote functions are **experimental** in SvelteKit. The API may change between versions.

---

## Quick start

```sh
git clone https://github.com/vsheo/SvelteKit-Remote-Functions.git
cd SvelteKit-Remote-Functions
npm install
npm run dev
```

Then open [http://localhost:5173/form-filter](http://localhost:5173/form-filter), tick a few checkboxes and press **Apply**. The filtered result is also logged in your terminal, because the filtering runs on the server.

**Built with:** SvelteKit 2, Svelte 5 (runes), [Valibot](https://valibot.dev/) for validation, deployed with `adapter-netlify`.

---

## How it works

```mermaid
flowchart LR
    L["+layout.server.js<br/>(page load)"] -- "all images<br/>(initial data)" --> R
    F["FilterForm.svelte<br/>&lt;form {...RemoteFilter}&gt;"] -- "submit: id[], title[]" --> S
    subgraph Server
        S["filter.remote.ts<br/>filterImages"] --> V{"Valibot<br/>schema"}
        V -- valid --> D["getImages()<br/>+ filterList()"]
    end
    D -- "{ data: { images } }" --> RES(("RemoteFilter.result"))
    RES --> R["FilterResults.svelte<br/>$effect → $state"]
```

1. **Page load** – `+layout.server.js` calls `getImages()` and passes the full list to `FilterResults` as initial data.
2. **Submit** – `FilterForm` spreads the remote function onto the `<form>` (`{...RemoteFilter}`) and onto each checkbox (`{...RemoteFilter.fields.id.as('checkbox', '1')}`). SvelteKit generates the `action`, `method` and `name` attributes and submits the form without a full page reload.
3. **Validate** – on the server, the Valibot schema checks the input (`id?: string[]`, `title?: string[]`). Invalid input never reaches the handler.
4. **Filter** – the handler fetches fresh data with `getImages()`, filters it and returns `{ data: { images } }`.
5. **Render** – `FilterResults` imports the **same** `RemoteFilter` and reads `RemoteFilter.result`. An `$effect` copies the result into `$state`, so the grid updates reactively (with a View Transition when the browser supports it).

Because both components import the remote function directly, they don't depend on each other or on `+page.svelte` to pass filtered data around.

---

## Project structure

| File | Role |
| --- | --- |
| [`svelte.config.js`](svelte.config.js) | Enables `experimental.remoteFunctions` and Svelte's experimental `async` |
| [`src/lib/remote/filter.remote.ts`](src/lib/remote/filter.remote.ts) | The remote function: `form(schema, handler)` + the `filterList` helper |
| [`src/lib/remote/index.ts`](src/lib/remote/index.ts) | Re-exports `filterImages` as `RemoteFilter` |
| [`src/lib/server/images.js`](src/lib/server/images.js) | Shared data source (`getImages()`), used by both the layout load and the remote function |
| [`src/lib/components/FilterForm.svelte`](src/lib/components/FilterForm.svelte) | The form with checkboxes for ID and title |
| [`src/lib/components/FilterResults.svelte`](src/lib/components/FilterResults.svelte) | Renders the initial list, then the filtered result |
| [`src/routes/(form-filter)/form-filter/+layout.server.js`](<src/routes/(form-filter)/form-filter/+layout.server.js>) | Loads the initial data on page load |
| [`src/routes/(form-filter)/form-filter/+page.svelte`](<src/routes/(form-filter)/form-filter/+page.svelte>) | Puts the two components on the page |

The code contains inline comments that explain each step.

---

## Use it in your own project

1. Enable remote functions in `svelte.config.js`:
   ```js
   kit: { experimental: { remoteFunctions: true } },
   compilerOptions: { experimental: { async: true } }
   ```
2. Install Valibot: `npm install valibot`
3. Create a file ending in **`.remote.ts`** or **`.remote.js`** (for example in `src/lib/remote/`) and export a `form(...)` from `$app/server`.
4. Spread the remote function onto your `<form>` and its fields onto your inputs.
5. Read `yourForm.result` in any component that needs the result.

## Pitfalls I ran into

- **Remote functions only work in a `*.remote.ts` / `*.remote.js` file**, not in `+page.server.js` or `+layout.server.js`.
- **Keep the imports from the docs example.** `import { form } from '$app/server'` is required. Removing "unused" imports broke the example for me.
- **A plain `action` attribute doesn't work.** Let SvelteKit generate the attributes with `{...RemoteFilter}` and `{...RemoteFilter.fields.x.as(...)}`.
- **A remote function can't read data from `+layout.server.js`.** That data goes to the client. Put the fetch in a shared server module and call it from both.
- **You need runes to show the result.** `$state`, `$derived` and `$effect` make the results grid update when a new result arrives.
- **Start small.** Copy the docs example into a clean project first, then change one line at a time.

---

## Background

This repo belongs to my blog post about using form-based remote functions in a component-based architecture: why I chose this approach, how the data flows and which mistakes I made along the way.

👉 **[Read the blog post]([LINK-TO-YOUR-BLOG](https://github.com/vsheo/i-love-web/wiki/Sveltekit-remote-functions)])**

## Resources

- [SvelteKit docs – Remote functions](https://svelte.dev/docs/kit/remote-functions)
- [SvelteKit docs – `form` fields](https://svelte.dev/docs/kit/remote-functions#form-Fields)
- [Valibot](https://valibot.dev/)

## License

See [LICENSE](LICENSE).
