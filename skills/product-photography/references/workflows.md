# Monipix Product Photography — Specialized Workflows

## 1. Storefront Hero Packshots (Amazon / Shopify / Catalog)

Use when the user needs crisp, consistent product shots for catalog listings or hero galleries.

1. Call `upload_product_image` with the attached product photo or HTTPS URL.
2. Quote `scene: "studio"`, `aspect_ratio: "1:1"` (or `"4:5"` for apparel/skincare cards), `resolution: "2K"`, `count: 4`. Pass `background_color` when a brand palette or pure white/neutral backdrop is requested.
3. Present the credit estimate and wait for explicit confirmation before calling `create_product_photography`.
4. Poll `get_product_photography_status` respecting `pollAfterSeconds` until `nextAction` is `present_output`.

## 2. Luxury Editorial & Lifestyle Campaigns

Use for landing-page banners, lookbooks, or seasonal campaigns where atmosphere matters without losing product fidelity.

1. Choose `scene: "luxury"` for sculptural lighting, stone/glass surfaces, and editorial contrast, or `scene: "lifestyle"` for natural in-use environments.
2. Use `scene: "custom"` with a concrete `custom_scene` description (surface material, light direction, time of day, color temperature) whenever the user describes a specific set.
3. Keep `additional_directions` focused on lighting and composition; never request invented certifications, price stickers, or third-party trademarks.

## 3. Vertical 9:16 Social Ads

Use for Instagram Stories, TikTok Shop, or Pinterest product cards.

1. Quote `scene: "social"`, `aspect_ratio: "9:16"`, `resolution: "2K"`, and `count: 2` or `4`.
2. Leave clean negative space near the top/bottom when the user plans to add their own typography in post-production rather than rendering ad copy inside the photo.

## 4. Pre-Publish Quality & Retry Checklist

- Remind the user to inspect packaging geometry, typography, ingredient/brand labels, and reflections before publishing.
- If the user wants to adjust count, resolution, or scene after seeing a quote or result, call `quote_product_photography` again to mint a matching `quote_id` before creating.
