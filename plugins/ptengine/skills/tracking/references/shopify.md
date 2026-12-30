# Shopify event tracking

## Check the store and the active sources

- Use `suggestions.shopify` if the task includes it. `detectedFrom` records the Shopify signal from the Ptengine profile, a sampled page, or the scan proposal. A detected Headless signal calls for separate storefront and checkout checks. An unverified value leaves the storefront type or integration status open. Verify with the store owner when that affects the decision.
- Confirm the target store and Ptengine SID. With authorized access, check the Ptengine App, its connection to the profile, and active pixels in Shopify **Settings → Customer events**. Also inspect relevant theme or storefront code and GTM. If you lack access, request the store owner's inventory or test evidence and keep the affected decisions pending.
- Treat the handoff's `prefer_app` and `evaluate_custom_pixel` values as suggestions. Compare the actual business trigger, required properties and observed delivery for each existing source. Keep a verified source that already meets the requirement and add zero new senders.

## Choose a source for each approved event

| Situation | Decision |
| --- | --- |
| The [Ptengine Shopify App](https://apps.shopify.com/ptengine-heatmaps) covers the standard event and all required fields | Prefer the App for that event after confirming the store is connected to the intended Ptengine profile. |
| The App leaves a confirmed event or property gap | Evaluate a [custom pixel](https://help.shopify.com/en/manual/promoting-marketing/pixels/custom-pixels) in Shopify Customer events. Use it when the required signal and fields are available in the pixel sandbox and the store's consent settings permit collection. Use the [Ptengine setup guide](https://helps.ptengine.com/start-guide/othertag/tag-shopify). |
| The signal or fields are unavailable in the pixel sandbox | Confirm a supported source that owns the action or keep the gap pending. For purchases, use a confirmed checkout or order outcome from an authorized integration. |

For a Headless storefront, verify which events and fields it actually publishes and test Shopify checkout separately. On a test store, exercise the relevant cart and checkout actions, including a test order when validating purchase. Use the [Shopify Pixel Helper](https://help.shopify.com/en/manual/promoting-marketing/pixels/custom-pixels/testing) for custom pixels, then verify delivery and report counts in Ptengine as separate checks. If changing the source, coordinate the switch with the store owner so the same action and SID have one active sender.
