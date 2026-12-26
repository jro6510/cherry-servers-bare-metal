# Cherry Servers Bare Metal: Plans, Real Prices, Deployment Times and the Terms to Check Before You Order

If you need a whole physical server with root access, 100 TB of monthly traffic and the option to pay by the hour, **Cherry Servers bare metal** is a strong contender. Its best feature is not simply the hardware. It is the combination of fast pre-built provisioning, an API-friendly management model and pricing that can be tested without committing to a year.

The catch is that “unmanaged” means exactly what it says. Cherry Servers maintains the hardware, network connectivity and power; you are responsible for the operating system, software, security and backups. There is also an inconsistency on its own pages about the lowest hourly price, so treat the headline “from” figure as a starting point, not a quote for the configuration you want.

I earn a commission if you buy through my links. I have not run a Cherry Servers server myself, and nothing below is presented as my hands-on test. Hardware figures, prices and terms come from Cherry Servers’ official pages, its public plan API and the independent tests cited below. **[👉 Open Cherry Servers and check the current bare metal offers](https://www.cherryservers.com/?affiliate=0CQVNCGA)** before ordering, especially if you are comparing a fixed-term price with hourly billing.

## Cherry Servers bare metal plans at a glance

These are the three bare metal families shown on the official bare metal page. The prices below are the prices displayed on the plan cards, not an estimate of what a large configuration will cost.

| Plan family | Displayed starting price and billing | Key differences | Where to buy |
| --- | --- | --- | --- |
| **Pre-built Servers** | **From $0.273/hour**. Hourly or fixed-period billing; the card advertises savings of up to 24% on 4th Gen AMD EPYC servers | Average deployment within 12 minutes; up to 128 dedicated cores, 768 GB memory and 4 storage disks; 100 TB free traffic and 100 GB backup storage | [ Compare and order Pre-built bare metal](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| **Custom Servers** | **From $0.273/hour**. Fixed-term billing advertises savings of up to 31% | Deployment in 24–72 hours; change individual hardware components; up to 128 dedicated cores, 2 TB memory, 16 storage disks and a 10 Gbps uplink | [ Configure a Custom bare metal server](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| **Web3 Servers** | **From $0.27/hour**. Annual billing advertises savings of up to 15% | AMD EPYC and Ryzen platforms; positioned for Solana, Ethereum, Polygon, Sui and Aptos; up to 32 cores/64 threads on the card, 1,152 GB DDR5 RAM, 160 TB NVMe storage and a 10 Gbps uplink | [ View Web3-optimized bare metal](https://www.cherryservers.com/?affiliate=0CQVNCGA) |

The Web3 card’s “up to” specifications should not be read as one machine having every maximum simultaneously. The same caution applies to the memory figures elsewhere on the site: the bare metal overview mentions up to 2 TB for custom servers, its benefits copy mentions RAM up to 1 TB, and the unmanaged page gives wider configuration ranges depending on the model. Use the live configurator for the exact maximum supported by your chosen chassis and CPU.

### Concrete configurations and prices from the official API

The three “from” prices above do not tell you what a usable production machine costs. A query to Cherry Servers’ official plan API for the Frankfurt region returned these configurations. Prices are **in euros, excluding tax**, and the monthly figures are the full monthly payments rather than recalculated hourly equivalents.

| Configuration | Hardware | Hourly | Monthly | Longer terms returned by the API |
| --- | --- | ---: | ---: | --- |
| **AMD Ryzen 7700X** | 8 cores/16 threads, 4.5 GHz base and 5.4 GHz maximum listed; 64 GB ECC DDR5; 2 × 1 TB NVMe; 10 Gbps NIC; 100 TB bandwidth | €0.272 | €159 | Quarterly €453.15; semiannual €858.60; annual €1,621.80 |
| **AMD Ryzen 7950X** | 16 cores/32 threads, 4.5 GHz base and 5.7 GHz maximum listed; 128 GB ECC DDR5; 2 × 1 TB NVMe; 10 Gbps NIC; 100 TB bandwidth | €0.341 | €199 | Quarterly €567.15; semiannual €1,074.60; annual €2,029.80 |
| **AMD EPYC 9254P** | 24 cores/48 threads, 2.9 GHz base and 4.15 GHz maximum listed; 192 GB ECC REG DDR5; 2 × 1 TB NVMe; 10 Gbps NIC; 100 TB bandwidth | €0.70 | €409 | Quarterly €1,165.65; semiannual €2,208.60; annual €4,171.80 |

For these three API results, quarterly billing is 5% below twelve monthly payments at the quarterly rate, semiannual billing is 10% below, and annual billing is 15% below. In practical terms, the 7950X drops from €199 per month to €169.15 per month when its annual price is divided by twelve. You still prepay €2,029.80, so that is not the same as merely paying €15% less each month with no commitment.

Those API results are a useful benchmark, not a promise that every region or every stock level has the same price. **[👉 Open Cherry Servers to verify your region and live configuration price](https://www.cherryservers.com/?affiliate=0CQVNCGA)** and compare the order total before paying.

One more pricing discrepancy deserves to be stated plainly. The FAQ on Cherry Servers’ bare metal page says hosting “typically” starts around **$0.09/hour, roughly $60/month**, while the plan cards above start at $0.273/hour and $0.27/hour. Those figures cannot both describe the same prominently displayed entry offer. I would budget using the live plan card or API quote for your exact configuration, not the FAQ’s lower figure. If the checkout does not show a particular price or discount, assume it is not available for that order.

## What you actually get with the hardware

Cherry Servers bare metal is single-tenant physical hardware without a hypervisor between your operating system and the machine. You receive full root access, and the unmanaged-server documentation specifically describes:

- **Processors:** configurations from high-frequency Ryzen to EPYC, with 8 to 128 physical cores advertised on the unmanaged page.
- **Memory:** 64 to 2,304 GB on that page’s summary, while its ordering steps describe selectable RAM from 32 GB to 1,152 GB. Again, the model-specific configurator is the authority.
- **Storage:** the unmanaged summary specifies 2 to 10 disks on RAID 1; pre-built and custom plan cards describe their own broader storage limits. RAID layout and disk model matter, so inspect both rather than shopping only by total terabytes.
- **Network:** 100 TB of monthly bandwidth is included. The bare metal page describes up to 100 TB of free monthly egress, with additional usage costing **from $0.5/TB**, and premium 10 Gbps connectivity. “From” matters on excess-traffic pricing too.
- **Remote access:** IP KVM console access, including BIOS-level access when the network or operating system is down.
- **Custom operating systems:** pre-installed choices include Ubuntu, Debian, AlmaLinux, openSUSE and Windows Server. The bare metal FAQ also lists Windows and VMware ESXi. You can mount a custom x86-64 ISO through IP KVM.
- **Networking features:** public IPv4 addresses, private VLANs, floating IPs for failover and DDoS-protected addresses are available options. Standard network-layer DDoS filtering is included at no extra charge on the unmanaged service, but that should not be confused with unlimited protection against every application-layer attack.
- **Backups:** 100 GB of network-attached backup storage is included, scalable to 2 TB. It supports FTP, SMB, NFS and BorgBackup. On an unmanaged server, using it is your responsibility; hardware replacement does not amount to a data-recovery guarantee.

Optional hardware upgrades include additional RAM, storage and GPUs. Private subnets and other network features can be added as well. API and automation support is unusually complete for a provider whose core product is physical hardware: there is a REST API, `cherryctl` CLI, official Terraform and Ansible integrations, plus Python and Go SDKs.

That toolchain makes the 12-minute pre-built deployment more useful than it first appears. A server you can provision through Terraform, test, and destroy when the job ends fits CI/CD and short-lived compute much better than a machine that must be ordered by ticket and kept for a month.

## The real deployment time and support boundary

For **pre-built servers**, Cherry Servers states an average deployment time of **12 minutes**, including automatic preparation and provisioning. That is an average, not a guarantee for every region, custom OS installation or stock shortage.

For **custom servers**, the stated range is **24 to 72 hours**. If you need a machine today, choose a pre-built configuration in a location where it is shown as available. Do not pay for a custom build merely because its maximum memory looks better on paper.

Support is 24/7 by email, live chat or phone. Cherry Servers advertises an average initial response time of 15 minutes and a personal account manager for each client. On the unmanaged plan, support covers hardware failures, component replacements, connectivity problems and data-center disruptions. It does not cover fixing your application, repairing a broken package configuration or hardening your operating system.

You should be comfortable installing an OS, working through SSH, configuring a firewall, applying security updates and recovering from a failed boot. IP KVM and custom ISO support give you good recovery tools, but they do not replace those skills. A team without a Linux administrator will usually be better served by a managed service, even if that costs more.

If hardware fails, Cherry Servers says it monitors servers continuously and replaces failed components. Your own snapshot, off-server backup and restoration procedure are still necessary. The included 100 GB backup storage is a useful starting point, but storing backups only on infrastructure controlled by the same provider is not a complete disaster-recovery plan.

## Where the servers are, and which locations make sense

Cherry Servers lists seven bare metal locations:

| Location | Facility and connectivity details stated by Cherry Servers | A sensible reason to choose it |
| --- | --- | --- |
| **Šiauliai, Lithuania** | Duomenu Centras; ISO 27001; AMD EPYC and Ryzen; average deployment times as low as 12 minutes | Company home base and a straightforward European option |
| **Amsterdam, Netherlands** | Equinix AM4; ERA-IX and NL-IX connections; sub-15 ms latency across Western Europe is advertised | Serving Western European users with broad exchange connectivity |
| **Frankfurt, Germany** | Equinix FR13; home to DE-CIX; PCI DSS and SOC 2 Type II listed for the facility context | European databases, analytics and applications needing central EU reach |
| **Stockholm, Sweden** | Equinix SK3; ISO 27001/22301/9001 and SOC 2 Type II listed | Scandinavian and Baltic audiences |
| **Chicago, United States** | CoreSite CH2; sub-20 ms reach to major Midwest and East Coast cities is advertised | North American workloads, especially central/eastern US users |
| **Singapore** | Equinix; low-latency reach to Tokyo, Mumbai, Shanghai and Sydney is positioned as a single-location advantage | Serving several APAC markets from one deployment |
| **Tokyo, Japan** | Equinix TY15; single-digit ms latency within Japan and sub-50 ms to Seoul and Taipei are advertised | Japan-focused workloads, fintech and crypto infrastructure |

Certifications and compliance statements can refer to facilities, service scope and company controls differently. If PCI DSS, SOC 2 or ISO compliance is part of your procurement requirement, confirm that the certificate and scope cover your exact service before making a compliance claim to your own customers.

Cherry Servers also describes a 100 G+ redundant backbone, direct internet-exchange peering and 10 Gbps uplinks. Its DoubleZero network option in EU locations is specifically aimed at Solana validators and runs parallel to the public internet. That is relevant to validator operators; an ordinary web application should not pay a premium for a networking feature designed around a specialized blockchain workload.

## Performance evidence that is more useful than a generic benchmark score

An independent bare-metal benchmark published by **unimeter.io** is particularly informative because it tests a multi-node workload over a private VLAN rather than running a single synthetic CPU score.

The setup used three Cherry Servers machines in **US-Chicago**, billed hourly. Each node had a Ryzen 7 7700X, 64 GB DDR5 and two Micron 7450 enterprise NVMe drives. They ran Ubuntu 22.04 with kernel 6.8. Private VLAN round-trip time between nodes was approximately **64 µs**.

For the project’s event-streaming workload, measured results were:

- Asynchronous delivery with batches of 500 reached approximately **4.01 million events per second**. In that mode, the server responds before the data is fsynced to disk.
- Synchronous delivery with batches of 500 reached **1.70 million events per second**, waiting for WAL fsync and replication acknowledgement.
- For one durable synchronous write at batch size 1, measured round-trip latency was **171 µs at p50**, **198 µs at p90**, **224 µs at p99** and **250 µs at p99.9**.

Throughput reached roughly 4.0 million events per second at eight concurrent workers and did not materially improve with 16 or 64 workers. The project attributes this to its single-threaded event loop per node and notes that throughput scales with nodes rather than simply adding CPU cores.

This is good evidence of predictable private networking and capable NVMe-backed performance in that specific test. It is not a promise that your database, game server or validator will hit those numbers. Your software architecture, disk synchronization settings and workload pattern can change results by orders of magnitude.

For high-frequency trading, Cherry Servers also advertises dedicated NVMe, 10 Gbps uplinks and no artificial throttling. Those specifications are relevant, but latency-sensitive buyers should test from their target location and measure their own end-to-end path. A 10 Gbps port says nothing by itself about exchange proximity or jitter.

## Bare metal, VPS or custom: how to choose without overspending

Choose **pre-built bare metal** when you want a known configuration quickly, need to experiment with hourly billing, or expect to destroy and recreate machines. It is the best fit for CI/CD runners, load tests, short-lived compute clusters and anyone comparing several hardware profiles.

Choose **custom bare metal** when the exact combination of CPU, memory, disk count, RAID or GPU matters more than deployment speed. Paying for 24–72-hour provisioning can be worthwhile for a long-lived database or validator, but it is unnecessary if a pre-built machine already meets your requirements.

Choose **Web3** for the blockchain-specific platform and networking fit, not merely because it has the lowest displayed starting rate. At $0.27/hour versus $0.273/hour, the headline difference is only $0.003 per hour, or about $2.16 over a 30-day month of continuous hourly billing. Hardware suitability and the actual checkout price matter far more than that difference.

You probably do **not** need bare metal for a small website, an early-stage SaaS with modest traffic or a workload that fits comfortably on a VPS. You will pay for the entire physical machine and take on more administration. Bare metal becomes compelling when sustained CPU performance, memory capacity, storage IOPS, physical isolation or predictable bandwidth usage justifies it.

The 100 TB traffic allowance is a major part of that calculation for streaming, content distribution and game servers. Cherry Servers contrasts it with hyperscaler egress pricing of $0.08–$0.12 per GB in its own use-case copy. Even if your actual cloud traffic bill is structured differently, the direction of the comparison is sound: heavy egress can cost more than the compute. Still, verify how your chosen plan meters traffic and what excess bandwidth costs in your region.

## Billing, renewals and refunds: read this before choosing a discount

Hourly billing is the least risky way to evaluate Cherry Servers. It lets you test network performance, disk behavior and deployment automation before making a fixed-term commitment.

Fixed-period billing can reduce the price, but the discount comes with conditions that are easy to miss. A third-party review that directly checked Cherry Servers’ terms of service and payment documentation on **10 and 15 November 2026** found an unresolved contradiction:

- Clause 17.3 of the terms of service said an order renews for the same term unless notice is given.
- Payment documentation read five days earlier described fixed-term services as not renewing automatically by default.

Those two statements cannot both be relied on as the same rule. Before prepaying, ask support in writing whether your particular order auto-renews, what notice deadline applies, and save the answer with a screenshot of the checkout terms.

The same terms review reported these financial conditions:

- A customer requesting a refund within **15 days of placing the order** may be eligible if they have not breached the terms.
- Refunds are stated to be issued within seven days in the fiat currency paid.
- Setup fees, non-standard servers or components ordered on special request, and third-party licences are excluded from that refund.
- The remainder of a prepaid fixed term is not refundable after that period.
- Cancelling a fixed-period subscription can remove its discount, making the full undiscounted fee for the period due.
- Ending the agreement requires at least **30 days’ notice before the end of the payment period**.

This is not a reason to avoid fixed terms. It is a reason to buy one only after the machine has already passed an hourly trial and you understand the renewal and cancellation mechanics. For a custom configuration, non-standard components may also reduce your refund protection, which makes testing a close pre-built model first especially sensible.

Payment options are broad: Cherry Servers lists more than 20 methods, including credit cards, PayPal and cryptocurrency. Its crypto option includes Bitcoin, Ethereum and USDC, and the unmanaged page says CoinGate supports more than 20 cryptocurrencies. The bare metal page also mentions prepaid balance top-ups, manual or automatic payments, hourly and fixed-term billing, and spot billing on specific plans. Do not assume spot pricing or every payment method is available for every server family.

## My buying recommendation

For most first-time buyers, the sensible path is straightforward:

1. **Pick the closest location with real users or network endpoints nearby**, not simply the cheapest region.
2. **Start with a pre-built configuration** whose CPU, RAM and storage are already sufficient. Expect about 12 minutes on average, but do not build a customer deadline around that average.
3. **Pay hourly during a meaningful test.** Run your own storage, network and application benchmarks. Measure p99 latency and sustained throughput, not just peak transfer speed.
4. **Test recovery.** Confirm that you can reach IP KVM, mount an ISO and restore your backups. Do this before you need it at 3 a.m.
5. **Check the bandwidth and backup totals** against your real workload. A server with cheap compute can still be the wrong purchase if excess egress or a second storage system dominates the bill.
6. **Move to a fixed term only after the hourly test passes.** Confirm renewal terms in writing and work backward from the payment-period end when setting your cancellation reminder.

For a compact general-purpose server, the API’s Ryzen 7700X configuration is a useful reference point: 8 cores, 64 GB DDR5, two 1 TB NVMe drives, a 10 Gbps NIC and 100 TB bandwidth for €159 monthly or €0.272 hourly in the returned Frankfurt results. If you need more memory or cores for parallel work, the 16-core Ryzen 7950X with 128 GB at €199 monthly is only €40 more per month on that quote. The EPYC 9254P’s jump to €409 monthly makes sense primarily when its ECC registered memory platform, 24 cores and 192 GB capacity are genuinely needed.

Those are reference configurations, not universal best buys. A single-thread-sensitive application may prefer the Ryzen’s higher clock speeds; a virtualization host running many guests may value the EPYC’s core and memory headroom. If you do not know which bottleneck you have, that is another argument for hourly testing.

**[👉 Go to Cherry Servers to compare live bare metal stock and start with an hourly plan](https://www.cherryservers.com/?affiliate=0CQVNCGA)**

The short verdict is that Cherry Servers bare metal is well suited to developers and infrastructure teams who value root access, automation, generous traffic allowances and fast physical-machine provisioning. It is a weaker fit for buyers who want someone else to administer Linux or who need a simple, unconditional prepaid refund. Buy hourly first, verify the live price rather than trusting the “from” figure, and do not treat a fixed-term discount as free money until the renewal terms are clear.
