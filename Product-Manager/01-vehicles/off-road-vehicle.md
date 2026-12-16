# Off-Road Adventure Vehicle Builder — Standalone Blueprint

## AI execution brief

Build this product in Zepto Product Personalizer using the plan below. Communicate in Bengali, with English labels and filenames. Begin with a master image for approval, then create actual layer ZIPs, not just descriptions. Do not ask questions already answered here. If a required tool or source is unavailable, report it.

## Product concept

- Master design: right-facing rugged generic short-wheelbase SUV, olive body, black trim, studio side profile.
- Palette: Olive #536044; Sand #C5B18B; Graphite #34383B; Ivory #E7E2D7.
- Personalization surface: front door below window.
- Shopify title: Off-Road Adventure Vehicle Builder.
- Suggested demo base price: USD 6499. No claim of real manufacturing cost or compatibility.
- Default: first option in each group unless a dependency requires otherwise.
- Main product photo: square clean studio image of the approved default composite, no text, logos or UI; deliver separately after approval.

## Shopify description

Build your own off-road adventure vehicle with a selection of finishes, components and accessories. Explore combinations in the interactive live preview and add your own name or logo for a distinctive design. This configurator is a visual demonstration; actual availability and specifications must be confirmed before sale.

## Layer plan (bottom to top)

| Layer | Field | Options (first = default) | Anchor / dependency | Thumbnail |

|---|---|---|---|---|

| 01 | Tire Style | All-Terrain, Mud-Terrain, Highway | both axle centers and tire openings | single angled tire |

| 02 | Wheel Style | Steel, Beadlock, Alloy | both hubs inside tires | single rim |

| 03 | Base Chassis | Fixed | chassis and glass without removable accessories | whole base |

| 04 | Body Color | Olive, Sand, Graphite, Ivory | door seams and wheel arches | body panel |

| 05 | Front Bumper | Factory, Bull Bar, Expedition | front chassis rail | bumper close-up |

| 06 | Side Steps | None, Tubular, Rock Slider | sill mounts | step |

| 07 | Roof Rack | None, Low Profile, Expedition | roof rails | rack |

| 08 | Roof Accessories | None, Cargo Box, Recovery Boards | rack top, require rack | accessory |

| 09 | Auxiliary Lights | None, Round, LED Bar | bumper mount | front lens |

| 10 | Body Graphics | None, Mountain, Heritage Stripe | rear door clear of name | door sample |

| 11 | Personalization | None, Custom Name, Custom Logo | front door below window | optional icon |

The order is provisional until the approved master is inspected. Split foreground/background pieces when needed, especially overlapping mounts. Fixed rows use an Image Placeholder, not a customer choice. Color and material combinations that cannot be independent masks require compatible combined image sets and conditional logic. Do not imply mechanical compatibility.

## Asset manifest and delivery

| Layer | Expected live files |

|---|---|

| 01 | `01-tire-style-all-terrain.webp`, `01-tire-style-mud-terrain.webp`, `01-tire-style-highway.webp` |

| 02 | `02-wheel-style-steel.webp`, `02-wheel-style-beadlock.webp`, `02-wheel-style-alloy.webp` |

| 03 | `03-base-chassis-fixed.webp` |

| 04 | `04-body-color-olive.webp`, `04-body-color-sand.webp`, `04-body-color-graphite.webp`, `04-body-color-ivory.webp` |

| 05 | `05-front-bumper-factory.webp`, `05-front-bumper-bull-bar.webp`, `05-front-bumper-expedition.webp` |

| 06 | `06-side-steps-none.webp`, `06-side-steps-tubular.webp`, `06-side-steps-rock-slider.webp` |

| 07 | `07-roof-rack-none.webp`, `07-roof-rack-low-profile.webp`, `07-roof-rack-expedition.webp` |

| 08 | `08-roof-accessories-none.webp`, `08-roof-accessories-cargo-box.webp`, `08-roof-accessories-recovery-boards.webp` |

| 09 | `09-auxiliary-lights-none.webp`, `09-auxiliary-lights-round.webp`, `09-auxiliary-lights-led-bar.webp` |

