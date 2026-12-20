# DediOne CMIN2 VPS: Plans From $29.99/Year, What Unicom and Mobile Traffic Really Routes Through, and Who Should Skip It

DediOne's CMIN2 series is four annual KVM plans in Los Angeles, starting at $29.99 USD per year, all with NVMe storage, a 200Mbps port and 1 IPv4 plus 2 IPv6 addresses. DediOne lists the network as China Mobile CMIN2 (AS58807) plus China Unicom CUII (AS10099 / AS9929), and there is no CN2 or CN2 GIA anywhere in the lineup, so China Telecom visitors get a plain direct route.

Two special plans sit on a separate page with unlimited monthly traffic and ports of 5Mbps and 10Mbps. One of them is sold out. Details below, including the part where a third-party test machine's Unicom traffic did not match the official route claim.

> **Quick verdict.** Most people reading this should take the **$29.99 1C/1G/10GB** plan: 500GB of monthly transfer at 200Mbps is enough for a blog, a dev box or a small cross-border tool. If you specifically need unlimited monthly traffic and can live with a **10Mbps port**, the **$39.99 1C/2GB** special is the better fit. The $19.99 special shows **0 Available** and you cannot order it. 👉 [Check the current CMIN2 plan lineup](https://dedione.com/aff.php?aff=786)

## All current DediOne CMIN2 plans

Every plan below is in Los Angeles, uses KVM, bills annually in USD, and includes 1 IPv4 + 2 IPv6. The four standard plans use NVMe; the two specials use SSD, and DediOne does not list the drive model for either.

| Plan | vCPU / RAM / Storage | Traffic / Port | Price (USD, annual) | Order |
| --- | --- | --- | --- | --- |
| LAX.VPS.CMIN2.1C1G10G-Annual | 1 / 1GB / 10GB NVMe | 500GB / 200Mbps | $29.99 | [ Take the $29.99 plan](https://dedione.com/aff.php?aff=786) |
| LAX.VPS.CMIN2.2C2G20G-Annual | 2 / 2GB / 20GB NVMe | 1TB / 200Mbps | $59.99 | [ Take the 2C/2G plan](https://dedione.com/aff.php?aff=786) |
| LAX.VPS.CMIN2.3C3G30G-Annual | 3 / 3GB / 30GB NVMe | 1.5TB / 200Mbps | $89.99 | [ Take the 3C/3G plan](https://dedione.com/aff.php?aff=786) |
| LAX.VPS.CMIN2.4C4G50G-Annual | 4 / 4GB / 50GB NVMe | 2TB / 200Mbps | $119.99 | [ Take the 4C/4G plan](https://dedione.com/aff.php?aff=786) |
| 20260606-LAX.VPS.CMIN2.1C1G10G-Special-19.99 | 1 / 1GB / 10GB SSD | Unlimited / 5Mbps | $19.99 (**0 available**) | [ See whether the $19.99 special is back](https://dedione.com/aff.php?aff=786) |
| 20261204-LAX.VPS.CMIN2.1C2G10G-Special-39.99 | 1 / 2GB / 10GB SSD | Unlimited / 10Mbps | $39.99 | [ Take the $39.99 unlimited special](https://dedione.com/aff.php?aff=786) |

Standard plans quote test IP **188.255.157.1**; the two specials quote **188.255.157.8**.

## The CMIN2 specials trade bandwidth for a traffic cap you cannot hit

The $39.99 special looks like a bargain next to the $59.99 standard plan: 2GB of RAM instead of 1GB, unlimited monthly transfer, and $20 less per year. The catch is the port. At 10Mbps you can move roughly 1.1GB per hour if the link saturates, and a 200Mbps standard plan with a 500GB cap can push the same 500GB in under six hours.

So the specials suit a narrow set of jobs: a low-traffic API endpoint, a monitoring node, a backup target that trickles data, a small bot. Anything a browser touches, or anything serving images and video, will feel the 10Mbps ceiling long before it feels the unlimited allowance. The $19.99 plan is worse on both counts at 5Mbps, and it currently shows 0 available, so treat it as gone rather than as a plan to plan around.

## Other specials on the same page, none of them CMIN2

DediOne's special plans page mixes in Los Angeles International, Los Angeles China Direct and Missouri plans. They appear next to the CMIN2 offers and the naming is similar, so check the plan code before you order. None of these carry the CMIN2 + CUII network.

| Plan | Config | Network / Port | Price (USD, annual) |
| --- | --- | --- | --- |
| 20260520-LAX.VPS.INTL.1C1G20G-Special-12.99 | 1C / 1GB / 20GB SSD | 1TB, 1Gbps dedicated, LA (0 available) | $12.99 |
| 20260520-LAX.VPS.CN.1C1G20G-Special-12.99 | 1C / 1GB / 20GB SSD | 100Mbps unmetered, China Direct (0 available) | $12.99 |
| 20260520-LAX.VPS.CN.2C2G40G-Special-25.99 | 2C / 2GB / 40GB SSD | 200Mbps unmetered, China Direct | $25.99 |
| 20260616-KC.VPS.CN.1C1G30G-Special-12.99 | 1C / 1GB / 30GB NVMe | 100Mbps unmetered, KC (0 available) | $12.99 |
| 20260616-KC.VPS.CN.2C2G50G-Special-25.99 | 2C / 2GB / 50GB NVMe | 200Mbps unmetered, KC | $25.99 |
| 20250927-KC-Special-20.99 | 1C / 2GB / 40GB NVMe | 4TB, 1Gbps dedicated, KC | $20.99 |
| 20250927-KC-Special-40.99 | 2C / 4GB / 80GB NVMe | 8TB, 1Gbps dedicated, KC | $40.99 |

The China Direct plans list AS4134 / AS4837 / AS58453, which is a different network mix from CMIN2 + CUII. If your reason for reading this is the CMIN2 route, ignore this table except as a price reference.

## Routing: what DediOne claims, and what one test box actually did

DediOne's own product page and the English-language coverage that repeats it describe the same layout: China Mobile over CMIN2 (AS58807), China Unicom over CUII (AS10099 / AS9929), and no China Telecom CN2, CN2 GIA or CN2 GT. CMIN2 is a step up from ordinary CMI on congestion handling and international peering, and AS9929 is Unicom's premium international backbone rather than the standard AS169 path.

A Chinese-language review of a 4C/4G/50GB test machine on the same product line reported something different for Unicom:

- **China Telecom:** 163 on the outbound, direct from Los Angeles on the return.
- **China Unicom:** AS4837 on both outbound and return, the ordinary direct path, not AS9929.
- **China Mobile:** CMIN2 on both directions, with the lowest latency of the three.

That is a single machine, and the review also wrote AS58808 where DediOne writes AS58807, so treat it as one observation rather than a product-wide verdict. Both things can be true at once: DediOne may sell AS9929 on some nodes or prefixes and AS4837 on others, and a single traceroute cannot tell you which one you will land on.

What you can do is check before you pay. Run a traceroute or mtr from your own connection to **188.255.157.1** (standard plans) or **188.255.157.8** (specials) and look at the hops after your ISP hands off. If Unicom traffic leaves the country on AS9929, you are getting the premium path. If it leaves on AS4837, you are getting the same direct route the review saw, which is not bad, just not what the spec sheet implies. If the result decides the purchase for you, ask support to confirm the route for the node they will provision. 👉 [Start from the DediOne CMIN2 plan page](https://dedione.com/aff.php?aff=786)

## Performance numbers from the same test machine

The 4C/4G review box reported around 272MB/s average disk throughput on its 50GB drive, 3854MB of RAM visible to the OS with no default swap, and a CPU model the benchmark could not identify at a 1895MHz clock. The reviewer's own summary was that hardware performance is ordinary and just adequate. KVM was confirmed, and native BBR had to be installed manually.

Network results were more interesting. Domestic average latency came in at 169ms, downloads to domestic and international nodes saturated the 200Mbps port, and domestic uploads mostly landed around 160Mbps. Latency to US and European facilities was low with no packet loss; the Middle East and South Asia showed higher latency and some loss. A panel install (BT panel plus a default LNMP stack) consumed 537MB of RAM and 5GB of disk, which is the number to keep in mind if you plan to host a site.

## Who should buy this, and who should not

**Reasonable fits:**

- You are on China Unicom or China Mobile broadband and want a Los Angeles box under $60 a year.
- You want IPv6 in both directions without paying extra; every plan ships 1 IPv4 + 2 IPv6.
- You need a cheap, adequately provisioned box for a blog, a staging environment, or an internal tool, and 500GB of transfer covers it.

**Poor fits:**

- **You are on China Telecom.** No CN2 in any variant is sold here. Buy from a provider whose plan page explicitly lists CN2 GIA for Telecom instead of hoping a direct route performs the same. It does not, particularly in the evening.
- You need real bandwidth on an unlimited plan. Unlimited at 10Mbps is a metered plan with extra steps.
- You expect premium hardware. The third-party test box was described as adequate, not fast.

## How to pick a plan

1. **500GB a month is enough → $29.99.** That covers a WordPress blog with modest traffic, a Git remote, or a dev environment comfortably.
2. **You are installing a control panel → 2C/2G at minimum.** A default LNMP stack already took 537MB of RAM and 5GB of disk on the test box, and that is before your site, database growth and logs. The $59.99 2C/2G/20GB plan leaves headroom; the 3C/3G/30GB at $89.99 is the safer pick if you expect real traffic.
3. **You need unlimited traffic for a small, steady workload → $39.99 special.** Accept the 10Mbps port and keep it to tasks that do not serve pages to people.
4. **Do not buy the 4C/4G unless you have a specific use for it.** The per-dollar jump from $89.99 to $119.99 buys capacity most readers of this page will never touch.

## Two things the plan pages do not say

**Overage handling is unpublished.** DediOne lists the monthly transfer allowance and nothing about what happens when you exceed it. If you expect to run near 500GB, ask support before ordering rather than assuming throttling or overage billing.

**The IP geolocation came back unusual.** The third-party test machine's address was identified as a Serbian native IP belonging to Orion Telekom Tim d.o.o. Beograd, with most databases rating it low-risk and one checker calling it IDC-announced but clean. That is one machine on one occasion. It is not a promise that every DediOne CMIN2 VPS gets a Serbian address, and if the IP range matters to your project, open a ticket and ask before you order.

## FAQ

**Does it support Windows?**
The third-party review says Windows 2012 through 2025 is selectable alongside the usual Linux images. It is not listed on the product page itself.

**How many IPs do I get?**
One IPv4 and two IPv6 on every plan, standard and special.

**How fast is setup?**
DediOne lists instant delivery and automatic provisioning, and the review reports deployment starting right after payment.

**Which payment methods work?**
Per the same review: Alipay, UnionPay, PayPal, USDT and Bitcoin.

**Can I use it from China Telecom?**
You can, but nothing in the network is optimized for Telecom. The route is direct and latency will be higher and less stable at peak than what Unicom or Mobile users see.

## Final selection rules

- Blog, dev box, small tool, 500GB is plenty → **$29.99 1C/1G/10GB**.
- Control panel or a site with growth expectations → **$59.99 2C/2G/20GB**, or **$89.99 3C/3G/30GB** if traffic is real.
- Unlimited traffic for a trickle-data job → **$39.99 1C/2GB special**, 10Mbps understood.
- Telecom broadband at home → buy something else that lists CN2 GIA.

Before you pay, do two things: traceroute **188.255.157.1** from your own connection to see which Unicom path you actually get, and confirm with support how the monthly transfer cap is enforced. 👉 [Order the DediOne CMIN2 plan that fits](https://dedione.com/aff.php?aff=786)
