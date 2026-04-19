# Minimal reproduction: Turbopack RAM exhaustion on misdetected workspace root

Reproduces a severe memory leak where `next dev` (Turbopack) consumes tens of GB
of RAM within seconds after opening `http://localhost:3000`, caused by an orphan
`package-lock.json` in a parent directory of the project.

## System

- Next.js 16.2.4 (Turbopack)
- Tailwind CSS v4 via `@tailwindcss/postcss`
- Windows 11 (also likely reproducible on other OSes)

## Steps to reproduce

1. Clone this repo to a nested path, e.g. `C:\Users\<you>\Desktop\next-turbopack-ram-repro`.
2. Create an **orphan** `package-lock.json` in a parent directory. On Windows, place it at `C:\Users\<you>\package-lock.json` with this content:

   ```json
   {
     "name": "orphan",
     "lockfileVersion": 3,
     "requires": true,
     "packages": {}
   }
   ```

   There must be **no** [package.json](cci:7://file:///c:/Users/BobCleaner/Desktop/CoreLab/package.json:0:0-0:0) next to it.

3. Install and start the dev server:

   ```bash
   npm install
   npm run dev
   ```

4. Observe the startup warning (expected):

   ```
   ⚠ Warning: Next.js inferred your workspace root, but it may not be correct.
    We detected multiple lockfiles and selected the directory of
    C:\Users\<you>\package-lock.json as the root directory.
   ```

5. Open `http://localhost:3000` in a browser.

## What happens

- The compiler throws `Can't resolve 'tailwindcss' in 'C:\Users\<you>\Desktop'` repeatedly.
- Node worker processes spawn without bound.
- RAM usage grows until the machine starts thrashing. In my case a single parent Node process reached **43,516 MB** within seconds (screenshot attached in the issue).

## What should happen

- The resolver error should be emitted **once**, not in a hot loop.
- Worker memory should be capped.
- If `turbopack.root` is set, downstream resolvers (PostCSS / `enhanced-resolve` / file watcher) should honor it — currently they do not fully.
- Empty / orphan `package-lock.json` files (no sibling [package.json](cci:7://file:///c:/Users/BobCleaner/Desktop/CoreLab/package.json:0:0-0:0)) should not be treated as workspace roots.

## Workarounds that fix it

Either one:

- **Delete** the orphan `C:\Users\<you>\package-lock.json`.
- Set `turbopack.root` in [next.config.ts](cci:7://file:///c:/Users/BobCleaner/Desktop/CoreLab/next.config.ts:0:0-0:0):

  ```ts
  const nextConfig: NextConfig = {
    turbopack: { root: __dirname },
  };
  ```

Both eliminate the warning and the RAM blow-up. But neither removes the underlying risk: the default behavior can still hang / OOM any Windows user who accidentally ran `npm install` in their home folder.