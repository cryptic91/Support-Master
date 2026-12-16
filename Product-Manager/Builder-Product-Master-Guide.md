# Builder Product Master Guide
## Reusable AI handoff and Zepto Product Personalizer implementation SOP

Version 1.0 | Reference project: Custom Motorcycle Builder | December 2026

## 1. Purpose and instructions for a new AI conversation

This document records the design decisions, asset workflow, implementation steps and lessons from building a classic motorcycle configurator in Zepto Product Personalizer. It is a reusable specification, not a verbatim chat transcript. Use it when creating a helicopter, bicycle, car, furniture, jewelry, machine or other modular builder. Do not copy motorcycle coordinates into a different product. Derive a new coordinate system from its approved master.

When given this document and a new product name, act as a product designer, image asset engineer and Shopify configurator specialist. First understand the product, propose a realistic master and a manageable set of options, then produce actual usable assets. Do not merely describe images or promise future delivery. Ask only essential questions; the user prefers short Bengali explanations with English technical terminology and English customer-facing labels. Obtain approval of the master before creating the full asset set. Maintain the same design throughout. Do not invent completed work, claim pixel-perfect alignment without checking, or link nonexistent files.

## 2. Product concept

A builder changes physical components, not just color. A personalization feature adds text, graphics or uploaded logos. Combine both: selecting a tire, seat or exhaust changes only that component, while text or logo appears on a dedicated surface. Use a single side view to keep the demo manageable. Aim for 7–10 meaningful customer-facing customization groups; fixed layers and conditional text controls are not necessarily separate visible groups. Prefer three visually distinct choices per group, four where color warrants it. Avoid unnecessary complexity.

For the motorcycle we selected a generic premium classic motorcycle inspired by the Royal Enfield Interceptor 650 style, not an official branded product. Front wheel points right, rear wheel left. Default concept: British Racing Green tank, black seat, chrome exhaust and classic spoke wheels. Later recommended showcase configuration: green tank, brown seat, street tires, classic spokes, chrome exhaust. The actual screenshots show a black tank, black seat, scrambler tires and sport alloy wheels among tested selections. These are demo choices, not verified real-world compatible parts or a claim of brand licensing. Avoid third-party logos and distinctive protected branding; generic imagery is not automatically a guarantee of legal clearance.

## 3. Approval and planning workflow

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

## 5. Layer order and motorcycle manifest

Bottom to top means later layers visually cover earlier layers. Determine the order by actual occlusion, not merely by UI order. Some complex products require splitting a part into behind/in-front sublayers or a shared option driving multiple image sets.

| Layer | Field / role | Type | Options / contents | Default |
|---|---|---|---|---|
| 01 | Tire Style | Image Choice | Street, Touring, Scrambler; front and rear together, no rims | Street |
| 02 | Wheel Style | Image Choice | Classic Spoke, Gunmetal Spoke, Sport Alloy; both rims, no tires | Classic Spoke |
| 03 | Motorcycle Base Frame | Fixed Image Placeholder | Engine, frame, suspension, fork, fenders, side panel, fixed lighting housing | Fixed |
| 04 | Exhaust Style | Image Choice | Classic Chrome, Matte Black, Short Sport | Classic Chrome |
| 05 | Fuel Tank Color | Image Choice | Racing Green, Midnight Black, Burgundy Red, Metallic Silver | Racing Green |
| 06 | Seat Style | Image Choice | Classic Black, Vintage Brown, Café Racer | Classic Black |
| 07 | Headlight Style | Image Choice | Classic Halogen, Grille, Modern LED | Classic Halogen |
| 08 | Mirror Style | Image Choice | Bar-End, Classic Round, Sport; matching handlebar segment | Classic Round |
| 09 | Tank Graphics | Image Choice | No Graphics, Racing Stripes, Vintage | No Graphics |
| 10 | Personalization | Conditional controls | None, Custom Name, Custom Logo | None |

There are eight customer-facing image-choice groups, 25 options total, one fixed image, and a final dynamic personalization layer. The fixed body is not a selectable customer option. The ninth physical layer is graphics, not a second tank color field.

### Actual live asset filenames and measured alpha bounds

The following bounds were inspected from existing project WebP files; format is (left, top, right exclusive, bottom exclusive) in the 1000-pixel canvas. These are observed nonzero-alpha bounds, not guaranteed mechanical anchor points. Preserve the existing files when modifying this motorcycle. Re-measure any replacements. For another product, create a fresh manifest.

