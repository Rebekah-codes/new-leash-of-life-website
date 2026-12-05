# new-leash-of-life-website

Static site served by Express for Heroku deployment.

## Requirements

- Node.js 20-24
- npm 10+

## Local Development

```bash
npm install
npm start
```

App runs on <http://localhost:3000>.

## Adding Product Images

Product images belong in [`assets/images/products`](./assets/images/products).
Use one image per product, with a lowercase kebab-case filename and a `.webp`
extension where possible. The filename should match the product's `image` path
in [`js/products.js`](./js/products.js).

Products can also have multiple images. Use an `images` array when a product
has two or more views; the first image is shown initially and the product page
automatically provides arrows and selectable thumbnails:

```js
{
  id: 9,
  name: "Interactive Feather Wand",
  images: [
    "/assets/images/products/interactive-feather-wand-front.webp",
    "/assets/images/products/interactive-feather-wand-side.webp"
  ],
  // ...
}
```

Example:

```js
{
  id: 9,
  name: "Interactive Feather Wand",
  image: "/assets/images/products/interactive-feather-wand.webp",
  // ...
}
```

Recommended image preparation:

- Use a square or 4:3 image with the product centred on a clean background.
- Keep the source at least 800px wide.
- Prefer WebP; PNG and JPEG are also supported.
- Keep the product name in the `alt` text unless a more descriptive value is needed.

Missing images automatically use the built-in product placeholder, so catalogue
entries can be added before their photography is ready. Brand and campaign
images can be stored in [`assets/images/branding`](./assets/images/branding).

## Deploy To GitHub

```bash
git add .
git commit -m "your message"
git push origin main
```

## Deploy To Heroku (CLI)

### 1. Login

```bash
heroku login
```

### 2. Create app (first time only)

```bash
heroku create <your-app-name>
```

If the app already exists, connect the git remote:

```bash
heroku git:remote -a <your-app-name>
```

### 3. Deploy current main branch

```bash
git push heroku main
```

### 4. Verify deployment

```bash
heroku open
heroku logs --tail
```

## Notes

- If Heroku auto-deploy from GitHub is enabled, pushing to `main` can deploy automatically.
- Project start command is defined in `Procfile` and `package.json`.
