# Marco Cotas

**AI Operations for billing, support and product quality** · Coimbra, Portugal (remote)

Until January 2027 I run billing, access and support operations at FlopHero, a subscription poker training product, and I build the AI agent systems around that work. I write the spec and the acceptance checks; AI coding agents in Claude Code, which I have used daily since 2025, write the code; I verify the result before it ships.

### What I have built
- **[aiworkcentral.com](https://aiworkcentral.com/):** a job board for AI training work, built and run with AI coding agents I direct. Nearly 4,000 commits in two months, a merge gate where no agent approves its own work (CI plus an independent reviewer agent against a written rule set), a test floor of over 16,000 tests that can only rise, and a daily pipeline that rebuilds, tests, deploys and rolls back on a failed live check.
- **A browser canary for a subscription product:** it ran customer-lifecycle scenarios on staging every day, with real email delivery and test-card payments, and caught billing bugs before release, including a cancellation that never reached the payment provider.
- **Billing and access operations:** day-to-day refunds, access and failed-payment cases, plus checks between Stripe, the CRM and the login system.
- **A help center that AI agents keep current:** a watcher maps each production change to the articles it touches, checks found wrong answers already live, and a repair loop opens and merges fixes on its own.
- **An operations control center:** a local cockpit that turns payments, CRM and analytics data into daily decision cards, with read-only access enforced in code.

**[Three things I fixed](CASES.md)**, with the before and after of each.

### Background
Seven years in phone sales and retention at Altice Portugal, and four years as a professional poker player and coach (game theory, expected value, decisions under uncertainty).

Portuguese (native) · English (fluent) · [LinkedIn](https://linkedin.com/in/marcocotas)
