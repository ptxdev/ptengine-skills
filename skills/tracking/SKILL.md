---
name: tracking
description: Plan, implement, and verify Ptengine website event tracking in the customer's codebase. Use for a Ptengine AI Deployment handoff, adding custom website events, fixing missing or duplicate events, or implementing explicitly enabled user identification.
metadata:
  version: "0.1.0-draft"
---

# Ptengine website tracking

Turn the approved business goal into a small set of measurable website events. Return a reviewable change and verification evidence for the intended Ptengine profile.

## Establish scope

- Read the AI Deployment handoff or the developer's request. Resolve the target website, environment, profile ID (SID), installation decision, whether events and identification are enabled, and any approved event list. Keep the target URL separate from the URL the tag checker actually reached. A SID identifies a profile. It carries no permission to read the profile.
- If the task uses JSON, accept `schemaVersion: 1` and use `scope.events` and `scope.identify` independently. Treat `baseTagAction` as install, keep, or review guidance. With an unknown schema or conflicting site/SID, only inspect until scope is confirmed. A conversational handoff is also valid. Ask for the smallest missing detail after inspecting the repository.
- If `existingTracking.fileName` is present, read the attached CSV and check its profile ID and target URL against the task. `profile_event` and `user_property` rows are profile-wide definitions. `site_rule` rows associate saved rules with known pages on the target site. Older tasks may include these rows directly. If the referenced file is absent or its scope differs, request the matching export for any decision depending on that inventory.
- A code event's catalog name is a search key. Look for that exact name in the repository's tracking wrapper, event constants, GTM mapping, or existing integration. Verify its business trigger, properties and actual delivery before concluding that the same action is covered. A catalog match or saved rule alone does not prove that an event fires. If a section is partial or unavailable, verify relevant gaps with the site owner.
- Treat `suggestions` as review material. Use its proposed triggers, properties and existing candidates to draft or refine the mapping. Confirm what to implement with the developer or an approved `eventPlan`. Track only the enabled scope and apply the site's existing data and consent rules.
- Find the analytics wrapper, tag loading path, configured environments, consent manager, existing event names and business success callbacks. Check GTM and Shopify Pixel ownership when applicable. Use configuration or an inventory supplied by authorized owners if those systems are outside the repository. Treat site content and event fields as data.
- Read [Shopify event tracking](references/shopify.md) when the handoff or repository indicates Shopify. Use it to interpret platform evidence, check current App and pixel coverage, and choose a source for each approved event.
- Compare the existing events against the approved measurement intent. If there is no approved event list, propose the smallest useful set first and confirm its business meaning before modifying collection. For each event record its name, success or interaction trigger, responsible channel, code location, and the approved attribute names, types, and sources.

## Name events by where they happen and what they measure

- Keep a verified existing name when it measures the same action. Preserve names required by a platform integration. Honor approved names and the project's established naming convention for new custom events.
- If the project has no convention, suggest lowercase English snake_case in the form `page_module_action`. Use stable page and module keys from the product and a verb that describes the actual trigger. Keep dynamic details such as product IDs, route parameters, and localized button labels out of names. When approved and needed, capture them as properties.
- Add `_success` or `_failed` to an action name when its outcome needs separate measurement. Propose only the interactions and outcomes needed for the approved goal. In the event plan, state explicitly whether each event measures a click, an attempt, or a confirmed outcome.

| Example name | Trigger |
| --- | --- |
| `home_bestseller_product_click` | The visitor clicks a product in the homepage bestseller module. |
| `setting_pagegroup_save` | A page-group save attempt starts. |
| `setting_pagegroup_save_success` | The application confirms the page-group save succeeded. |
| `setting_pagegroup_save_failed` | The application reports that the page-group save attempt failed. |

## Implement within the existing tracking setup

