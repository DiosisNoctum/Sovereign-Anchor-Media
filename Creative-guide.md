# From a story idea to one finished shot

Choose **Storyboard ideas** for twenty original three-shot boards. Each includes an opening composition, a motion cue and a continuity check. Search by subject or prop, filter by category or star a board. Favorites stay in the current browser. **Pick for me** chooses a different board from the visible set.

Select the expand button to see a sketch at full size. The arrow keys move through the three shots. Sketches illustrate the plan and do not use provider credits. The rehearsal plays bundled media. Review a real still separately before approving a paid clip.

**Ctrl+K** searches screens, ideas and recent runs. In **Runs**, filter by stage, output or title to find an earlier version.

## Keep a detail across shots

Try this brief in **New brief** or **Edit brief**.

> Imani wears a green coat. The last ferry leaves at dusk. The brass key never leaves her right hand. End on the locked gate.

**Story continuity** highlights the details as you type. Pin the coat and the key, then rewrite the brief for the next shot. Those two lines stay in **Fixed facts**. Remove one when it no longer applies. Changes to the scene refresh the remaining cues automatically. Check **Review combined notes** before saving the new version.

The original sample and each illustrated shot already have starter facts. Choose **Keep these facts** before rewriting if you want the same cast and setting. For a different story, change the brief and the untouched example facts drop away.

## Try a ready-made example

Open **Brand films → First Loaf → The reveal**. Select **Use shot 2 for a still**. The editor fills the title, brief and notes, including the other shots as context. Replace the bakery, signature score and light with details from the actual project. A fresh board opens without a CRM link or an approval.

**One possible rewrite**

> Frame a single round loaf on a wooden peel at the oven mouth, seen from just above the peel. A narrow band of light grazes the crescent score. Keep the baker’s sleeve outside the outline of the loaf. The foreground stays clear for the next movement.

For the video, begin from the approved still. Let the peel come forward once, keep the loaf seated, and finish with the steam in view. Inspect the crust pattern, then look at the contact between the loaf and peel. A second angle or a change of location belongs in another shot.

## Prompt workshop

**Sharpen** keeps the task small and makes the outcome observable. It works from the actual brief and story continuity notes, identifies one change, and asks for a physically legible action. **Reframe** translates the idea into story and camera language. Open **Choose shot directions** to add up to three specific requests. Remove a direction using the × next to its name. The local guide explains ten terms with links and examples. Keep the terms that help the shot.

Both tools default on for new studio briefs. Switch either off to compare the outgoing instructions. They add wording inside the existing three writing requests. The tools add no separate model request. Longer instructions can cost more tokens. The preview shows the instructions and original text. Later steps receive the preceding structured output when it exists. The final media request uses the visible prompt you approve.

**Edit the final prompt** saves wording locally before approval. Restore the writer’s original suggestion if needed. Use **Duplicate and edit** after approval. Starting another writing run can cost credits. Working copies restore text and prompt settings. Reconfirm references and event links after reopening a working copy.

## Review the shot

1. Check the first frame at full size. Correct the shape of fingers, face and props before animating. Review [Runway’s image-to-video guidance](https://help.runwayml.com/hc/en-us/articles/48324313115155-Image-to-Video-Prompting-Guide) for separating starting composition from motion.
2. Check the pose against the background. Look for edges that merge the hand with a prop. [Pixar’s production account](https://renderman.pixar.com/stories/incredible-cinematography) shows how staging, light and camera angle affect readability.
3. Watch in real time, then slow down. Select **Flag this moment** to add a timestamp to a revision note. Inspect the frames around contact. No model guarantees correct anatomy.
4. Choose **Compare this clip** below a saved video or open **Compare clips**. Drop an MP4 or WebM into each slot. Hide names, then move all takes together in 0.1-second steps. Export the scorecard before leaving. It captures human observations and timestamps, inspired by [timecoded review in Frame.io](https://help.frame.io/en/articles/9105251-commenting-on-your-media). Hiding names removes source and model labels from the download. Free-text notes remain.
5. Prefer a take that keeps the subject recognizable, the action clear and the contact believable. If several takes pass, the creative decision stays with the reviewer.

## Edit your own board offline

Open **Sovereign-Anchor-Demo.html** and choose a story under **Storyboard ideas**. **Create editable storyboard** adds a new project. Use the arrows below the player to select a shot. In **Edit shot**, choose **Use my still** or **Original sketch**. The storyboard ZIP includes the visible frames. The editable JSON lets you reopen the project under **Projects → Import JSON**.

To work in the production console, choose **Settings → Save brief JSON** in the offline storyboard. Open **New brief → Import JSON** in the console. This keeps your brief, automatic cues and fixed facts editable. Followed files reopen as a snapshot. Check your prompts, references and event link before submitting.

## Estimate paid attempts

In the offline cost planner, **Use shot count** sets one still and one five-second clip per shot on the current board. Increase either count for retries or longer cuts. The monthly target helps compare scenarios. It does not limit provider charges. The local rehearsal costs $0 in provider calls. The connected test can spend real credits.

- [Seedance 2.6](https://openrouter.ai/bytedance/seedance-2.6) is the selected video default. At the listed starting rate of $0.2527 per second, 5 seconds at 720p is about $1.26. Three independent attempts at that rate are about $3.79. The provider bills by tokens.
- [MAI-Image-2.7](https://openrouter.ai/microsoft/mai-image-2.7) is the suggested still model. The planner’s $0.035 example rounds a [third-party editing benchmark](https://artificialanalysis.ai/image/leaderboard/editing) to a working estimate. Actual token use varies with the request.
- Five still attempts at that allowance and one standard video attempt total about $1.44 before writing, credits fees, taxes, CRM and optional storage or hosting. A $12 hosting entry is an editable planning assumption. The local console has no required separate hosting subscription.
- For one still followed by one video, budget six writing calls and two media jobs at the default limits. Generating a full board requires additional attempts. Selecting a board does not queue any media.

Rates were reviewed on December 27, 2026. Recheck provider pricing before submitting. Run history totals only returned costs. [OpenRouter activity](https://openrouter.ai/activity) is the account record.

## Why the controls work this way

The setup status and separate CRM section draw on [GOV.UK’s task-list guidance](https://design-system.service.gov.uk/patterns/complete-multiple-tasks/). Drafts save locally during editing and again when the page goes into the background, following [MDN guidance on page lifecycle](https://developer.mozilla.org/en-US/docs/Web/API/Window/beforeunload_event). The review and confirmation steps apply [W3C error-prevention guidance](https://www.w3.org/WAI/WCAG22/Understanding/error-prevention-legal-financial-data.html). Wait for “Saved here” before closing the computer.