| 10 | `10-body-graphics-none.webp`, `10-body-graphics-mountain.webp`, `10-body-graphics-heritage-stripe.webp` |

## Product-specific execution and QA

Freeze the camera for the right-facing rugged generic short-wheelbase SUV, olive body, black trim, studio side profile. Map each attachment in the table to measured x/y coordinates on the approved 1000 px master. Record alpha bounding boxes and shared anchors in manifest.csv; do not invent coordinates before the image exists. For each row, reconstruct hidden areas where needed, mask only the intended component, composite against the lower layers, and inspect its stated anchor. Test every option and all interacting pairs; check that None leaves no remnants. Inspect the default and extreme combinations at full size and mobile size.

Place dynamic text or logo on front door below window. Use a measured safe rectangle entirely inside that surface; keep clear of seams, hardware and graphics. Default font Cinzel Bold or Montserrat SemiBold, 12 characters, centered, with Gold #D4AF67, Ivory #F5F1E8, Silver #C0C0C0 and Black #151515. Choose contrasting default for the surface. Use conditional controls for None, Name and Logo; test long text and transparent uploads.

## Shared mandatory production SOP

This document records the design decisions, asset workflow, implementation steps and lessons from building a classic motorcycle configurator in Zepto Product Personalizer. It is a reusable specification, not a verbatim chat transcript. Use it when creating a helicopter, bicycle, car, furniture, jewelry, machine or other modular builder. Do not copy motorcycle coordinates into a different product. Derive a new coordinate system from its approved master.

When given this document and a new product name, act as a product designer, image asset engineer and Shopify configurator specialist. First understand the product, propose a realistic master and a manageable set of options, then produce actual usable assets. Do not merely describe images or promise future delivery. Ask only essential questions; the user prefers short Bengali explanations with English technical terminology and English customer-facing labels. Obtain approval of the master before creating the full asset set. Maintain the same design throughout. Do not invent completed work, claim pixel-perfect alignment without checking, or link nonexistent files.

### Workflow and live asset contract

1. Identify the product and reference style; show suitable reference or generated master imagery.
2. Decide view, orientation, realistic proportions, default appearance, branding, option count, and personalization surface.
3. Approve one master image. Preserve it privately as a reference; do not include it in every layer ZIP or use it as the live background when it contains replaceable parts.
4. Normalize the master to the final canvas once. Freeze its coordinate system, scale, camera, lighting, and mounting points.
5. Map the parts and occlusion relationships. Decide which are fixed, which are replaceable, which are decals, and which are dynamic text or uploads.
6. Make an asset manifest with layer number, file name, option label, bounding box, attachment points, and default.
7. Build bottom to top. Test each layer over previous layers before delivering. If the user wants all at once, deliver a single organized ZIP, but still test in sequence.
8. Configure in Zepto, test all options and representative combinations, fix artifacts, then make thumbnails and final Shopify product media.

## 4. Live preview asset contract (mandatory)

| Property | Requirement |
|---|---|
| Canvas | Exactly 1000 × 1000 pixels for every live image |
| Format | Lossless WebP with real alpha transparency preferred; PNG fallback |
| View | One fixed side view; front right for motorcycle |
| Background | Transparent; no baked white or checkerboard |
| Coordinates | Identical full-canvas coordinate system; origin top-left, x right, y down |
| Position | Part stays at its real mounting point, not centered on the canvas |
| Scale | Fixed relative to master; variations may change silhouette only where intended |
| Lighting | Consistent studio light, reflections and material treatment |
| Branding | Generic; leave personalization area blank |
| Delivery | Separate files per option, grouped by numbered layer |

Never crop the transparent margin of a live asset for delivery. A wheel near the bottom left must remain near the bottom left in its 1000 × 1000 image. If a choice affects both wheels, include both in one transparent image, with identical axle centers across choices. Do not confuse canvas dimensions with object dimensions. A short exhaust or taller seat may have a different bounding box but must share its attachment coordinates. Do not resize each layer independently to fill the canvas. Do not independently regenerate an entire vehicle for every option: it changes geometry and creates drift. Generate isolated part references, mask and transform them against the approved master. Use high-quality resampling and alpha-aware compositing. Save lossless WebP and reopen to verify dimensions and transparency. Keep original source images and masks privately for corrections.

