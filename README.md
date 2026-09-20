# Dawn Shopify Theme: Reusable Product Card

A reusable product card built on top of Shopify's Dawn theme. It is rendered from real product data inside a collection grid section and includes colour swatches, quick add to cart, and the badge, vendor and compare-at price states.

- **Repository:** https://github.com/cashcartislatt/dawn-shopify-theme
- **Development store:** https://assesment-dev-store.myshopify.com
- **Storefront password:** provided in the submission email

---

## What it does

| Feature | Behaviour |
|---|---|
| **Colour swatches** | Overlay the product image. Selecting a swatch updates the card image, the price and compare-at price, and the variant that the card links to and adds. |
| **Swatch overflow** | Only the swatches that fit are shown. A "+N" indicator covers the rest and links to the product page. |
| **Quick add** | The button on the image adds the selected variant to the cart with `fetch` (no page reload) and updates the cart icon and drawer. |
| **Quick add safety** | A failed request shows a message on the card. Repeated clicks are ignored while a request is running. The request times out after 15 seconds. |
| **Text block** | Vendor line, product title, secondary line (product type) and price. |
| **Hidden Figma layers** | "Clearance" badge, "Final Sale" badge, vendor line and compare-at (was) price. See the table below. |

---

## Where the code lives

Everything is in one self-contained section file, so it can be pasted straight into a theme:

```
sections/featured-collection.liquid
```

The file contains, in order:

1. **CSS**: card styles inside the section's `{% style %}` block, scoped to `.pcc`.
2. **Markup**: the section's grid, with the card markup rendered for each product.
3. **JavaScript**: one delegated click handler in an inline `<script>`, guarded so it only initialises once per page.
4. **Schema**: the section settings.

The card markup and script don't depend on the grid, so the card can be moved into any other grid or slider by copying the card block and the CSS and script.

---

## When each state appears

| State | Shown when |
|---|---|
| **Clearance** badge | The product has the tag `clearance` |
| **Final Sale** badge | The product has the tag `final-sale` (a tag written as `final sale` also matches) |
| **Sold out** badge | The selected variant is unavailable. This covers a fully sold-out product and a single sold-out variant. The add button is disabled and the image is faded. |
| **Vendor line** | The product has a vendor and "Show vendor" is switched on in the section settings |
| **Compare-at (was) price** | The selected variant's compare-at price is higher than its price. The price turns to the sale colour and the old price is struck through. |
| **Swatch row** | The product has a Color / Colour option with more than one value |
| **Sold-out swatch** | Every variant of that colour is unavailable. The swatch is faded with a diagonal strike. |

The two badge tag names can be changed in the section settings ("Tag that shows the Clearance badge" and "Tag that shows the Final Sale badge").

---

## Data cases

| Case | How the card handles it |
|---|---|
| One colour | No swatch row (nothing to choose). The card still adds and links normally. |
| Twelve colours | Swatches that fit are shown, and "+N" covers the rest. The selected colour is always kept visible. |
| Sold-out product | "Sold out" badge, faded image, add button disabled |
| Sold-out single variant | Its swatch is struck through. Selecting it shows the badge and disables the add button. Other colours still work. |
| No compare-at price | Only the regular price is shown |
| With compare-at price | Sale price plus struck-through original price, updating per selected colour |
| Very long title | Limited to two lines with an ellipsis. The full title is available on hover. |
| Missing image | A placeholder image is shown. If a colour has no photo, the current image stays. |

---

## How to test

1. Open the store and enter the storefront password.
2. In the theme editor, add or open the **Featured collection** section and choose a collection.
3. Use collections that contain products covering the cases above. Add the tags `clearance` and `final-sale` to a few products to see the badges.
4. Check swatch selection, quick add with an empty cart, and quick add on a product that is already at its stock limit to see the error message.
5. Resize the browser to check the 2-column mobile layout and the swatch overflow.

---

## Customising

- **Colours, radii and badge styles:** the CSS variables at the top of the card styles (they start with `--pcc-`).
- **Image shape:** the section's "Image ratio" and "Portrait image height" settings.
- **Badge tags and vendor line:** the section settings listed above.

---

## Design decisions and assumptions

- **Badges follow product tags**, because a tag is the simplest merchant-controlled signal in Shopify and needs no code change to switch a badge on or off.
- **A single colour hides the swatch row**, since there is nothing to choose.
- **Each swatch picks the first available variant of its colour.** If a product also has other options such as size, quick add adds that variant.
- **The card image is updated through both `src` and `srcset`.** The browser prefers `srcset`, so updating only `src` would not change the picture.
- **Cart updates use Dawn's own cart drawer or notification** when present, and fall back to refreshing the cart icon otherwise.

---

## Browser support

Current versions of Chrome, Safari, Firefox and Edge. The swatch overflow uses `ResizeObserver`, and without it the swatch row falls back to being clipped on resize.
