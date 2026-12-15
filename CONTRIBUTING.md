# Contributing

## Setup

```bash
npm ci
npm run build
```

## Checks

```bash
npm test
npm run build
```

Context compression must stay reversible: originals belong in the local
vault/cache, never silently dropped.
