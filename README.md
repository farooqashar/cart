# Shopping Cart (Vue.js)

A single-page product page and shopping cart built with Vue 3 (loaded from the unpkg CDN, no build step). It shows one product, "Baseball Hats", in two variants and lets visitors add or remove it from a cart and leave reviews.

Live site: https://cart-sand.vercel.app/

## Features

- Product display with two variants (FBI and NY Islanders hats); hovering a color circle switches the image and stock status
- In-stock / out-of-stock state that disables the cart buttons
- Add to Cart / Remove Item with a running cart count in the header
- Sale banner and shipping price (free for premium users, otherwise 17.99)
- Review form (name, review, 1-5 rating, "would you recommend?") with validation, plus a list of submitted reviews
- Animated background gradient and title color cycling in CSS

## Tech stack

- Vue 3.0.11 via CDN (`Vue.createApp` with globally registered components)
- Plain HTML, CSS and JavaScript
- Hosted on Vercel

## Run locally

No install or build is needed. Serve the folder with any static server, for example:

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

Then open http://localhost:8080/. An internet connection is needed to load Vue from unpkg.

## Project structure

```
index.html                  Page markup; loads Vue, main.js and the components
main.js                     Root Vue app (cart state, add/remove handlers)
components/
  ProductDisplay.js         Product image, info, variants and cart buttons
  ReviewForm.js             Review submission form
  AllReviews.js             List of submitted reviews
  ProductDetails.js         Product details list (registered, currently unused)
assets/
  styles.css                Styles and animations
  images/                   Product images
```
