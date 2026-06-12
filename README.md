# Nuxt Island Function Prop Regression

Minimal reproduction for a regression introduced in **Nuxt 4.4.6** by [nuxt/nuxt#35077](https://github.com/nuxt/nuxt/pull/35077).

When a `.server.vue` (island) component receives a **function** as a prop, prerendering fails with:

```
[400] Invalid island request hash
```

## Reproduction

```bash
npm install
npx nuxi generate
```

### Expected

Both `/` and `/control` render successfully.

### Actual

- `/control` (no function prop) → ✅ renders fine
- `/` (function prop) → ❌ `[400] Invalid island request hash`

## Root cause

`computeIslandHash` (client-side) hashes props that include the function.
The function cannot be serialized over HTTP, so the server receives different props, computes a different hash, and rejects the request with 400.

This worked before 4.4.6 because there was no hash validation.
