# Free and Low-Cost LLM Opportunity Verification

## Exclude what the user already has

- Search memory and recent conversation for providers the user already claimed, already holds, or already rejected before you search the web.

- Drop every already-held provider from the candidate list silently. Recommending a claimed tier again wastes the user's time and trust.

- Stop presenting new batches when the user reports a presented batch as claimed. Record those providers as excluded and wait for the user to ask for more candidates again. An explicitly authorized scheduled briefing is the only channel that keeps presenting new candidates without a fresh ask.

- Sync a claimed or completed status to every place that status lives, such as memory, a briefing to-do list and any tracker page, then read each one back before reporting it marked complete. Updating one record does not prove the others changed, and a stale pending entry contradicts the completion report.

- Apply the scope the user has stated in memory, such as a region limit or a preference for niche providers over large official free tiers. Ask only when no scope is on record.

- Treat a provider whose free tier has ended as dead. Confirm the end on its official pages and drop it instead of repeating older numbers.

## Gather leads without trusting them

- Mine community lists, forums, social posts and aggregator pages for candidate names only.

- Treat every number from a lead source as unverified until an official page confirms it. Lead lists go stale fast and copy each other's errors.

- Say plainly when a targeted search returns nothing. Never claim you found a lead on a platform your search did not actually return.

- Keep leads short. A long unverified menu invites the user to choose on numbers you have not checked.

## Verify each candidate on official pages

- Open the provider's own pricing, docs, terms and privacy pages for every candidate you plan to present. Use `browser.open` for page text and `browser.browse` when a page needs interaction.

- Confirm the registration entry is currently open to new users before presenting any candidate as a new opportunity. Check the actual signup page and any official wind-down, shutdown or status announcement, because a get-started page describing what new accounts receive does not prove signup is still open.

- Drop a provider whose registration is closed, waitlisted or invite-only from new candidates, and mention it only as closed or expired with the reason. When open registration cannot be confirmed, keep the provider as an unverified lead or drop it, and do not compute a burn-down plan or claim steps for an offer the user may not be able to claim.

- Record the quota amount with its unit and reset cycle, including the reset timezone when the provider states one.

- Record rate limits separately from quota, covering requests per minute, requests per day and any per-request prompt or output cap. A requests-per-minute figure is a speed limit, not an allowance, and must never be presented as one.

- Record the unit trap when one exists. Internal billing units such as credits are not model tokens, and a conversion you cannot source must stay unconverted.

- Record conditional bonuses separately from the unconditional tier, such as extra quota unlocked by ads, invites or third-party verification.

- Record the provider's stated intended use and any availability commitment. Note when the official page limits the free tier to prototypes or small apps, or gives no uptime or stability promise, because that limit caps how the tier can be ranked.

- Record bundled quotas that ride on the same key separately from token quota, such as included speech or transcription allowances. Present them as a separate benefit and never add them to the token figure.

- Record which models the free amount can actually call, as the eligible subset apart from the total catalog. Note what payment or top-up unlocks the rest and whether that payment turns the offer into prepaid balance rather than a free tier. A promotion for a specialized non-text model does not count as general chat or coding capacity.

- Record model identity at checkpoint granularity when the provider states one. A family name on a pricing page does not prove the free tier runs the latest checkpoint, so never present a family name as a specific dated version.

- Record how the free amount is accessed before treating a site as an API candidate. Confirm the site issues its own key with a base URL or OpenAI compatible endpoint the user can call from their own code, and separate that from quota locked inside a web chat, a hosted chat frontend or a roleplay shell. A site that asks the user to paste in a key bought elsewhere consumes an API rather than supplying one, and web-only quota fails an API-use requirement no matter which models or amounts it advertises, so present it only as not usable for API calls and never as a candidate.

- Name the category of an unfamiliar site in plain words before using its niche terms, such as API supplier, aggregator or hosted chat frontend, and define any community term the explanation depends on. A correct classification in jargon the user does not know still leaves them unable to judge whether the site fits their stated use.

- Record the signup barrier in full, covering card requirements, phone or identity checks, OAuth account age rules, invites and manual review.

- Record the legal operator when the provider names one, and say plainly when no operator is named anywhere.

- Record where prompts go. Note logging, retention, training use, employee access and upstream providers from the privacy pages, because free routing usually passes content through third parties.

- Record region eligibility for the user's stated location from the terms. Absence from a blocklist is not eligibility, and an unpublished region rule stays unpublished.

- Record expiry and termination terms, including rolling windows, first-use activation and any right to cut the free tier without notice.

- Record what continuing costs once the free amount is exhausted, covering any minimum subscription or top-up, whether pay-as-you-go exists at all, and any auto-charge. A one-time trial that forces a paid plan to keep using the API is not a recurring free tier, and that cost belongs in the first presentation.

- Run a completeness check before presenting any candidate, covering open registration, programmatic access by issued key and endpoint, card and other signup barriers, quota with reset, rate and daily caps, eligible model scope and continuation cost. Check any unchecked field first, or present the provider only as an unverified lead with no rank and no recommendation, because a correction after delivery does not undo a choice the reader already started acting on.

