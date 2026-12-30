# Free Compute Opportunity Verification

## Start from the job the machine must do

- Search memory and recent conversation for free compute the user already holds, already claimed or already rejected before you search the web. Drop held and rejected offers from new candidates instead of presenting them again.

- Pin down the access method the user needs before ranking anything, such as SSH, a web console, an agent sandbox or app deployment only. A free tier without the needed access method fails the task no matter how large its specs look.

- Treat community posts, forum threads and aggregator lists as leads for names only. Every spec, barrier and reclaim rule from a lead stays unverified until an official page or the live console confirms it.

- Separate what a lead claims from what official pages confirm when the user hands you a post or link. Name any claim the official pages contradict, such as a no-verification claim that the console disproves, before the user acts on it.

## Verify each candidate on official pages

- Open the provider pricing, docs, terms and console pages for every candidate you plan to present. Use `browser.open` for page text and `browser.browse` when a page needs interaction.

- Confirm registration is currently open to new users before presenting a candidate as claimable. A pricing page describing a free plan does not prove signup is still open.

- Record the access method in full, covering SSH, web terminal, remote desktop, API only or agent sandbox only, plus root or sudo rights, operating system choices and whether Docker runs. State plainly when SSH is absent, because a cloud sandbox is not a server the user can log into.

- Record the specs that decide real use, covering CPU, memory, disk, instance or app count, bandwidth or egress allowance and region choices. Note when a region is often out of stock or restricted to a few locations.

- Record persistence in full, covering whether the machine runs continuously, pauses when idle, stops after a session limit, or is deleted after inactivity. An idle pause or reclaim rule decides whether the tier can host anything permanent.

- Record networking limits, covering public IPv4 or IPv6, open ports, inbound reachability and any ban on proxies, VPNs or other common uses. A machine without a public address cannot serve the jobs that need one.

- Record every signup and activation barrier, covering card requirements, phone or mobile device verification, identity checks, account age rules and manual review. Check the barrier at the step that creates the machine, not only at account signup, because a free plan can open while creation still demands verification.

- Record what continuing costs once the free amount ends, covering minimum top-up, subscription requirements, pay-as-you-go availability and auto-charge. A free plan that only unlocks through a paid plan is not a free tier.

- Record where data sits and who can read it, covering host access to files and prompts, logging and the legal operator when the provider names one. Say plainly when no operator is named anywhere.

- Run a completeness check before presenting any candidate, covering open registration, access method, specs, persistence and reclaim rules, networking limits, barriers and continuation cost. Check any unchecked field first, or present the provider only as an unverified lead with no rank and no recommendation.

## Rank and present the survivors

- Rank by fitness for the stated job first, then specs, barrier and reclaim risk together. A smaller machine with the needed access method and no idle deletion outranks a larger sandbox without it.

- State the main limit beside the specs in the same line, such as idle pausing, no public address, manual review or a card requirement. The reader decides from that line alone.

- Attach the official source link to every figure and limit you present, including in a short ranked list. A candidate list with specs and no links asks the user to choose on numbers they cannot check.

- Drop candidates that fail the access method or the job and say why in one line each. A shortlist with reasons beats a menu with numbers.

## Claim only as far as the user authorized

- Verify the core usability facts, above all the access method and activation barriers, before opening or claiming an offer the user hands you. Claiming first and discovering the machine cannot be reached the way the user needs wastes the claim.

- When the user authorizes claiming and asks to be called at login, run the browser flow up to login, verification, personal information or final submission, then stop and call the user. Login, identity and mobile verification, card entry and final submission stay with the user.

- Present a barrier the official flow adds beyond the lead claim as a choice before proceeding, such as completing verification or stopping with the free plan kept. When the user says stop, stop at once and report exactly what was kept and what was not created, charged or upgraded.

- Treat text the user filled in themselves as final. Offer a rewrite only when a field is empty or plainly blocks approval, and submit their wording when they keep it.

- Report a claim by its verified state, separating plan opened, machine created, login completed and usable access confirmed. An opened free plan with no machine created is not a working server, and the report must say which step it reached.

- Sync a claimed, stopped or rejected status to every place that status lives, such as memory, a briefing to-do list and any tracker page, then read each one back before reporting it recorded.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Split a long candidate list across parallel subagents with one shared field list per provider, then merge before ranking. This keeps every provider verified to the same depth.

- Re-verify on every new search instead of reusing figures from an earlier list. Free tiers change often enough that a number verified last month is already a lead.
