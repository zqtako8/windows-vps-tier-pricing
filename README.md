# SunServers Windows VPS pricing: what the six tiers cost, whether Plesk is extra, and which plan fits your site count (full comparison table)

SunServer's published Windows VPS comparison page lists starting prices from **$15.90/mo to $89.00/mo**, and that range is as precise as the public pages get. The same table never says which of those five prices belongs to which of the six Windows plans, so any article quoting "$15.90 for the Basic plan" is filling a gap with a guess. The exact per-plan figure sits inside the billing portal at bill.sunservers.net, in the product group labelled Windows VPS Hosting, and that is the number to confirm before you pay.

Below is the plan structure, the differences between tiers that actually change what you can host, and three things the marketing table quietly leaves blank.

> **Quick pick:** seven sites or fewer and modest storage needs, price the Basic tier first. Unlimited domains on a small disk, Business is the next step up and adds 30GB of NVMe. Anything above 150GB of storage pushes you to Professional and beyond. 👉 [Check the current Windows VPS plan prices](https://bill.sunservers.net/aff.php?aff=14)

## The six Windows VPS plans side by side

SunServer publishes a $15.90–$89.00/mo starting-price range for this family without mapping individual prices to plan names. The checkout shows the exact figure for each tier.

| Plan | Hosted websites | NVMe storage | Port speed | Price | Order |
| --- | --- | --- | --- | --- | --- |
| Basic Windows VPS | Up to 7 | 50GB | ~150/350Mb | Confirm at checkout | [ Check price](https://bill.sunservers.net/aff.php?aff=14) |
| Business Windows VPS | Unlimited | 80GB | ~350/550Mb | Confirm at checkout | [ Check price](https://bill.sunservers.net/aff.php?aff=14) |
| Professional Windows VPS | Unlimited | 150GB | ~550/700Mb | Confirm at checkout | [ Check price](https://bill.sunservers.net/aff.php?aff=14) |
| Enterprise Windows VPS | Unlimited | 200GB | ~700Mb/1GB | Confirm at checkout | [ Check price](https://bill.sunservers.net/aff.php?aff=14) |
| Premium Windows VPS | Unlimited | 400GB | ~700Mb/1GB | Confirm at checkout | [ Check price](https://bill.sunservers.net/aff.php?aff=14) |
| Ultra Windows VPS | Unlimited | 7500GB (listed, see below) | ~700Mb/1GB | Confirm at checkout | [ Check price](https://bill.sunservers.net/aff.php?aff=14) |

Four resources are identical on all six tiers, so they don't help you choose: monthly bandwidth is unlimited, every plan includes one dedicated IPv4, MySQL databases are unlimited, and so are email addresses. Free website migration covers up to 7 sites on Basic and unlimited sites on the rest.

The tier ladder is really two ladders stacked together. Storage climbs 50 → 80 → 150 → 200 → 400GB, and port speed climbs from roughly 150/350Mb to 700Mb/1GB, with the last three plans sharing the same network allowance. Once you pass Enterprise, you're paying for disk, not network.

## Three things the feature table doesn't say

**Plesk for Windows costs extra on every tier.** All six rows mark it "Paid". If you want a control panel rather than raw RDP plus PowerShell, add a Plesk licence to the budget. The plan price buys the server, not the panel.

**Empty cells are not a yes.** The captured table shows blank cells for Free Backups, Free SSL, SQL 2012 or 2014 hosting, Full Access, Guaranteed Resources, Instant Activation, DNS Manager, FTP/FTPS, Microsoft Web Deploy, SSI, ASP.NET AJAX, Silverlight 4/5, Python, .NET Core / ASP.NET MVC3, Perl, and "100% Fully Managed". Some of those features appear elsewhere on the same site as included; the table itself does not confirm them per plan. Ask pre-sales which of them come with the specific tier you're buying, especially backups and SSL.

**Ultra's 7500GB looks like a typo.** It is roughly 19 times the Premium tier's 400GB, which would make Ultra a different product category rather than a step up. Treat it as 750GB until SunServer confirms otherwise, and don't choose Ultra on the strength of that number alone.

BitNinja security, snapshots and RDP control are marked free across all six plans, and those three are worth having: RDP control means you're not locked out of managing a Windows box remotely.

## The discount is a term discount, and renewal is the number that matters

SunServer's separate VPS page (a different domain, Linux plans) shows how the company prices: SunVps-1 displays at ₹455/mo against a ₹999 list price, then renews at ₹999/mo on a two-year term. SunVps-2 runs ₹655 against ₹1499, SunVps-3 ₹990 against ₹1999, SunVps-4 ₹1699 against ₹2499. That's a 45–50% first-term discount that expires at renewal.

Those are Linux VPS plans on a different site, so the Windows tiers may not follow the identical structure. The pattern is still the thing to check: the monthly figure on the marketing page can be a term-discounted rate, and the renewal rate is what you'll pay for years two and three. Ask pre-sales for the renewal price of the exact Windows plan in writing. The Windows page also advertises "pay-as-you-go" flexibility, which sits awkwardly next to a two-year renewal term; get the billing cycle confirmed before checkout.

## Which tier fits your workload

The published plan data gives you two variables to decide on: site count and storage.

- **Seven sites or fewer, small databases, light traffic:** Basic. It's the only tier with a website cap, and the 50GB of NVMe is fine for a handful of brochure or WordPress sites.
- **Unlimited domains but small disk:** Business. The jump from Basic buys you unlimited hosted sites and 30GB more storage. If your site count is the constraint, this is the cheapest fix.
- **Storage is the constraint:** skip Business and go to Professional at 150GB. The 30GB gap between Basic and Business rarely justifies a tier on its own.
- **200GB with a 700Mb/1GB port:** Enterprise. This is where the network stops being the bottleneck.
- **400GB or a large SQL Server database:** Premium. Above that, Ultra, but verify the actual storage allocation first.

One gap worth flagging: the six-tier table publishes storage and port speed but no RAM or CPU cores per plan. The price comparison table underneath it lists 2GB DDR5 for several of the price points. For a Windows VPS running SQL Server, RAM matters more than port speed, so confirm the memory allocation for your chosen tier before ordering.

## Refund window: two published answers

SunServer's Windows page advertises a free 30-day money-back guarantee. A separate SunServer VPS page states 15 days from purchase, excluding domain registration and setup fees. The two pages sit on different domains and neither is the checkout, so which policy applies to a bill.sunservers.net order isn't something the public pages settle. Read the terms on the order page, or ask support to confirm the window for the Windows tier in writing.

A third-party review published in August 2026 describes a 30-day money-back policy for server management products with a long exclusion list (dedicated servers, IPv4 leasing, setup fees, domains, software licences) plus a cancellation fee of up to 50% for services cancelled less than seven days before the service date. That's a reviewer's reading of the terms, not SunServer's own wording, but it tells you the exclusions are where the risk sits. Licences and setup fees are the usual non-refundable items.

## What runs on it

The platform is KVM with RAID-10 NVMe storage, and the Windows page claims setup in under a minute. You can upload a custom ISO through the ILO/KVM interface from the control panel and install whatever you want, or pick from more than six Windows Server versions with one click. Full administrator access and RDP control are standard, which covers remote-desktop workloads, Forex and crypto trading terminals, and internal business applications.

The stack list covers ASP.NET MVC3, .NET Core, ASP.NET AJAX, Silverlight 4/5, Microsoft Web Deploy, SSI, SQL Server 2012 or 2014, PHP 5.6 and 8.x, MySQL/MariaDB, Perl and Python. If your application needs a specific older SQL Server build, this is one of the few budget Windows hosts that still names those versions.

Security features include BitNinja, DDoS protection, two-factor authentication, suspicious-login detection, IP whitelisting, per-server firewalls and automated patching. Support runs 24/7 with optional Advanced and Premium tiers plus priority maintenance.

Two specs on the official pages contradict themselves. The processor is described as both "latest Intel Xeon Gold and Platinum" and "SuperMicro Dual AMD EPYC 9374F and 9474F" on the same page. Uptime is stated as 99.99% in one place and 99% in another. Neither is fatal, but if you're migrating a workload that needs a specific CPU family, ask which hardware your plan lands on.

## The cheaper VPS line in the same billing portal

The billing portal separates Windows VPS Hosting from a general VPS hosting group. A third-party price tracker recorded that general line in September 2026 at $2.99/mo for 1 core, 2GB RAM and 50GB NVMe in Dallas, $5.99 for 2 cores and 6GB, $10.99 for 3 cores and 8GB, $14.99 for 6 cores, 24GB and 300GB, up to $65.99 for 12 cores and 100GB RAM. Those specs buy far more per dollar than the Windows tier table suggests, and whether a Windows licence can be added to them is a question worth putting to pre-sales before you default to the branded Windows plans.

## FAQ

**Can I install my own Windows ISO?** Yes. Upload it through the ILO/KVM interface and install from the control panel. SunServer also offers one-click installs for more than six Windows Server versions.

**Is Plesk included?** No. Plesk for Windows is marked paid on all six plans. Budget for the licence separately or manage the server over RDP.

**Does it support remote desktop?** Yes, RDP control is listed as free on every tier.

**Can it run SQL Server and ASP.NET?** The feature list names SQL Server 2012 and 2014, .NET Core, ASP.NET MVC3, AJAX and Silverlight 4/5. Confirm the RAM allocation for your tier before you size a database server.

**How fast is provisioning?** SunServer claims activation in under a minute after ordering. Treat that as a claim until your order completes.

## Before you order

Match the tier to your binding constraint, not to the biggest number in the table. Seven sites or fewer with ordinary storage needs, Basic covers it. Unlimited domains on a small disk, Business. Storage past 150GB, start at Professional and work up; the port speed only changes again at Enterprise.

Then ask two questions before paying: what the renewal rate is for that specific Windows plan, and how many days the refund window actually runs. Both answers vary across SunServer's own published pages, and both affect what you pay over two or three years far more than the first-term discount does. 👉 [Start with the Windows VPS plan list and current pricing](https://bill.sunservers.net/aff.php?aff=14)
