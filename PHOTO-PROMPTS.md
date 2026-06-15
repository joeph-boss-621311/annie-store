# Annie Super Store — Photo Prompt Sheet

Generate each image in **Ideogram.ai** or **Microsoft Designer**, then save it into
`assets/pics-vids/` using the **exact filename** shown. The site is already wired to
these names.

Keep every photo warm-toned and consistent so the whole site feels like one brand.

---

## 1. hero-store.jpg — (wide / landscape, ~16:9) — most important
> Wide interior photograph of a modern clean Nigerian supermarket, well-stocked bright
> aisles, warm inviting lighting, premium grocery store, shoppers browsing, deep green
> and warm tones, photorealistic editorial commercial photography.

If you can get a real photo of the actual Annie Super Store, use it here instead.

## 2. aisle-groceries.jpg — (~16:10)
> Neatly stocked grocery shelves with packaged provisions and pantry staples in a clean
> modern supermarket, warm bright lighting, organized, photorealistic.

## 3. aisle-protein.jpg — (~16:10)
> Fresh meat and protein display in a clean supermarket, well-lit refrigerated counter,
> appetizing and fresh, premium grocery photography, photorealistic.

## 4. aisle-frozen.jpg — (~16:10)
> Well-stocked supermarket freezer section with frozen foods behind glass doors, cool
> clean lighting, organized and modern, photorealistic.

## 5. aisle-household.jpg — (~16:10)
> Supermarket aisle with household cleaning supplies and cosmetics neatly arranged on
> shelves, warm bright lighting, clean and organized, photorealistic.

## 6. annie-interior.jpg — (portrait, ~4:5)
> Friendly Nigerian supermarket interior with a smiling cashier at a clean checkout
> counter, warm welcoming atmosphere, premium retail photography, photorealistic.

---

### After generating
1. Save each file into `AnnieSuperStore/assets/pics-vids/` with the exact name above.
2. Open `index.html` to confirm they load.
3. To wire them in permanently, the `.img-slot` divs swap to `<img>` tags — tell Atlas
   when photos are ready and it's a two-minute change.

---

# PRODUCT PHOTOS (category pages)

Each category page has 25 product cards, each with a square (1:1) image slot named
`CATEGORY-NN.jpg` (e.g. `groceries-01.jpg`, `protein-14.jpg`). The fastest route is
**one clean product shot per item** on a plain warm background.

General Ideogram prompt template (swap in the product name shown on each card):

> Clean product photograph of [PRODUCT NAME], single item centered on a plain warm
> neutral background, soft studio lighting, supermarket product shot, sharp focus,
> photorealistic, square crop.

Filenames per page:
- Groceries: groceries-01.jpg ... groceries-25.jpg
- Fresh Protein: protein-01.jpg ... protein-25.jpg
- Frozen Foods: frozen-01.jpg ... frozen-25.jpg
- Household: household-01.jpg ... household-25.jpg

Tip: you don't need all 100 before launching. The placeholders look intentional, so
you can roll out photos aisle by aisle. Tell Atlas when a batch is in and the swap to
real <img> tags is quick.
