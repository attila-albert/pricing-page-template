# Pricing page template

A single-file, dependency-free pricing page: three plans, a monthly/yearly toggle, an FAQ that answers the questions that stop people from buying, and a layout that puts the recommended plan first on phones.

Open `index.html` in a browser. Edit the `PLANS` array at the bottom to change names and prices.

## What is in it

- Three plan cards (Trial, Pro, Team) with "who it is for" lines above the feature lists
- Monthly / yearly switch that shows the yearly saving as an amount
- FAQ: cancelling, card for the trial, what happens to your data
- Light and dark mode via `prefers-color-scheme`
- Accessible: real buttons, visible focus, AA contrast
- Recommended plan moves to the top under 640 px

## Copy guidelines baked in

- Buttons say what happens ("Start 14-day free trial"), not "Get started".
- Each plan says who it is for before listing features.
- Prices are shown the way people are charged.

## Using it with an AI agent

Give your agent this file plus your real plans and say: "Adapt pricing-page-template/index.html to our design tokens; keep the structure and copy rules." It is easier for a model to adapt a good page than to invent one.

## Credit

Built while working on [Ninja Builder](https://ninjabuilder.app), a desktop app that runs the AI subscription you already pay for with agents, playbooks and a live preview (14-day free trial, then $4.99/month).

## License

MIT
