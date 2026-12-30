# Proxy Subscription Verification

## Lock the hard requirements first

- Extract every hard requirement from the user request before searching. Record each required node city at city level, the monthly traffic need, any device or speed need, and any budget ceiling the user states.

- Treat a named city as a city-level gate. A provider that lists only the country has not passed that gate, however strong its price or third-party speed figures look.

## Gather leads without trusting them

- Mine ranking list sites, review blogs and search results for candidate names only.

- Treat every price, node count, speed and latency figure from a lead source as unverified until an official page confirms it. Ranking list sites often carry promotional redirect links and affiliate commissions.

- Never present a promotional redirect link as the provider address. Resolve the official domain from the provider's own pages, and when only a redirect can be found, say so plainly and tell the user to verify the landing domain before registering or paying.

## Verify each candidate on official pages

- Open the provider's own pricing, node and terms pages for every candidate you plan to present. Use `browser.open` for page text and `browser.browse` when a page needs interaction.

- Confirm each required node city by name on an official page. Record the exact city names the provider lists, and say plainly when a required city appears nowhere on official pages.

- Record each plan price with its billing period, traffic allowance, speed cap, device limit and reset cycle. Record monthly and annual prices separately, and never present an annual discount as a monthly price.

- Record free trial terms exactly, covering traffic amount, trial days, which nodes the trial opens, and whether a payment method is required to start the trial.

- Record signup and payment barriers in full, covering accepted payment methods and any account requirement before purchase.

- Record the legal operator when the provider names one, and say plainly when no operator is named anywhere.

- Confirm the official domain before handing over any address. Warn about lookalike domains found in search results, and tell the user to register and pay only through the confirmed domain.

## Rank only after the gates pass

- Rank only providers that pass every hard city gate on official evidence. Keep providers with an unconfirmed city as unranked candidates and name the check that remains.

- Rank survivors by total cost for the required traffic, trial availability, node coverage depth in the required cities, and signup barrier and operator risk together.

- Drop candidates that fail a gate and say why in one line each. Drop providers that exist only on promotional pages with no official page you could verify.

- Attach the official source link to every figure you present. Mark speed and latency figures from third-party tests as third-party results, never as official figures.

## Order the purchase trial first

- Leave registration and payment to the user. Prepare the steps, never perform them for the user.

- Order any free trial before a paid plan. The user checks the panel node table first and confirms every required city is open on the trial tier before paying. When the panel does not show a required city, the user does not pay.

- Recommend the shortest paid period first, then testing each required city node during peak evening hours before any annual commitment.

- Ask the user to paste back the panel node list, which holds no secret, so city coverage can be checked against the gates.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Split a long candidate list across parallel subagents with one shared field list per provider, then merge before ranking. This keeps every provider verified to the same depth.

- Prefer a provider whose official page names the required cities and offers a trial with no payment method required, since the panel check then settles the city gate before money moves.

- Re-verify prices and node lists on every new search instead of reusing figures from an earlier list. Plans, prices and node coverage change often enough that an older verified figure is already a lead.