### Implementation and lessons

## 6. Zepto implementation procedure

Create a Shopify product and a Zepto configuration named Custom Motorcycle Builder. Set live preview active. Use a blank/transparent background and a 1000 × 1000 design canvas. Do not load a full motorcycle as the background; it would duplicate replaceable parts. Add the fields in layer order or set their rendering order explicitly if the UI permits. The screenshots showed Image Choices, Image Placeholder, Basic/Personalizer/Advanced tabs, Image selection, Create Image Set, Default selection, Required, Additional Charge and Field Display. UI labels may vary with app versions.

For each selectable physical layer: create an Image Choices field; use the English label from the manifest; create/select an image set; upload only that layer's full-size WebP options; set default selection and Required where appropriate; preserve full canvas sizing and placement; assign each matching custom thumbnail separately; save and test. For the fixed body use an Image Placeholder (non-customer-facing) above rims and below exhaust. Do not use a thumbnail as the live asset. Keep all layers on the same origin and scale. If adjusting the visible preview framing, apply one shared transformation to the entire composition, never independently to individual parts. UI ordering can differ from render ordering if supported; verify before rearranging.

Set meaningful option names in Title Case, not filenames or lowercase strings. Avoid duplicate labels such as Tank types for both color and graphics. Prefer 3–4 thumbnails per row depending on screen width. Test desktop and mobile. The demo screenshots showed $0.00 and Sold out: configure actual Shopify price and inventory before showcasing a purchasable product. Suggested illustrative base price $6,499; graphics screenshot showed $50 Racing Stripes and $100 Vintage. These are demo prices, not real market prices or mandatory charges. Verify additional pricing and cart/checkout behavior separately.

## 7. Dedicated thumbnail asset contract

Live preview and thumbnail are two different assets. The live asset is transparent, full-canvas and position-locked. The thumbnail is a centered close-up that explains the option at small UI sizes. Never shrink the entire 1000-pixel transparent canvas into the thumbnail: the part becomes tiny and hard to distinguish.

Thumbnail specification: 300 × 300 px, WebP, neutral #F5F5F5 background, centered object, maximum width/height about 252 px (84%), consistent lighting, no text or price baked into the image. Preserve aspect ratio. For wide parts such as seats or exhausts, fit width without stretching; the area coverage will naturally be lower. Use the same crop/angle across options in a group. Use a higher-resolution original source if a small live overlay is too low-resolution. Do not introduce a materially different part just to make a thumbnail attractive.

| Group | Thumbnail treatment |
|---|---|
| Tires | One tire only, tread visible; crop one of the actual pair or use matching close-up |
| Wheels | One rim only, straight side view; spoke pattern clear |
| Fixed body | Optional internal reference thumbnail, never a customer choice |
| Exhaust | Complete isolated pipe/muffler, close-up |
| Fuel tank | Actual tank color and shape, no generic color-only replacement unless requested |
| Seat | Complete seat, leather and stitching visible |
| Headlight | Original front/three-quarter product close-up to show lens and grille |
| Mirror | Single complete mirror, no extra handlebar fragments |
| Tank graphics | Same black tank with each graphic applied; None shows baseline tank |

The delivered thumbnail pack contains 26 WebP files in nine numbered folders: 25 selectable thumbnails plus one internal fixed-body image. It was created from existing motorcycle assets and original close-up source images, not a new vehicle design. Street and Touring tires remain visually similar because their actual source designs are similar. Do not misrepresent them by inventing unrelated tread patterns. The contact sheet is a QA reference, not a Shopify upload asset.

## 8. Dynamic personalization (top layer)

Add a Personalization Type Button Choices field with None, Custom Name, Custom Logo. Use conditional logic: show Your Name and Name Color only for Custom Name; show Upload Your Logo only for Custom Logo. Default None. Do not require personalization when None is selected. Hide or clear inactive personalization from preview and order properties as supported by the app; test switching options.

