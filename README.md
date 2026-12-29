# US and Australia Policy Simulator

[Open the simulator](https://us-plus-australia-policy-simulator-bm2t.pages.grok.bot/). Choose a country and compare a policy scenario with its baseline. Change one assumption at a time to see how it affects the model's economic and household projections.

These are illustrative scenarios. They cannot establish what a party would deliver or what an individual household will receive. They carry no official endorsement and provide no financial advice.

## Where the numbers come from

- **Starting values and policy settings.** Use the Data & sources tab and the [model code](src/simulator.tsx). The tab links to agencies, published platforms and secondary analyses. Source quality varies.
- **Estimates.** The dashed bands use separate assumptions for [items without an official costing](data/uncosted_items.json). Inspect the [ranges, sources and confidence labels](data/estimates.json) before using them. Whole-program totals and household amounts have different units.
- **Corrections.** Read the [change notes](docs/data-fixes.md) and [correction records](data/data-fixes.json). For example, ECN-23 explains why the national dental proposal disappears from the uncosted estimates.

## Check the implementation

From a clone with Git history, install the development dependencies and run the local checks.

~~~sh
npm install
npm run test:inputs
npm run test:engine
~~~

[Input checks](tests/inputs_match.js) compare displayed rows with starting values. The [engine regression](tests/engine_r11.js) uses Git revisions `b697469` and `c54b052` by default. It adjusts inputs for the main scenario comparison and separately checks the impact of the baseline changes. A source ZIP lacks that history. Passing both checks still leaves the model's predictive accuracy open.

The [browser tests](tests/lib.js) use Puppeteer and default to the hosted page. Set `CHROME` to your browser executable before running `npm test` or `npm run test:landing`. See [package.json](package.json) for preset and other regression checks and [the local UI stand-in](src/kit-mock.tsx) for offline development.

[MIT licence](LICENSE)
