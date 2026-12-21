# Fresh Smile toothpaste

A one-page toothpaste shop: four colour-coded pastes, a cart, the offer code `SMILE15` and a demo checkout.
It is plain HTML with images, so there is no build step.

## Files

- `index.html`: the whole site (styles and script included)
- `img/`: product pictures (original 3D renders, free to use)
- `favicon.svg`: browser tab icon
- `404.html`: page shown for a wrong address
- `vercel.json`: Vercel settings (caching and security headers)

## Deploy to Vercel

Live site: https://fresh-smile-gamma.vercel.app (deploys automatically on every push to main).

Option 1, drag and drop: go to vercel.com/new, choose to deploy without Git, and upload this folder.

Option 2, Vercel CLI, run from this folder:

```bash
npx vercel
```

Then, for the live address:

```bash
npx vercel --prod
```

Option 3, GitHub: push this folder to a repository, then import it at vercel.com/new.
Use Framework Preset "Other", leave Build Command and Output Directory empty.

## Run locally

```bash
npx serve .
```

## Note

Checkout is a demo: orders are not sent or charged. To take real orders, connect a payment service such as Razorpay.