Text settings: label Your Name; placeholder Enter your name; preview sample YOUR NAME (do not submit sample as actual customer input); max 12 characters; centered; rotation 0 degrees; Cinzel Bold or Montserrat SemiBold if available/licensed. Fit long names without overflowing. Recommended colors: Champagne Gold #D4AF67, Ivory White #F5F1E8, Metallic Silver #C0C0C0, Jet Black #151515. Black is recommended on silver, gold/ivory on dark tanks. Tank swatch references: green #12452E, black #191919, red #801C29, silver #B9BDC2.

Position text on the tank above the existing stripe, not across the cap, edge, or engine. A starting test rectangle for this motorcycle is x=505–610, y=385–425 on the 1000 canvas (estimated, not verified in Zepto). Start with a short name and adjust visually; the graphics extend into the right side of the tank, so check collisions. Use the same surface for logo uploads with aspect-ratio-preserving fit, no stretching, and a suitable transparent logo. Consider conditional graphic exclusions if overlap cannot be avoided. The user had not implemented text at the time of the review; these are proposed settings, not completed configuration.

## 9. Quality assurance and acceptance checklist

### Before delivery

- [ ] Every live asset opens and measures exactly 1000 × 1000.
- [ ] WebP retains alpha; corners transparent; None is entirely transparent where intended.
- [ ] No baked checkerboard, white halo, floating fragments, duplicated components or clipping.
- [ ] All alternatives share the same coordinate system and correct mounting points.
- [ ] Check against the approved master and a composite of all lower layers.
- [ ] Check silhouette, perspective, relative proportions, materials and lighting.
- [ ] Test every option at least once and critical interacting combinations; record what was actually tested.
- [ ] Check thumbnail dimensions 300 × 300, background and correct mapping to option.
- [ ] Verify ZIP contents, unique filenames and no unintended master images.
- [ ] State unresolved issues rather than claiming perfect fitting without evidence.

### In Zepto and Shopify

- [ ] Defaults produce a complete vehicle with no missing parts.
- [ ] Changing an option changes only its intended part; no layout jump.
- [ ] Tire/rim fit across all nine combinations; exhaust/frame, tank/seat, mirror/headlight fit.
- [ ] Graphics and name/logo fit all relevant tank colors; None removes only intended overlay.
- [ ] Custom thumbnails are readable at actual UI size; no blank choice tiles.
- [ ] Required fields, conditional visibility, additional charges and option names behave correctly.
- [ ] Mobile and desktop preview; check zoom and scrolling.
- [ ] Add to cart and checkout show expected options, prices and personalization properties; check order preview/download links where configured.
- [ ] Shopify price, inventory and product media are correct.

A visual composite is not proof of real-world mechanical compatibility. Do not claim that demo parts are safe or road-legal. The current motorcycle has been visually assembled in user screenshots, but not every combination or checkout flow has been independently verified.

## 10. Packaging and delivery

Use predictable names: NN-component-style.webp, lowercase ASCII and hyphens. Example live ZIP layer-01-tires.zip. A combined archive may contain live/01-tire-style/, live/02-wheel-style/, thumbnails/01-tire-style/, etc. Keep thumbnails separate from live images and avoid duplicate names in the same folder. For a one-layer handoff include only that layer's assets, plus an optional separate preview link. For a complete handoff include all requested folders, a manifest and a preview sheet. Keep source/master private unless requested. Shopify product media is a separate deliverable: a complete assembled bike in the approved default style, not an image layer. Produce it after final approval, using the exact assembled assets or a matching approved render. The user explicitly wanted to request this separately.



### Final delivery checklist

- Approved master and measured manifest; separate numbered layer folders with 1000 x 1000 lossless transparent WebP files.
- Dedicated 300 x 300 WebP thumbnails on #F5F5F5, centered close-ups, no live-layer cropping in the actual preview.
- One ZIP for all thumbnails, one ZIP per live layer or one organized archive as requested.
- Verify file existence, alpha, dimensions, ZIP integrity and composite alignment.
- Configure Shopify title, description, demo price, inventory, and main product image.
- Report untested combinations and any visual compromises. Do not claim assets are complete before generation and verification.
