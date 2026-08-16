# Tax Reset Ledger

A calculator comparing New Zealand's current tax and transfer system (2026-27) against
The Opportunities Party's proposed **Tax Reset**, line by line.

Enter your income, household and land value; it shows income tax, ACC levy, Working for
Families, NZ Super, the proposed Citizen's Income, Child Support Income and the Land Value
Tax side by side, plus how much of any nominal gain survives a price response.

**Live page:** https://matttable.github.io/tax-reset-ledger/

## How it works

Single self-contained HTML file. No build step, no dependencies, no analytics, no network
requests. Every figure is computed in the browser; nothing is transmitted.

## Rates modelled

**Current, 2026-27** - income tax 10.5 / 17.5 / 30 / 33 / 39% at thresholds $15,600,
$53,500, $78,100 and $180,000; ACC earners' levy 1.75% capped at $156,641; Independent
Earner Tax Credit; Working for Families; NZ Super at the after-tax M rates from 1 April 2026.

**TOP Tax Reset** - income tax 28 / 34 / 39% at $50,000 and $200,000; Citizen's Income of
$19,400 per adult, tax free and never abated; Child Support Income by child age;
supplementary supports abating at 10c in the dollar; Land Value Tax of 1.75% urban and
0.5% rural on unimproved land value.

**KiwiSaver** is modelled on both sides, since it is voluntary today and compulsory under
the Tax Reset. Today's employee contributions come out of after-tax pay and the employer
share is docked ESCT; KiwiSaver 2.0 exempts the whole 12% from income tax, so it changes
the tax you pay as well as what you save. Contribution rates are adjustable, including the
eight-year phase-in.

Full assumptions, judgement calls and sources are documented inside the page itself.

## Caveats

This models two published policy settings. It is not tax advice and cannot see your actual
circumstances. The Tax Reset is an election proposal, and several parts of it - notably the
Housing Support Income amount and the point at which supports begin to abate - are not
pinned down in the policy document and are estimated. Those estimates are exposed as
controls so you can set your own.

## Sources

- [TOP Tax Reset policy document](https://cdn.opportunity.org.nz/documents/policy/tax-reset-policy.pdf)
- [Inland Revenue](https://www.ird.govt.nz/)
- [Deloitte election tax alert](https://www.deloitte.com/nz/en/services/tax/perspectives/election-tax-policies-part-one.html)

## Licence

Code is [MIT licensed](LICENSE). Policy figures are drawn from the public sources above and
remain the work of their publishers.

Independent project, with no affiliation to any political party, Inland Revenue, or any
organisation cited here.