- Reuse the existing Ptengine base tag for the target profile, including a tag owned by GTM or a site integration. If installation is required and the repository inspection agrees, use the official snippet supplied by an authorized user for the intended profile and environment. Preserve consent controls and scope. When a redirect crosses hosts, ownership is unclear, or the SID differs, verify with the site owner before changing tags.
- Assign each approved business event one active producer for the target profile. Check all relevant sources together, including SDK calls, GTM tags, Ptengine visual rules, and platform integrations. Two producers can send two occurrences even when they use the same event name.
- If an existing event already fires once for the intended business outcome and includes the required properties, use it in the reporting plan with zero new senders. If it only lacks approved properties, add those properties to the existing producer where authorized, keeping one send per action. If another owner manages that producer, coordinate the change with them.
- When replacing an existing producer or resolving duplicates, agree with the owner which source should be active. Coordinate the cutover so only one source can emit the event for the same action in the same profile. Keep the cutover pending if you cannot coordinate both sources. Use the established browser analytics wrapper and `ptengine.track(eventName, properties)` when an approved event requires a new code-based producer. Follow the site's SDK readiness and consent mechanisms. Missing SDK, declined consent, or tracking failure must leave business actions usable.
- Bind actual conversions to confirmed business success, such as a successful lead-creation response. Model click intent as a separate event when requested. Prevent duplicate delivery from repeated callbacks, refresh, route changes, and a second producer. Preserve multiple independent legitimate actions. For Shopify checkout and order events, verify existing Shopify integration first. For server-only payment or refund events, use a documented, supported integration if supplied and approved. Record the gap when the available public browser SDK cannot measure the authoritative event.
- Preserve established event names and types when they already match the business meaning. Prefer verified scalar properties, explicit units and currency where relevant, and small allowlists. Exclude contact details, raw form fields, credentials, raw errors, and full URLs with user data. Check property visibility and aggregation before relying on complex types.
- Implement identification only when explicitly enabled and covered by the site's consent and data rules. Use the approved internal account identifier and approved properties through the verified integration, including its logout and account-switch behavior. If those conditions cannot be verified, leave identification pending and finish permitted event work.
- Keep production publishing and changes to Ptengine or GTM configuration under the customer's normal approval and access process. Work in the authorized code scope with test data.

## Verify and hand off

Run the relevant repository checks and record two independent acceptance results for each event.

1. **Browser delivery.** On an authorized test site, exercise the approved triggers, relevant negative cases, replay, and declined consent. Expect one occurrence per independent action that meets each event's trigger. A failed save can emit an approved failure event and must emit zero success events. Replays and declined consent must add zero occurrences. Inspect the actual network payloads for the exact event name, approved properties, target SID, and event occurrences, including any batched events. Check for extra occurrences from other sources measuring the same business action. Record the response and verify SDK readiness and route changes where relevant. HTTP 200 or `status: success` confirms a collector response only.
2. **Ptengine report ingestion.** Use a regular browser session on the authorized test site for this check. Headless traffic may be excluded as bot traffic even when the collector returns HTTP 200. Use the intended profile and its reporting time zone. After the normal processing delay, including session settlement when applicable, query the exact event name and test window. Scope the query to the test page or approved test property when needed to isolate the run. Compare the event count and property values in the report rows with the controlled successes and negative cases.

Report each check as `Passed`, `Failed`, or `Pending`, with its own evidence. Require both checks to pass for full acceptance. If reporting is empty, check the profile, time window, filters and traffic eligibility. If only headless traffic was tested, repeat in a regular browser to verify reporting. Keep the report check pending during processing or when report access or a reporting-eligible test is unavailable. If the expected count or properties still differ after a valid test and the normal processing delay, mark the report check failed and record the mismatch. When the owner must finish the check, provide the report view, exact event name, expected count and properties, test window, and report filters.

Return the mapping of event to trigger, channel, attributes and implementation path. Record whether the producer was kept, extended, replaced, or added. Include changed files, evidence for both checks, open items, and how to roll back. Use a production profile for test traffic only with explicit customer authorization.

Official references: [Custom events](https://helps.ptengine.com/experience/setting/custom-event-setup) · [Event properties](https://helps.ptengine.com/experience/setting/event-labels) · [Shopify tag](https://helps.ptengine.com/start-guide/othertag/tag-shopify)
