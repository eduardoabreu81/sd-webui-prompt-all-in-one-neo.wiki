# Changelog

See also the [releases](https://github.com/eduardoabreu81/sd-webui-prompt-all-in-one-neo/releases).

## v0.5.2 - Numbers Stay as You Typed Them

- **Prompt scheduling keeps your numbers** - `[cat:dog:1.0]` no longer turns into `[cat:dog:1]`. The WebUI reads `1.0` as 100% of the steps but `1` as step 1, so the swap happened right at the start. A number in a tag now only changes when you change it in the panel
- **A LoRA set to 0 stays at 0** - lowering a LoRA to 0 in the panel used to remove the number, and a LoRA without a number loads at full strength
- **Text after a colon is no longer read as a weight** - `subject: 1girl` lost its space and was treated as the tag `subject` with weight 1, so changing its weight broke the text
- **The last words you type always become tags** - with [Tag Autocomplete Neo](https://github.com/eduardoabreu81/sd-webui-tagcomplete-neo) installed, clicking outside the prompt while its list was open could leave them out of the panel until your next edit

## v0.5.1 - LoRA Popup Stays Clear of the Tag

- **The LoRA info popup no longer covers the tag** - with a LoRA that has many trigger words, the popup could open right on top of its tag or of the toolbar above it (weight, brackets, delete), so the tag could not be edited or deleted. It now keeps clear of both: it opens below the tag, or above when it only fits there, and when it fits on neither side it takes the larger one and the trigger words scroll inside the popup

## v0.5.0 - Video Previews and LoRA Manager Metadata

- **Video previews on the cards** - LoRAs with an `.mp4` or `.webm` preview (Forge Neo accepts them) now show a still frame from the middle of the video on the Extra Networks cards, and the info popup plays the video. Before, these cards fell back to the Civitai image or the placeholder ([#13](https://github.com/eduardoabreu81/sd-webui-prompt-all-in-one-neo/issues/13)), thanks to [@jobobby04](https://github.com/jobobby04), whose frame extraction from [#9](https://github.com/eduardoabreu81/sd-webui-prompt-all-in-one-neo/pull/9) this is based on
- **ComfyUI LoRA Manager metadata** - the info popup reads the `.metadata.json` files that [ComfyUI LoRA Manager](https://github.com/willmiao/ComfyUI-Lora-Manager) saves next to your models: model name, base model, trigger words, description and Civitai link. A name or detail you edited there wins over `.civitai.info`, which fills what is missing ([#14](https://github.com/eduardoabreu81/sd-webui-prompt-all-in-one-neo/issues/14)), thanks to [@jobobby04](https://github.com/jobobby04) for the request
- **Model info with accents** - `.civitai.info` files with accented or non-Latin text are read correctly on Windows

## v0.4.2 - LoRA Info Popup Fix

- **The LoRA info popup opens next to the LoRA** - when the page was scrolled, the popup you get by hovering a LoRA tag or card showed up out of place. It now opens right under the LoRA, or above it when there is no room below, and stays inside the window
- **Steady preview** - the preview in the popup has a fixed size, so a wide preview no longer stretches the popup and the popup no longer jumps when the image finishes loading
- **Trigger words easier to click** - the popup stays open while the mouse moves from the LoRA into it
- **LoRA card thumbnails fill the card** - in the Extra Networks tab of the tag panel
- Based on a fix in the fork by [@tenfour2525104](https://github.com/tenfour2525104), thanks!

## v0.4.1 - reForge Support

- **Runs on reForge (Gradio 6)** - the tag panels show up under the prompts again, in txt2img and img2img; before, they ended up at the bottom of the page. Forge Neo is unchanged

## v0.4.0 - Long Tags & Card Previews

> Long tags stay inside their box, and the Extra Networks panel loads faster.

- **Long tags no longer spill over the panel**: a paragraph wrapped in weight brackets, restored when the page loads, used to overflow its tag and cover the buttons below until you loaded it again from the history. Its box now grows with the text ([#11](https://github.com/eduardoabreu81/sd-webui-prompt-all-in-one-neo/issues/11))
- **"Temporary fix for issues caused by css in Firefox" works again**: long tags stay inside their box and end in "…" instead of running off the screen on one line ([#11](https://github.com/eduardoabreu81/sd-webui-prompt-all-in-one-neo/issues/11))
- **Lighter Extra Networks cards**: cards show small thumbnails instead of full-size previews, and a card whose image fails falls back to the local preview, the Civitai image or a placeholder instead of a broken image
- **LoRAs inserted by Forge are recognized**: a LoRA added from its card under its alias is highlighted like any other LoRA
- **Typed prompts follow the format settings again**: "Remove the spaces" and "Remove the last comma" apply as you type ([#7](https://github.com/eduardoabreu81/sd-webui-prompt-all-in-one-neo/issues/7))

## v0.3.5 - LoRA Toggle Fix

> Toggling a LoRA card off now removes its activation text again.

- **LoRA activation text is removed correctly**: turning a LoRA card off in Forge's Extra Networks clears the text it added instead of leaving it in the prompt. The extension no longer reformats prompt text it only imports, so Forge's original suffix still matches ([#6](https://github.com/eduardoabreu81/sd-webui-prompt-all-in-one-neo/issues/6))

## v0.3.4 - Responsiveness Fix

> The WebUI no longer freezes while the extension waits on translation or version APIs.

- **The interface stays responsive during AI translation** — translating tags no longer freezes the whole WebUI, Gradio included, while the provider answers (up to 60s on a slow one). Reported and fixed by [@nzs234](https://github.com/nzs234) (#4)
- **Same treatment for the other slow operations** — checking for updates, installing packages and loading the mbart-50 model no longer block the interface either
- **The update check can no longer hang forever** — the request to the GitHub / Gitee API now gives up after 10s instead of waiting indefinitely
- **Translation and prompt generation no longer share OpenAI credentials** — running both at once with different API configs could send one provider's key to the other's endpoint
- **Weight formatting no longer corrupts tags** — a tag such as `at left: 1girl` is left alone instead of becoming `at left:1.0girl`

## v0.3.3 - Drag Fix

> Fixes a drag-and-drop regression where tags could leak into other prompts.

- **Fixed selection-box interference during drag** — dragging a tag no longer accidentally triggers the multi-select box, which previously corrupted the DOM and caused tags to appear in the wrong prompt area

## v0.3.2 - Stability Patch

> Small patch focused on a smoother BREAK / AND experience.

- **Better issue detection for BREAK / AND interactions** — the extension now handles this scenario more reliably
- **Move behavior fixed in visual mode** — BREAK / AND can be moved normally again
- **Consistent quick actions** — delete and common actions stay available in separator mode

## v0.3.1 - UX Patch

> Quality-of-life patch on top of v0.3.0.

- **Prompt Format toggle for BREAK / AND visual separator** — choose between classic keyword chips and visual full-width separator rendering
- **BREAK / AND drag restored** — separator mode no longer blocks dragging
- **BREAK / AND quick delete restored** — separator mode keeps quick removal behavior via `x`

## v0.3.0 - UX Features

> Two of the most-requested improvements from the community.

- **BREAK / AND visual separator** — `BREAK` and `AND` tokens now always render as a full-width `— BREAK —` divider in the tag area, making attention boundaries instantly visible (#278)
- **Export Favorites** — one-click download of all four favorites groups as a single JSON file (#330)
- **Import Favorites** — restore your favorites from a previously exported file; useful when switching installs or sharing presets (#330)

## v0.2.0 - Quality Presets

> Per-checkpoint quality tag presets with CivitAI auto-detection.

- **Templates tab** — built-in quality tag sets for Pony, NoobAI, Illustrious, SDXL, SD 1.5, and Flux.1; each family independently toggleable with editable positive and negative overrides
- **Checkpoints tab** — identifies any installed checkpoint’s model family by querying CivitAI; per-row Detect and Scan All buttons; results cached so the API is never called twice for the same file
- **Custom tab** — define your own quality tags matched by checkpoint filename; mark as auto-insert to have them applied whenever you switch to that model
- **Auto-inject on model switch** — quality tags are prepended automatically when you change checkpoints mid-session, if the matched preset has auto-insert enabled
- **CivitAI API key** stored in **Forge Settings → Prompt All-in-One Neo** (not in browser storage)
- Duplicate-safe: existing tags are never doubled when injecting presets

## v0.1.2 - Bug Fixes

> Two long-standing glitches eliminated.

- Fixed a startup flash / double-render that occurred on page load (#328, #289)
- Fixed LoRA tags incorrectly blinking as “missing” during the initial load before the model list was ready (#269)

## v0.1.1 - UX Improvement Batch

> Three community-reported issues from the upstream repo fixed.

- Fixed a rare crash when the extra-networks list was modified during iteration (#250)
- Integer weights now always display with one decimal place (e.g. `1.0`) — prevents layout shifts in the input field (#341) *(reverted 2026-07-04 — it corrupted tags whose text contains a colon followed by a digit, e.g. `at left: 1girl` became `at left:1.0girl`)*
- Fixed residual space left before/after LoRA tokens when removing them (#294)

## v0.1.0 - Forge Neo Baseline

> Critical compatibility fixes to make the extension load and run on Forge Neo.

- Removed dependency on a module that no longer exists in Forge Neo (`modules.sd_hijack`)
- Token counter updated to use the API Forge Neo exposes
- Safe fallback for a startup argument that was removed from Forge Neo