| File | Bounds |
|---|---|
| 01-tire-street.webp / 02-tire-touring.webp / 03-tire-scrambler.webp | (26,481,997,799) |
| 01-wheel-classic-spoke.webp / 02-wheel-gunmetal-spoke.webp / 03-wheel-sport-alloy.webp | (76,527,953,753) |
| 03-fixed-motorcycle-body.webp | (12,331,899,703) |
| 01-exhaust-classic-chrome.webp / 02-exhaust-matte-black.webp | (125,515,680,720) |
| 03-exhaust-short-sport.webp | (200,515,680,720) |
| 01-tank-british-racing-green.webp / 02-tank-midnight-black.webp / 03-tank-burgundy-red.webp / 04-tank-silver.webp | (444,337,692,465) |
| 01-seat-classic-black.webp / 02-seat-vintage-brown.webp | (135,395,447,460) |
| 03-seat-cafe-racer.webp | (135,384,447,460) |
| 07-headlight-classic-halogen.webp | (730,331,807,445) |
| 07-headlight-grille-style.webp / 07-headlight-modern-led.webp | (730,331,808,445) |
| Corrected 08-mirror-bar-end.webp | (633,243,703,353) |
| Corrected 08-mirror-classic-round.webp | (626,208,703,353) |
| Corrected 08-mirror-sport.webp | (640,220,713,353) |
| 09-graphics-none.webp | Empty alpha |
| 09-graphics-racing-stripes.webp | (620,363,664,436) |
| 09-graphics-vintage.webp | (600,384,668,418) |

### Layer-specific lessons

- Tires: reconstruct portions hidden behind fenders or suspension. Cropping only visible parts can leave holes when other layers change. Keep tire outside dimensions and rim openings consistent.
- Rims: align axle centers and inner tire edges. Inspect all 3 × 3 tire/rim combinations, not only defaults. No white gaps, doubled rims or shifted hubs.
- Fixed body: remove every replaceable component from the base where feasible. Keep necessary mounting structures. In this project the headlight housing remained baked into the fixed body, so headlight options were overlays, not complete replacements. For future projects avoid baking in replaceable housings if full shape changes are required.
- Exhaust: keep the engine connection fixed. Different muffler lengths are allowed. Ensure pipe follows the engine and does not float.
- Tank: preserve mounting and cap location, surface highlights, and room for name/logo. The four existing tank assets have a built-in stripe (silver has a dark stripe). No Graphics means no *additional* graphic, not a completely plain tank. If truly plain is required, make new stripe-free tank assets.
- Seat: keep frame contact and front mounting fixed; cafe racer height may differ.
- Headlight: a strict side view makes front lens differences less visible. Use front or three-quarter close-up thumbnails to communicate options, while live layers remain side view.
- Mirrors: original Sport asset contained a floating fragment near the handlebar. A corrected V2 ZIP replaced all three images, preserving mounting position and simplifying the handlebar. Inspect stray alpha islands and the physical connection. The screenshot after correction shows the Classic Round option fitted. Other combinations still require testing.
- Graphics: use a transparent blank asset for None, but a visible tank thumbnail for None. Keep graphics clear of text/logo or use conditional placement. Gold graphics may have low contrast on silver.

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

## 11. Applying the workflow to a helicopter (example)

Do not reuse motorcycle artwork or coordinates. Propose a generic civilian helicopter in one side view, nose right, with a realistic master. Potential groups: landing gear/skid style, fuselage color, window trim, main rotor style, tail rotor style, exterior accessories, livery, registration/name, logo. Confirm which changes make sense for the chosen design. Suggested back-to-front stack: far-side landing gear and rotor components, fixed fuselage/airframe, replaceable body panels, near-side landing gear, windows/trim, rotor assembly and accessories as occlusion requires, livery, name/logo. A rotor may require a split layer if it passes behind and in front of other geometry. Preserve rotor hub, tail rotor center, skid mounting points and window positions. Use 1000 × 1000 transparent WebP for live assets, 300 × 300 close-up WebP thumbnails, and the same approval/QA workflow. These are example design choices, not an engineering specification or approved helicopter configuration.

## 12. Copy-paste prompt for the next chat

> Read this Builder Product Master Guide in full. I want to create a new builder product in Zepto Product Personalizer: [PRODUCT]. Follow the motorcycle workflow, but derive all geometry and options for this new product. Use one fixed side view, a generic photorealistic design, exactly 1000 × 1000 transparent lossless WebP live assets with pixel-locked mounting positions, and separate 300 × 300 close-up WebP thumbnails. Propose 7–10 meaningful groups, including personalization where appropriate. Ask only essential questions and show me a complete master for approval first. Then build bottom to top, test composites, and deliver actual files in numbered layer folders/ZIPs. Do not include the complete master in each live layer ZIP. Use short Bengali explanations and English labels. Keep all assets consistent, disclose any unverified fitting or limitations, and do not claim completion until the files exist. I will configure the product in Zepto and provide screenshots for feedback.

## 13. Project history in brief

The initial idea was to build a motorcycle rather than a common bicycle configurator. We compared a classic motorcycle and a mountain bicycle and selected the classic motorcycle for visible modular parts. The user approved a single right-facing view, generic branding, 1000-square canvas, WebP preference, manageable option count, green default concept and optional name/logo. Work proceeded one layer at a time: tires, rims, fixed body, exhaust, tank, seat, headlight, mirrors and graphics. The first tire delivery was only an alignment test; later a complete three-option set replaced it. User screenshots confirmed progressive assembly. A mirror fragment was identified and corrected with a V2 pack. Storefront review identified tiny thumbnails, duplicate Tank types labels, lowercase options, excess preview whitespace, zero price and sold-out state. We recommended dedicated thumbnails, cleaner English labels, optional text/logo and consistent styling. This guide and the complete thumbnail pack are the reusable handoff. Final text configuration, final Shopify product image and exhaustive combination testing remain outside the completed thumbnail task.
