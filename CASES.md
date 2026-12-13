# Three things I fixed

Three problems I found and fixed at FlopHero (Algo Software), a subscription poker training product. I worked on all three with AI coding agents. Customer names and revenue are left out.

## 1. Paying customers missing from the CRM

**The problem.** Payments were in Stripe, but the CRM (where the team tracks customers) had stopped recording new ones for three months.

**What I did.** I compared the two, found the gap and got it fixed with AI coding agents. I kept comparing Stripe, the CRM and who had access to the product, which also showed people with access who were not paying. I emailed them myself and started automating that check.

| Before | After |
|---|---|
| Stripe had 11 new paying customers; the CRM showed none. | The missing customers found, the cause fixed, and the two checked against each other from then on. |

**What I learned.** If two systems should agree, someone has to compare them on a schedule.

## 2. Support alerts that had stopped

**The problem.** Support alerts had stopped working and nobody noticed. Some customers waited up to 2 days before anyone saw their message.

**What I did.** I found the broken alerts and built a replacement with AI coding agents: a check that runs every 5 minutes and flags any customer still waiting on a reply from us.

| Before | After |
|---|---|
| Alerts silent; some customers unseen for up to 2 days. | A check every 5 minutes flags anyone still waiting. |

**What I learned.** When I set up an alert now, I also set up a way to notice if it stops.

## 3. Partner launches that were marked done without being checked

**The problem.** Partners could launch their own branded version of the product. The launch checklist marked steps as done without anyone checking them, and the tool that copied each partner's branding from their website got most of them wrong.

**What I did.** I audited the checklist and had AI coding agents fix the branding tool, testing it on the partners' real websites. The CTO made my audit a required step before every partner launch.

| Before | After |
|---|---|
| Branding right on 2 of the 11 real partner sites; steps ticked without a check. | Branding right on all 11; the audit required before each launch. |

**What I learned.** A tool can look fine until you run it on real examples.

[Back to profile](README.md)