## Label verification tiers and conflicts

- Label each figure by its tier, using official pages as the top tier, recent independent third-party checks as the next tier, and community lists as lead only.

- Present a candidate as choosable only at the top two tiers. Verify list-only candidates first or drop them from the shortlist.

- List conflicting official figures side by side with their sources, and plan on the conservative value until the provider resolves the conflict.

- Mark expired figures as void in the result instead of quietly reusing them. Naming a voided number stops the user acting on it later.

## Judge an unannounced seasonal promotion

- Treat a question about a future seasonal discount on an LLM subscription as a promotion check under this skill. The same verification bar applies as for an API free tier, even though no quota is involved.

- Present the evidence in labelled layers. Official pricing and promotion pages come first, then dated statements from a named product lead or official account, then community discussion, then past-year precedent. Never merge community hope into an official fact.

- Count the precedent years out loud, including the years with no promotion. One prior year is a single precedent, not a pattern, and it cannot carry a confident forecast on its own.

- Let a current statement from a named lead or official account cap the forecast. Quote its scope exactly, because a statement that one sale will not expand neither announces nor rules out a separate later sale, and both halves belong in the answer.

- State eligibility beside every promotional price, covering new versus existing accounts, plan term, region, renewal price and deadline. A discounted price without its eligibility is not choosable.

- Put any forecast last, after the limits and the links, and grade it by the layers above. Never lead with a promising verdict that the layers underneath do not support.

- When the user authorizes a watch for an unannounced promotion, bound it by dates, check official pages and named lead accounts on each run, and alert only on official confirmation. Community posts stay leads during a watch, silence holds while nothing official appears, and one closing report ends the window.

## Rank and present the survivors

- Translate each quota into concrete workload before ranking. State how many typical chat turns, document summaries, or coding runs the daily or weekly allowance sustains, and what sustained load it cannot carry. A raw token number alone never earns a top rank.

- Confirm every user-stated hard requirement on an official page before calling any provider the top choice. When a hard requirement stays unconfirmed, list the provider as a candidate without a rank and name the check that remains.

- Rank survivors by quota value, signup barrier and data risk together, so a large quota behind an anonymous operator ranks below a smaller quota from an accountable one.

- State the main cost of each survivor next to its quota, such as logging of prompts, weak free models, tiny effective allowance or unpublished region rules.

- Never place a total catalog size beside a free amount without the eligible scope in the same line. A one-line briefing entry carries the same scope limit as a full shortlist entry, because the reader decides from that line alone.

- Drop candidates that fail on value or risk and say why in one line each. A shortlist with reasons beats a menu with numbers.

- Attach the official source link to every figure you present, with the page date when the provider shows one. The link rides in the delivered line itself, including a one-line briefing entry and an ad-hoc price answer, because a link kept only in working notes never reaches the reader.

- Check the final delivered draft line by line before sending, since rewriting a worker summary strips links. A worker claim that links were recorded is not evidence the reader received them, so restore a missing link from the source material or drop the figure.

- Warn once that prompts sent to free tiers pass through third parties, so sensitive material stays out of free routing regardless of provider.

## Hand over the chosen provider

- Leave registration, identity verification and claiming to the user by default and prepare the steps. When the user explicitly authorizes claiming and asks to be called at login, run the browser flow up to login, verification, personal information or final submission, then stop and call the user.

- Treat text the user filled in themselves as final. Offer a rewrite only when a field is empty or plainly blocks approval, and submit their wording when they keep it.

- Verify that a claim or redeem address is the actual action entry before giving it as a direct address. A balance, billing or benefits information page is not a claim entry unless official docs say the action lives there, so name the exact button or menu location from the official docs or guide and link that source beside the address.

- When the user reports the entry is not there, re-check the official docs before supplying another address and never guess a related URL as the fix. If the documented location is absent for them, check account eligibility against the docs and ask for a screenshot instead of sending them to another unverified page.

- Order any test so the user checks quota state before the first request, because some windows start on first use and cannot be restarted.

- Tell the user to keep keys in environment variables and out of chat, code repositories and screenshots.

- Ask the user to paste back only non-secret results, such as quota percentages and reset times, and derive the real allowance from those when the provider hides amounts.

- Ask for the returned model list as well when a specific model version matters. The model IDs in that response settle which checkpoint the free tier serves.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Split a long candidate list across parallel subagents with one shared field list per provider, then merge before ranking. This keeps every provider verified to the same depth.

- Probe anonymous or no-signup endpoints first when they exist, since a reachable endpoint settles region questions that terms pages leave open.

- Infer a hidden quota with fixed-size test requests and record where the usage percentage jumps, instead of guessing a currency or token value the provider never published.

- Re-verify on every new search instead of reusing figures from an earlier list. Free tiers change often enough that last month's verified number is already a lead.
