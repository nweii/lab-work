# DialKit

## Check what the host can use

For a new lab or a change to existing controls, start with the [DialKit agent guide](https://www.dialkit.dev/agent). Scan its controls, panel tools, saving and timeline sections for ways to make the decision the user described. For instance, a single range control can adjust both ends of a fade. If the guide is unavailable, continue with the package README and types. For another panel library, use its own docs.

Use the host's package manager to install `dialkit@3` when the host has no panel. Keep an existing installation on its current major unless the user wants an upgrade. Check the resolved version, adapter imports and types against the guide before building custom controls. The [API reference](https://github.com/joshpuckett/dialkit/blob/main/docs/reference.md) and [timeline guide](https://github.com/joshpuckett/dialkit/blob/main/docs/timeline.md) track main. Use a matching revision when available and try the feature in the running lab.

Keep the shared root, helper and dependency when a lab reaches a decision. The guide's cleanup advice applies to temporary controls. Other labs still need the shared setup.

## Set up the host

Mount one root for the lab section. Reuse an existing root if it already covers the labs. Match the lab's theme explicitly because the panel and timeline default to dark.

| Host | Panel | Root and styles |
| --- | --- | --- |
| React (`dialkit`), Vue (`dialkit/vue`) | `useDialKit` | `DialRoot` and `dialkit/styles.css` |
| Solid (`dialkit/solid`) | `createDialKit` | `DialRoot` and `dialkit/styles.css` |
| Svelte (`dialkit/svelte`) | `createDialKit` | `DialRoot` includes styles |
| Lit (`dialkit/lit`) | `new DialKitController` | `<dialkit-root>` includes styles |
| JavaScript (`dialkit/vanilla`) | `createDialKit` | `createDialRoot()` and `dialkit/vanilla/styles.css`. Destroy both on teardown. |

Float the panel on a stage or full bleed lab so the user can move it. Use `mode="inline"` beside a board. Pass one panel's values to every entry on a [conditions board](canvases.md). Mark unrelated chrome with `data-dialkit-ignore` to keep it out of thumbnails.

Mount one independent `DialTimeline` dock (`createDialTimelineRoot()` in vanilla) when the lab uses a timeline. In Svelte, import `dialkit/styles.css` when using the dock alone. Framework adapters hide both editors in production builds, even while playback runs. Set `productionEnabled` on the root and dock for deployed labs meant to expose controls. Plain JavaScript shows them by default. Check the deployed route at its intended access level.

### When the panel won't build or display

Some hosts bundle code with their own rules or restrict what a page can load. Work from the error, and keep the installed package unmodified where you can, so updates still apply.

- **The import fails to build.** The package ships ES module and CommonJS files, and a bundler may accept only one. For instance, a build that rejects `import.meta` fails on `import` and can succeed on `require("dialkit")`, which loads the CommonJS files. Try the other format before copying or patching package files.
- **The panel is missing.** Framework adapters hide it when they detect a production build. Set `productionEnabled`.
- **The panel covers the host's own chrome.** A floating panel is placed against the window. Use `mode="inline"` and give it a place beside the subject.
- **The console reports blocked styles.** The host's content security policy is refusing inline styles. Check the controls and version thumbnails the lab uses. If they work, record the messages in the host's agents file as expected, so a later session can tell them from new errors.

## Choose controls by the decision

- For a fill, bind the color control to CSS `background` so gradients render. Set `allowGradient: false` for text color.
- For a transform, use an angle for rotation, an anchor for the origin and a linked vector for proportional scale. Use a pad for a point the user drags.
- For a generated pattern, pair a stepper for the count with a seed so the user can reproduce a result. A monitor can graph a measurement such as frame time. Its samples stay out of saved values.
- For a single movement, pair a path with progress. For several timed clips, bind their sampled values to the subject and use the dock to scrub. The speed button slows timelines and progress across the page without changing durations. For an independent animation loop, expose replay through `onAction`. Write the production animation before [promoting](promotion.md) a subject that relies on samples.
- For fine adjustments, assign a shortcut to the control. Group related controls so the user can lock one and randomize or reset the rest. Use controller methods for edits from the lab, such as a picker that sets several values together.

## Compare and reopen

Use **New version** to keep edits separately and leave the previous version intact. Switching thumbnails directly keeps edits on the version the user leaves. Compare thumbnails in **All versions**. Use a [variant picker](variant-comparison.md) for structural changes.

Give each panel a unique stable `id` and start with `persist: true` so versions, values and thumbnails survive reloads. Import defaults from production. DialKit 3 updates values that still match an old default and keeps edits, including in saved versions. V1 is editable. Older storage from before 2.3 can retain every value.

Check the host's panel hook with a changed production default and an unrelated edit. If V1 would reopen on an obsolete edit, preserve the user's unfinished values as a separate version before restoring production defaults to V1. Keep existing versions and avoid duplicating values the user just shipped. Verify both the returning user's session and a fresh session.

## Save changes or copy values

**Copy** hands the selected values to the agent and works without a helper. Prefer it for remote previews, deployed labs and panels whose production defaults come through a custom hook. A copied prompt may suggest installing the helper. Follow the host's setup choice.

On supported local development setups, configure Save changes once unless the host has disabled it. Use the [Save changes setup](https://github.com/joshpuckett/dialkit/blob/main/docs/reference.md#save-changes) for the host. Vite uses `dialkit()` from `dialkit/vite` (under `vite.plugins` for Nuxt or Astro), Next.js 15 and 16 use `withDialKit(nextConfig)` from `dialkit/next`, and webpack or Rspack use `dialkit()` from `dialkit/webpack` in development. Keep remote writes off. Restart the dev server and check its startup message. Try a reversible edit in a scratch panel and inspect the diff.

**Save changes** writes differences from the selected version to the panel or timeline declaration. Use a recognizable adapter call and a unique literal ID so the helper can find it. A wrapper can hide the declaration. When saving is partial, check the diff and use the copied prompt for the remaining values. If automatic copying failed, click the highlighted Copy button.

Before applying a decision, check where the change landed. For example, saving a radius of 28 can turn `CARD_RADIUS` into `CARD_RADIUS + 4` in the lab while production still renders 24. Move the accepted value to the production constant and remove the lab offset so it still imports the default. If Save already changed the owning config, leave that value in place. Verify the destination and reopen the lab without stored values before recording the outcome.
