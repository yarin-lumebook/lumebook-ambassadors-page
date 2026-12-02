# LumeBook ambassador page (review copy)

A proposal for https://lumebook.com/IL/he/ambassadors: one short, step by step page for UGC creators of all three products (kids books, gift books, photo albums). Live review copy: https://lumebook-ambassadors-v3.vercel.app (not indexed). The sign up form is a mock: it sends nothing and prints the request it would send in the browser console.

Open on one product with `?product=kids`, `?product=gift` or `?product=album`.

This repo holds the built, self-contained site. The working page is edited in the LumeBook project (`sites/lumebook-ambassadors-v3/`, the edit button on localhost:8780) and copied here by its `build_web.py`.

- `index.html`: the page (HTML, CSS and script in one file)
- `img/`: the product option pictures, the creators' reels with their posters, the logo
