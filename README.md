# FlipperHost OpenVZ VPS: Is the $4.95/Month Standard Cheaper Than the $44.99/Year 4GB Promo? Plan Table, Add-on Prices and Refund Terms

FlipperHost runs two OpenVZ lines at once, and the one that looks cheaper on the price list is not the cheaper one per gigabyte. The catalog entry is **OpenVZ Standard at $4.95/month**: 512MB RAM plus 512MB vSwap, 4 cores, 50GB disk, 3TB of traffic, one IPv4. The yearly promo line lists an **OpenVZ 7 container with 4GB RAM, 4 vCPU, 60GB SSD and 8TB for $44.99/year**, which works out to roughly **$4.49/month**.

Both are current listings from the same company. They sit in different parts of the store, have different stock, and are priced on different logic. What follows is the full plan table, what the add-ons cost, how OpenVZ differs from the KVM line here, and the terms that decide whether the low price holds up.

> **Quick pick:** If you can pay for a year and the promo is in stock, the 4GB OpenVZ 7 plan at $44.99/year is the better buy for almost everyone. It costs less per month than OpenVZ Standard and gives eight times the RAM. If you need Windows, Docker or your own kernel, skip OpenVZ and take **KVM Premium at $19.95/month**, the cheapest KVM plan that was actually orderable in November 2026. 👉 [Check current OpenVZ pricing and stock](https://www.flipperhost.com/billing/aff.php?aff=395)

## Every FlipperHost VPS plan on the price list

Prices below are monthly, in USD, from the plan catalog as listed in November 2026. All are US locations.

| Plan | RAM / CPU | Disk | Traffic | Price/mo | Order |
| --- | --- | --- | --- | --- | --- |
| OpenVZ Standard | 512MB + 512MB vSwap / 4 cores | 50GB HDD | 3TB | **$4.95** | [OpenVZ Standard price](https://www.flipperhost.com/billing/aff.php?aff=395) |
| KVM Basic (out of stock) | 768MB / 1 core | 20GB | 5TB | $6.95 | [KVM Basic price](https://www.flipperhost.com/billing/aff.php?aff=395) |
| KVM Standard (out of stock) | 1GB / 1 core | 40GB | 3TB | $9.99 | [KVM Standard price](https://www.flipperhost.com/billing/aff.php?aff=395) |
| Windows Basic | 1GB / 1 core | 40GB | 3TB | $9.99 | [Windows Basic price](https://www.flipperhost.com/billing/aff.php?aff=395) |
| KVM Professional (out of stock) | 2GB / 2 cores | 60GB | 6TB | $14.95 | [KVM Professional price](https://www.flipperhost.com/billing/aff.php?aff=395) |
| Windows Standard | 2GB / 2 cores | 60GB | 6TB | $14.95 | [Windows Standard price](https://www.flipperhost.com/billing/aff.php?aff=395) |
| KVM Premium | 3GB / 3 cores | 80GB | 9TB | $19.95 | [KVM Premium price](https://www.flipperhost.com/billing/aff.php?aff=395) |
| Windows Professional | 3GB / 3 cores | 80GB | 9TB | $19.95 | [Windows Professional price](https://www.flipperhost.com/billing/aff.php?aff=395) |
| KVM XPremium | 4GB / 4 cores | 100GB | 15TB | $24.95 | [KVM XPremium price](https://www.flipperhost.com/billing/aff.php?aff=395) |
| Windows Premium | 4GB / 4 cores | 100GB | 15TB | $24.95 | [Windows Premium price](https://www.flipperhost.com/billing/aff.php?aff=395) |
| Managed Basic (OpenVZ) | 2GB / 4 cores | 60GB | 3TB | $29.95 | [Managed Basic price](https://www.flipperhost.com/billing/aff.php?aff=395) |
| Managed Standard (OpenVZ) | 3GB / 4 cores | 80GB | 8TB | $34.95 | [Managed Standard price](https://www.flipperhost.com/billing/aff.php?aff=395) |
| Managed Professional (OpenVZ) | 4GB / 4 cores | 100GB | 6TB | $39.95 | [Managed Professional price](https://www.flipperhost.com/billing/aff.php?aff=395) |
| Managed PremiumKVM | 3GB / 3 cores | 80GB | 9TB | $44.95 | [Managed PremiumKVM price](https://www.flipperhost.com/billing/aff.php?aff=395) |
| Managed XPremiumKVM | 4GB / 4 cores | 100GB | 15TB | $49.95 | [Managed XPremiumKVM price](https://www.flipperhost.com/billing/aff.php?aff=395) |

Two things in that table matter more than the specs.

**Stock.** In November 2026 the three smallest KVM plans (Basic, Standard, Professional) were flagged as unavailable, with the cart showing zero units. The cheapest Linux KVM you could actually order was KVM Premium at $19.95. The Windows plans carried no such flag at the time, so if you specifically want a small Windows box at $9.99, check the cart before assuming the answer is no.

**Port speed.** The unmanaged KVM and Windows plans ship on a 100 Mbit/s port. The managed plans list 300 to 600 Mbit/s, and the promo plans described below advertise 1Gbps. That difference often matters more than 1GB of extra RAM.

Managed plans include cPanel/WHM and two IP addresses. Everything else on this list is self-managed by default.

## The yearly promo line is a separate shelf, and it undercuts the price list

FlipperHost also sells fixed-configuration promo VPS from a different store path. These are not the same products as the catalog plans, and the lineup rotates, so treat the table as a snapshot rather than a permanent menu.

| Promo plan | RAM / CPU | Disk | Traffic | Price |
| --- | --- | --- | --- | --- |
| OpenVZ 7 4GB | 4GB / 4 vCPU | 60GB SSD | 8TB | **$44.99/yr (≈$4.49/mo)** |
| OpenVZ 7 6GB | 6GB / 6 vCPU | 100GB SSD | 12TB | $59.99/yr (≈$5.99/mo) |
| OpenVZ 7 8GB | 8GB / 7 vCPU | 150GB SSD | 20TB | $89.99/yr (≈$8.99/mo) |
| KVM 2GB | 2GB / 2 vCPU | 35GB SSD | 5TB | $29.99/yr |
| KVM 3GB | 3GB / 2 vCPU | 45GB SSD | 7TB | $39.99/yr |
| KVM 5GB | 5GB / 4 vCPU | 75GB SSD | 10TB | $69.99/yr (≈$6.99/mo) |
| KVM 8GB | 8GB / 7 vCPU | 150GB SSD | 20TB | $99.99/yr |

Put the two shelves side by side and the odd part is obvious. OpenVZ Standard gives you 512MB for $4.95 a month, or $59.40 over a year. The OpenVZ 7 4GB promo gives you 4GB, 60GB of SSD and 8TB for $44.99 a year. **The plan with eight times the RAM is $14.41 cheaper per year.** Same company, same virtualization type, same order flow.

Why would anyone still buy OpenVZ Standard? Monthly billing. The promo line is built around annual prepay, and the monthly option on promo plans (where offered) is billed at a higher rate. If you want to test the host for a month before committing $45, the $4.95 catalog plan is the low-risk entry. It is also the only OpenVZ option currently shown at a sub-$5 monthly rate, which is presumably what the price list is for.

## OpenVZ or KVM on this host?

FlipperHost's own product copy positions OpenVZ as the entry point for buyers who want the lowest possible VPS price, and KVM as the step up. That matches the pricing: OpenVZ starts at $4.95, KVM at $6.95, and the gap widens as you climb.

The technical difference matters for what you plan to run. OpenVZ containers share the host kernel. You get root and you can install most Linux software, but you cannot load your own kernel modules, you cannot run Docker reliably in the way you would on a real VM, and Windows is off the table. KVM gives you a full virtual machine with its own kernel, which is what you need for Windows templates, custom kernels, or anything resembling a nested virtualization setup.

For a VPN endpoint, an IRC bouncer, a small static site, a monitoring node or a build runner, the OpenVZ 7 4GB promo covers it at $44.99 a year. For Windows, Docker hosts, or workloads where a noisy neighbour on the same kernel worries you, pay for KVM. The cheapest KVM that was actually in stock costs $19.95/month, which is a $15 monthly jump over OpenVZ Standard. That jump buys isolation, not capacity.

Both virtualization types are provisioned through a control panel with one-click reboot and OS reinstall, and the OpenVZ product page states that plans can be upgraded or downgraded instantly, including RAM, disk and bandwidth, without downtime or data loss. Free cPanel-to-cPanel migrations are offered if you are moving sites in. 👉 [See the OpenVZ Standard listing and what the cart quotes today](https://www.flipperhost.com/billing/aff.php?aff=395)

## What upgrades cost after you buy

OpenVZ add-ons are priced in fixed increments, which makes it easy to price out a custom size. These are the published rates:

| Add-on | Price |
| --- | --- |
| 256MB RAM | $1.25/mo |
| 512MB RAM | $2.00/mo |
| 1024MB RAM | $3.00/mo |
| 2048MB RAM | $5.00/mo |
| 3072MB RAM | $7.00/mo |
| 4096MB RAM | $8.00/mo |
| Disk, per 10GB | $1.00/mo |
| 1000GB traffic | $1.00/mo |
| 3000GB traffic | $2.00/mo |
| 6000GB traffic | $3.00/mo |
| 10000GB traffic | $4.00/mo |
| Unmetered traffic | $10.00/mo |

Do the arithmetic before you build a plan this way. Taking OpenVZ Standard from 512MB to 2GB means adding 1.5GB of RAM, which the add-on list prices at $5.00/month on top of the $4.95 base, so **$9.95/month for a 2GB container with 50GB of disk**. The 4GB OpenVZ 7 promo is $44.99 for a whole year. Add-ons exist for people who need to grow an existing server in place, not as a cheaper path to a bigger one.

On the KVM side, the published add-ons are 2TB of extra traffic for $8/month and a cPanel/WHM licence for $19/month. Extra IP pricing is quoted differently on different pages, so confirm it in the cart rather than trusting a number from a marketing page.

## Yearly vs monthly: what the discount is worth

KVM Premium is the clearest example because the order form shows all three terms. At $19.95/month it costs $239.40 a year. Choose 12 months and the form drops to $16.58/month, roughly **$199/year**, a saving of about $40. Three months bills at $19.00/month, six at $18.00/month. There is no setup fee at any term.

That is a real discount, but it is a 17% discount on a plan you have not tested yet, and the refund window is short. Which brings up the terms.

## The terms that change the math

The service terms are dated 2018, and several clauses do not match the marketing pages. Read them before paying for a year.

**VPS refunds are 3 days, with a condition.** The money-back guarantee on VPS applies for three days and only if the IP addresses have not been blacklisted. The 30-day guarantee on the home page (45 days in the terms) covers shared and reseller hosting, not VPS. A refund back to a card can take up to 30 days. Three days is enough to confirm the box boots and the network behaves; it is not enough to judge stability over a month.

**Backups are yours.** The host states it accepts no liability for data loss on VPS. Nothing in the plan list includes a backup service. Budget for off-server backups from day one.

**Non-payment costs $25 to undo.** Renewal reminders go out seven days ahead. If a server is suspended for non-payment, reconnecting it costs a $25 fee on top of the balance.

**There is no downtime compensation.** The plans advertise a 99.9% uptime guarantee, but the terms contain no credit or compensation clause. Treat the 99.9% as a target, not a contract term.

**Unmanaged means unmanaged.** Script help is billed at $80/hour and server maintenance at $85/hour. A single hour of support costs more than a year of the 4GB promo. If you cannot administer a Linux box yourself, price the managed line instead, starting at $29.95/month with cPanel and two IPs included.

**Prohibited use carries fees.** Spam cleanup is $50 per IP. IP scanning, password brute-forcing, proxy scripts, IRC bots, high-load game servers and illegal content are all banned. The contract is governed by Michigan law.

The company itself was founded in 2009 and describes itself as part of the Invest Lion group. The contact page gives a postal address in Tirana, Albania, registered to a sole trader, with no registration number for a legal entity. Support runs 24/7 through tickets and live chat, **in English only**; ticket requests in other languages are not accepted under the rules.

## Who should not buy this

Skip FlipperHost OpenVZ if any of these describe you:

- **You need a small Windows VPS today.** The Windows plans start at $9.99 for 1GB, but the KVM tiers underneath them were showing zero stock in November 2026, so verify availability before planning around it.
- **You want someone to fix your server.** At $80/hour for script help, a $5 VPS becomes the most expensive option on your invoice the first time something breaks.
- **You need an SLA with teeth.** No compensation clause exists, so a bad week on the node costs you money and gets you an apology.
- **You need a current OS.** The supported template list still includes Windows Server 2012 R2 and 2016, CentOS 7 and Debian 9. Check that your distribution is offered before ordering.
- **You need phone support or a non-English interface for tickets.** Live chat and tickets are English-only.
- **You just want to host a website.** Shared hosting here starts at $2.99/month across eight plans, and VPS administration is a cost you do not need to take on for a brochure site.

## Before you pay

Three checks take ten minutes and prevent most of the regret in this price range.

1. **Ping the network from your location.** Published test IPs: Los Angeles 104.223.119.130 and 198.23.226.5, New York 192.3.185.50, Atlanta 107.172.27.194. The promo pages list Los Angeles, New York and Atlanta; other pages mention Dallas, Miami and Chicago, so confirm the location at checkout rather than assuming.
2. **Open the cart and read the price and stock there.** Page copy and cart configuration do not always agree on specs, and the promo lineup rotates. What the cart quotes is what you pay.
3. **Decide your billing term against the 3-day refund.** If you are new to the host, one month at $4.95 buys information that a $44.99 annual commitment cannot be refunded out of after 72 hours.

The decision rule is short. Small Linux workload, can prepay a year, promo in stock: take the 4GB OpenVZ 7 plan at $44.99/year, because nothing on the monthly price list beats it per dollar. Want to test the host first, or need monthly billing: OpenVZ Standard at $4.95/month. Need Windows, Docker or kernel control: KVM Premium at $19.95/month. Need someone else to run the server: the managed line from $29.95/month, where cPanel and two IPs are included and the $80/hour clock never starts.

👉 [Start with the 4GB OpenVZ 7 promo or check what the cart currently has in stock](https://www.flipperhost.com/billing/aff.php?aff=395)

## FAQ

**Can I run Windows on an OpenVZ plan?** No. OpenVZ containers share the host kernel, so Windows requires the KVM or Windows VPS line.

**Can I upgrade later without reinstalling?** The OpenVZ product page states that RAM, disk, bandwidth and whole-plan changes are applied instantly, with no downtime claimed and no data loss. Add-on pricing is listed above so you can estimate the cost before you commit.

**Is there a setup fee?** None is shown on the order form for the catalog plans or the promo plans.

**Does the annual price renew at the same rate?** The order form shows the term discount at checkout; renewal pricing is not published as a separate schedule, so confirm it in the client area before your first renewal date, and note that reminders arrive only seven days ahead.
