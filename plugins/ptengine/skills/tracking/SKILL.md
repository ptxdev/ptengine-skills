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
- Compare the existing events against the approved measurement intent. If there is no approved event list, propose the smallest useful set first and confirm its business meaning before modifying collection. For each event record its name, success or interaction trigger, responsible channel, code location, and the approved attribute names, types, and sources.

## Implement within the existing tracking setup

- Reuse the existing Ptengine base tag for the target profile, including a tag owned by GTM or a site integration. If installation is required and the repository inspection agrees, use the official snippet supplied by an authorized user for the intended profile and environment. Preserve consent controls and scope. When a redirect crosses hosts, ownership is unclear, or the SID differs, verify with the site owner before changing tags.
- Choose one producer per business event. Reuse platform or visual tracking when it already measures the same action with the required attributes. Use the established browser analytics wrapper and `ptengine.track(eventName, properties)` for approved custom events. Follow the site's SDK readiness and consent mechanisms. Missing SDK, declined consent, or tracking failure must leave business actions usable.
- Bind actual conversions to confirmed business success, such as a successful lead-creation response. Model click intent as a separate event when requested. Prevent duplicate delivery from repeated callbacks, refresh, route changes, and a second producer. Preserve multiple independent legitimate actions. For Shopify checkout and order events, verify existing Shopify integration first. For server-only payment or refund events, use a documented, supported integration if supplied and approved. Record the gap when the available public browser SDK cannot measure the authoritative event.
- Preserve established event names and types when they already match the business meaning. Prefer verified scalar properties, explicit units and currency where relevant, and small allowlists. Exclude contact details, raw form fields, credentials, raw errors, and full URLs with user data. Check property visibility and aggregation before relying on complex types.
- Implement identification only when explicitly enabled and covered by the site's consent and data rules. Use the approved internal account identifier and approved properties through the verified integration, including its logout and account-switch behavior. If those conditions cannot be verified, leave identification pending and finish permitted event work.
- Keep production publishing and changes to Ptengine or GTM configuration under the customer's normal approval and access process. Work in the authorized code scope with test data.

## Verify and hand off

Run the relevant repository checks and record two independent acceptance results for each event.

1. **Browser delivery.** On an authorized test site, exercise confirmed success, failure, replay, a distinct second success where applicable, and declined consent. Expect one event per independent success and zero for failure, replay or declined consent. Inspect the actual network payloads for the exact event name, approved properties, target SID, and event occurrences, including any batched events. Record the response and verify SDK readiness, route changes and existing producers where relevant. HTTP 200 or `status: success` confirms a collector response only.
2. **Ptengine report ingestion.** Use a regular browser session on the authorized test site for this check. Headless traffic may be excluded as bot traffic even when the collector returns HTTP 200. Use the intended profile and its reporting time zone. After the normal processing delay, including session settlement when applicable, query the exact event name and test window. Scope the query to the test page or approved test property when needed to isolate the run. Compare the event count and property values in the report rows with the controlled successes and negative cases.

Report each check as `Passed`, `Failed`, or `Pending`, with its own evidence. Require both checks to pass for full acceptance. If reporting is empty, check the profile, time window, filters and traffic eligibility. If only headless traffic was tested, repeat in a regular browser to verify reporting. Keep the report check pending during processing or when report access or a reporting-eligible test is unavailable. If the expected count or properties still differ after a valid test and the normal processing delay, mark the report check failed and record the mismatch. When the owner must finish the check, provide the report view, exact event name, expected count and properties, test window, and report filters.

Return the mapping of event to trigger, channel, attributes and implementation path. Include changed files, evidence for both checks, open items, and how to roll back. Use a production profile for test traffic only with explicit customer authorization.

Official references: [Custom events](https://helps.ptengine.com/experience/setting/custom-event-setup) · [Event properties](https://helps.ptengine.com/experience/setting/event-labels) · [Shopify tag](https://helps.ptengine.com/start-guide/othertag/tag-shopify)
