# chicagovps shared hosting: which plan is enough, what happens at renewal, and is it really a VPS? (Full plan and price table)

ChicagoVPS sells three cPanel shared hosting plans: Beginner at $3.95/month for 20GB of disk, Standard at $7.95/month for 100GB, and Advanced at $9.95/month with unlimited disk. Standard is the plan most sites should buy, since $2 over Beginner gets you five times the storage and unlimited domains. Renewal pricing isn't published on any official page, and neither is a refund window, so both are questions to settle before you pay.

Below are the three plans with their real limits, a separate set of WordPress-labelled plans that only show up in the billing catalog, the per-gigabyte math, and the parts of the offer that plan cards tend to leave out.

> **Quick pick.** One small site under 20GB: Beginner, $3.95/month. Several sites or more than 20GB: Standard, $7.95/month, and it's the cheapest per gigabyte on the shared line. Genuinely need unlimited disk: Advanced, $9.95/month. All three are monthly prices; renewal rates are not published.
>
> 👉 [See the three shared hosting plans and current prices](https://billing.chicagovps.net/aff.php?aff=2638)

## All three cPanel plans, side by side

| Plan | Disk space | Domains / databases | Price (monthly) | Order |
| --- | --- | --- | --- | --- |
| Beginner | 20GB | 1 domain / 1 database | $3.95/mo | [Order Beginner](https://billing.chicagovps.net/aff.php?aff=2638) |
| Standard | 100GB | Unlimited / unlimited | $7.95/mo | [Order Standard](https://billing.chicagovps.net/aff.php?aff=2638) |
| Advanced | Unlimited | Unlimited / unlimited | $9.95/mo | [Order Advanced](https://billing.chicagovps.net/aff.php?aff=2638) |

Every tier includes unlimited data transfer, free setup, free migrations, and a dedicated IP listed among the plan features. Prices are monthly; the page also carries Annually and Biennially toggles, but the discounted long-term rates aren't shown in the captured data, so treat the monthly figure as the only number you can quote with confidence.

## The WordPress plans that only exist in the billing catalog

The vendor's billing catalog lists six plans, not three. The extra three are labelled WordPress Shared, and they price lower at the entry point:

| Plan | Disk space | Domains | Price (monthly) |
| --- | --- | --- | --- |
| WordPress Shared 10GB | 10GB | 1 | $2.95/mo |
| WordPress Shared 50GB | 50GB | 20 | $8.95/mo |
| WordPress Shared 100GB | 100GB | Unlimited | $14.95/mo |

All three list unlimited bandwidth. They do not appear on the official shared hosting service page, which shows only Beginner, Standard and Advanced. A reviewer that tracked both pages flagged the mismatch directly, noting that plan names and pricing vary between the billing catalog and the service page.

So the honest position is this: the three WordPress tiers exist in the order system as of a September 2026 check, but the product page doesn't describe them, and nothing on either page explains what "WordPress Shared" adds beyond the name and the disk allowance. If you want one, confirm with support what's actually provisioned before paying, and compare it against the cPanel plans first, because the math below does not favour them.

## What you actually pay per gigabyte

Disk is where the three cPanel plans separate.

Beginner works out to roughly **$0.20 per GB** ($3.95 for 20GB). Standard lands near **$0.08 per GB** ($7.95 for 100GB), which makes it the cheapest storage on the shared line by a wide margin. Advanced has no per-GB figure to compute because the disk is unlimited.

The WordPress tiers look cheaper at the top of the table and aren't, once you normalise:

- **Standard vs WordPress Shared 50GB.** Standard is $7.95 for 100GB and unlimited domains. WordPress Shared 50GB is $8.95 for 50GB and 20 domains. You pay a dollar less for double the disk and no domain cap.
- **Beginner vs WordPress Shared 10GB.** The $1 gap ($3.95 vs $2.95) buys double the storage plus free migration, which the WordPress 10GB listing doesn't mention.
- **Advanced vs WordPress Shared 100GB.** Advanced is $9.95 with unlimited disk; WordPress Shared 100GB is $14.95 with a 100GB cap. Five dollars more for a ceiling.

Unless support can explain a concrete WordPress-specific difference, the cPanel plans win on every comparison the published numbers allow.

👉 [Compare Beginner and Standard on the order page](https://billing.chicagovps.net/aff.php?aff=2638)

## Limits the plan cards don't spell out

These are the items that decide whether the price you see is the price you'll pay.

- **One data center.** All shared hosting servers sit in the Buffalo data center. One country, one location. The six US locations the company advertises belong to the VPS line and don't apply here. If your audience is far from the eastern US, that's a latency factor you can't fix from a control panel.
- **Renewal price is not published.** Every tier shows a monthly rate and nothing about what it becomes after the first term. Assume nothing about price lock and get it in writing.
- **Refund terms are not published.** No money-back period is stated on the plan pages. There's also no free plan and no stated free trial.
- **Free SSL isn't listed.** SSL isn't mentioned among the shared hosting features. Don't count it in your cost comparison until support confirms it.
- **The dedicated IP needs a check.** All three plan cards list a dedicated IP next to free setup and free migrations. Whether that's bundled into the monthly price or added at checkout isn't stated on the page.
- **The uptime figure is a claim.** The billing side lists a 100.000% uptime SLA. That's a published number from the vendor's own pages, not an independently measured result, and no third-party test backs it up.

## What's confirmed on the feature list

The stack is standard for budget shared hosting, which is fine for a small site: CloudLinux on the servers, cPanel as the control panel, daily backups, Intel Xeon processors with RAID10 arrays, a 1Gbps DDoS mitigation layer monitored around the clock across layers 1 through 7, an adaptive software firewall, and active log review that blocks intrusion attempts in real time. Migrations are free, and support is advertised as 24/7/365.

CloudLinux matters more than it sounds at this price. It isolates accounts from each other so one runaway site on the same machine is less likely to take yours down with it.

👉 [See what the shared hosting plans include](https://billing.chicagovps.net/aff.php?aff=2638)

## "chicagovps" is in the name. Are these VPS plans?

No. The plans on this page are shared hosting with cPanel and CloudLinux, on a server you share with other accounts. The VPS products are a separate line with separate pricing, and mixing the two up is the most common mistake buyers make with this brand.

The VPS side starts at $3.95/month for 1GB of RAM and runs to $45/month for 16GB, built on OpenVZ with 20TB of bandwidth. It behaves differently in ways that matter: if a VPS burns through its monthly bandwidth it gets suspended automatically, with extra bandwidth sold separately. Support on unmanaged VPS is scoped to network and hardware issues, and administrative help can carry a charge. The internal VPS backups exist for disaster recovery and are not meant to replace your own backups. Windows VPS plans start at $6.95 and $24.95.

Shared hosting doesn't put those bandwidth-suspension and support-scope rules in front of you the same way, and it comes with the control panel and daily backups described above. If you want a server you administer yourself, the shared plans are the wrong purchase. If you want a website with cPanel and someone else handling the machine, they're the right one.

## What the 3.0 and 3.5 scores actually measure

Two review sites score ChicagoVPS at 3.5/10 and 3.0/10. Both scores sit inside **VPS hosting** rankings (one places it 234th of 392, the other 205th of 227), while the plans being scored in the same review are shared hosting. One of those sites also discloses that vendors can pay for ranking positions and for fuller reviews that may change a score.

That doesn't make the scores meaningless, but it does mean a low VPS-category rank isn't a verdict on a $7.95 cPanel plan. The other side of the ledger: a third review site shows no user reviews for ChicagoVPS at all. There's no pool of verified customer feedback to cite either way, so anyone telling you users love it or hate it is working from something other than published reviews.

## Which plan to pick

Match the plan to the site, not to the biggest number on the page.

- **One site, a blog or a brochure page, well under 20GB of files and mail.** Beginner at $3.95. The single database and single domain are real constraints, so this stops being viable the moment you add a second site.
- **Two or more sites, or a store with a few thousand images.** Standard at $7.95. Unlimited domains and databases plus 100GB at the lowest per-GB rate on the line. This is the default choice.
- **Unlimited disk genuinely required, or many sites under one account.** Advanced at $9.95. Two dollars over Standard for the disk cap removed, which is a small jump for the one limit that's hardest to work around later.
- **You specifically want WordPress packaging.** Compare the WordPress Shared tiers against Standard before ordering, and get support to explain what the WordPress label changes. On published numbers alone, Standard beats the 50GB and 100GB WordPress tiers on both price and disk.

Before you pay, get four things confirmed in writing: the renewal rate after the first term, the refund window and its conditions, whether an SSL certificate is included, and whether the dedicated IP listed on the plan card is part of the monthly price.

👉 [Start with the Standard plan at $7.95/month](https://billing.chicagovps.net/aff.php?aff=2638)
