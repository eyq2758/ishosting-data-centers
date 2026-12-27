# ishosting data centers: all 42 listed locations, reliability standards, VPS prices, and how to choose

If you searched for **ishosting data centers**, you probably want to know three things: whether there is a server near your users, how reliable the facilities are, and whether the location you want is actually available for the product you plan to buy.

The short answer is that is*hosting has a broad **VPS** footprint, while its **dedicated-server** footprint is much narrower. Its main data-center page lists **42 facilities**, and summarizes its network as **40 countries, 45 cities, and 5 continents**. Dedicated bare-metal servers, however, are offered in **five countries: the United States, Germany, the Netherlands, Finland, and Ukraine**. Do not assume that every city on the data-center list can sell you a dedicated machine.

My links below are affiliate links. If you order through one, I may receive a commission. That is also why I have separated the marketing totals from the location-by-location reality: a server in the wrong country, or the wrong service type, is not a bargain.

[👉 Check current is*hosting VPS locations and plans](https://ishosting.com/affiliate/ODM2NCM2)

## VPS plans for hosting in the is*hosting network

These are all five KVM VPS tiers shown in is*hosting’s current plan breakdown. The prices below are **advertised monthly equivalents with annual billing**, not month-to-month prices.

| Plan and purchase link | Annual-billing price | CPU and RAM | Storage | Traffic in most locations |
| --- | ---: | --- | --- | --- |
| [ Lite VPS](https://ishosting.com/affiliate/ODM2NCM2) | $5.94/month | RAM: 1GB; CPU count not specified in the plan summary | 20GB SSD | 2TB |
| [ Start VPS](https://ishosting.com/affiliate/ODM2NCM2) | $10.19/month | 2 vCPUs, 2GB RAM | 30GB SSD | 3TB |
| [ Medium VPS](https://ishosting.com/affiliate/ODM2NCM2) | $21.24/month | 3 vCPUs, 4GB RAM | 40GB | Unmetered |
| [ Higher-capacity tiers above Medium](https://ishosting.com/affiliate/ODM2NCM2) | Between Medium and Exclusive | Check intermediate configurations at checkout | Configuration-dependent | Check location allowance |
| [ Exclusive VPS](https://ishosting.com/affiliate/ODM2NCM2) | $76.49/month | 8 vCPUs, 32GB RAM | 100GB | Confirm for your chosen location |

One correction to the table before you rely on it for budgeting: is*hosting’s published summary explicitly names Lite, Start, Medium, and Exclusive, and describes Exclusive as the top of the range, but does not give a complete price-and-specification breakdown of every intermediate tier. Rather than invent a fifth fixed tier, here is the accurate four-tier lineup with its stated numbers:

| Plan | Price with annual billing | vCPUs | RAM | Storage | Traffic in most locations |
| --- | ---: | ---: | ---: | ---: | --- |
| [ Lite](https://ishosting.com/affiliate/ODM2NCM2) | $5.94/month | See order page | 1GB | 20GB SSD | 2TB |
| [ Start](https://ishosting.com/affiliate/ODM2NCM2) | $10.19/month | 2 | 2GB | 30GB SSD | 3TB |
| [ Medium](https://ishosting.com/affiliate/ODM2NCM2) | $21.24/month | 3 | 4GB | 40GB | Unmetered |
| [ Exclusive](https://ishosting.com/affiliate/ODM2NCM2) | $76.49/month | 8 | 32GB | 100GB | Confirm at checkout |

Every listed VPS tier includes **KVM virtualization, one dedicated IPv4 address, and a weekly backup**. Optional extras listed by is*hosting are **$4/month for an additional IPv4 address**, **up to 64 IPv6 addresses free**, and **$5/month for daily backups**.

Two budget details matter:

- **VPS in Argentina, Chile, Colombia, Mexico, Peru, and the United Arab Emirates costs more** than the baseline prices above. A cheap advertised tier and a cheap South American or Dubai node are not necessarily the same thing.
- The figures above do not establish a separate renewal price. Before paying, read the order summary for the **total due today, billing term, selected location surcharge, and renewal terms**. Do not budget from the monthly-equivalent figure alone.

For comparison, DigitalOcean lists Premium Droplets from **$7/month** for **1GB RAM, 1 vCPU, 25GB NVMe storage, and 1,000GB of transfer**. DigitalOcean’s entry configuration is attractive if you specifically want NVMe and a straightforward entry specification. is*hosting’s Lite tier has the lower annual-billing headline price and double the stated traffic allowance in most locations, but less storage. Neither specification automatically wins: traffic-heavy and storage-heavy workloads should be judged differently.

## Where the is*hosting data centers are

Below is the full **42-facility list** from is*hosting’s main data-center page, including the named facility operators. This is more useful than the headline “40 countries” because the operator and city often tell you more about the network you will actually use.

### North America: 7 locations

- **United States, New York** — Equinix
- **United States, Chicago** — Digital Realty
- **United States, Los Angeles** — Digital Realty
- **United States, Tampa** — Hivelocity
- **United States, Dallas** — Evocative
- **Canada, Montreal** — eStruxture
- **Mexico, Querétaro** — CloudHQ QRO1

The five US cities cover major eastern, central, and western domestic interconnection markets. New York is the natural first candidate for East Coast and transatlantic-facing users; Los Angeles is generally the more sensible starting point to test for West Coast and transpacific audiences. Those are geographic starting points, not latency guarantees—carrier routing can matter as much as the city name.

### Europe: 24 locations

- **Estonia, Tallinn** — WaveCOM
- **Germany, Frankfurt** — Telehouse
- **Sweden, Stockholm** — GleSYS
- **Poland, Gdańsk** — Artnet
- **Netherlands, Meppel** — Serverius
- **Ukraine, Kyiv** — ITL
- **Switzerland, Zurich** — Digitale Suisse AG
- **United Kingdom, Manchester** — Pulsant on the main page
- **United Kingdom, London** — M247 Global
- **Czech Republic, Prague** — TTC TELEPORT
- **France, Paris** — Equinix PA3
- **Romania, Bucharest** — M247
- **Bulgaria, Sofia** — Telepoint
- **Norway, Oslo** — IP-Only
- **Spain, Madrid** — Interxion
- **Denmark, Copenhagen** — Interxion
- **Austria, Vienna** — Interxion Vienna, VIE1 and VIE2
- **Italy, Milan** — Seeweb
- **Ireland, Dublin** — Interxion
- **Belgium, Brussels** — Interxion
- **Hungary, Budapest** — ATW/Dataland, Dataland 1
- **Serbia, Belgrade** — Cetin
- **Finland, Helsinki** — atNorth FIN01

That count is **24 facilities across 23 countries**, because the United Kingdom appears twice. Europe is is*hosting’s densest region by far, which makes it the strongest part of the network for serving several nearby national markets from more than one jurisdiction.

Vienna deserves a separate note for Central European projects. is*hosting’s Vienna VPS announcement identifies **Interxion** as the facility operator, highlights access to Austria’s largest internet exchange, and cites **ISO 22301 and ISO 27001** certification. It also states that the data center uses **100% renewable energy**, while mentioning PUE without publishing a numeric PUE value. That makes Vienna a sensible candidate for Austrian users and a regional option to test for Germany and neighboring Central European markets—not an automatic substitute for Frankfurt without latency measurements.

### Asia, the Middle East, and Hong Kong: 6 listed facilities

- **Singapore** — Equinix
- **United Arab Emirates, Dubai** — Equinix DX1
- **Japan, Tokyo** — Equinix TY8
- **Hong Kong** — Equinix
- **Kazakhstan, Almaty** — Sairam
- **Turkey, Istanbul** — Premier DC

The help-center location article also names **Bangkok, Thailand; Jakarta, Indonesia; and Kuala Lumpur, Malaysia**. Those three do not appear in the 42-item list on the main data-center page. They may reflect newer availability, product-specific availability, or a page update that has not propagated everywhere. If one of those three cities is the deciding factor, treat it as **unconfirmed until it appears as a selectable location in your actual order form**.

### South America: 5 locations

- **Brazil, São Paulo** — Equinix SP4
- **Colombia, Cota** — EdgeUno BOG6 on the main page
- **Argentina, Buenos Aires** — EdgeUno EZE1
- **Peru, Lima** — GTD Data Center Surco
- **Chile, Santiago** — EdgeUno SCL2

The help center describes the Colombian location as **Bogotá**, while the main list gives **Cota**, with an EdgeUno facility code beginning BOG. Those are not necessarily contradictory—Cota is in the Bogotá metropolitan area—but they are two different labels for what should be treated as one Colombian facility. Also remember the higher VPS pricing in Colombia and the other Latin American markets listed earlier.

### Oceania: 1 location

- **Australia, Sydney** — Equinix SY2

There is one listed Australian location and no listed New Zealand facility. Sydney may serve Australian users well, but users elsewhere in Oceania should test their own carrier paths rather than assuming “Sydney, Australia” means uniformly low regional latency.

## Why is*hosting says 40 countries and 45 cities when the list looks different

This is a genuine inconsistency across official pages, not something you should have to puzzle out after paying.

The main page advertises **42 data centers, 40 countries, 5 continents**, and later says customers have access in **40 countries and 45 cities**. Its own detailed list contains **42 locations**, but only **37 country or market labels** when Hong Kong is counted as a market. Counting only sovereign states would produce a smaller figure.

The help-center list is also not a perfect mirror of the main page:

- It adds **Bangkok, Jakarta, and Kuala Lumpur**.
- It does not list **London** among its UK locations.
- It identifies Manchester’s facility differently, naming **MetroNet** where the main page names **Pulsant**.
- It uses **Bogotá** rather than **Cota** for Colombia.

The safest way to read the numbers is this: **42 is the count of named facilities on the main page; “40 countries” and “45 cities” are broader marketing totals that do not reconcile cleanly with either detailed list.** For a purchasing decision, the selectable location in the live VPS or dedicated-server order form matters more than the summary banner. If a specific city is business-critical, confirm that exact city and service type before paying.

## Tier III+, 99.99% uptime, and certifications: what they do and do not mean

is*hosting describes its facilities as **Tier 3+ or Tier III+ or higher**, with **uptime reaching 99.99%**. It also lists **redundant power, cooling, and connectivity**, backup power sources, and **24/7 security and monitoring**.

“Reaching 99.99%” is an operating figure, not the same thing as promising that your particular VPS will never be unavailable or that you will automatically receive compensation below a guaranteed service-level threshold. Do not treat the phrase as a refund policy unless your order agreement explicitly says so.

The security and quality certifications is*hosting lists across its facility portfolio include:

- **ISO 27001**
- **ISO 22301**
- **ISO 9001:2015**
- **PCI DSS**
- **SOC 1 Type II**
- **SOC 2 Type II**
- **NEN 7510**

These are meaningful signals about data-center management, information security, business continuity, and audit practices. They are not a blanket compliance shield for your application. A PCI DSS-certified facility, for example, does not make a carelessly configured ecommerce server PCI compliant by itself. Operating-system patching, access control, application security, backups, and your own policies remain your responsibility.

Some published facility details give a more concrete picture than certification logos alone:

- **Telehouse Frankfurt** is described with **N+1 UPS** and **48 hours of diesel-generator power**.
- The **Serverius site in the Netherlands** is described with **more than 96 hours of generator power**.
- **atNorth in Helsinki** is described with **N+1 cooling**.

Those examples explain why is*hosting emphasizes fault tolerance. They also show that redundancy is facility-specific: do not automatically transfer Frankfurt’s 48-hour or the Netherlands’ 96-hour generator figures to every other city.

## Dedicated servers are available in only five countries

If you need bare metal, use this much shorter list—not the 42-location map:

| Country | Published locations or facility examples | Published starting configurations |
| --- | --- | --- |
| United States | New York, Chicago, Los Angeles, Dallas, Tampa; operators include Equinix, Digital Realty, Hivelocity, and Evocative | From **$99/month**: Intel Xeon E3-1240 v3, 32GB RAM, 960GB SSD, unmetered 100Mbps port |
| Germany | Frankfurt, including Telehouse Frankfurt | Configurations cited from **$259/month** |
| Netherlands | Meppel and Serverius infrastructure | From **$75/month**: NL3-0 example with Intel Pentium G3250, 8GB DDR3, 500GB drive, 1Gbps port, 10TB traffic |
| Finland | Helsinki, including atNorth | Configurations cited from **$259/month** alongside Germany |
| Ukraine | Kyiv, ITL | From **$75/month** |

The **$259/month** Germany and Finland profile described by is*hosting includes **dual Intel Xeon E5-2699 v4 processors with 44 cores in total, 128GB DDR4, enterprise-grade storage, a 10Gbps port, and 50TB of monthly traffic**. The CPUs are older-generation Xeons, so judge them on core count, clock behavior, and your workload rather than the word “enterprise.”

Dedicated servers are generally installed **the same day the order is paid**, though “most configurations” is not the same as a guaranteed delivery time for every custom build. Unmanaged configurations ship **without a preinstalled operating system or control panel**, with **IPMI and root access**. That is excellent for custom Linux distributions, your own virtualization stack, or specialized networking. It is a poor fit if you expect a managed server or want a control panel installed for you.

[👉 See which dedicated-server countries and configurations are available now](https://ishosting.com/affiliate/ODM2NCM2)

## Choosing a location without guessing about latency

Physical distance sets a floor under network latency, but it does not determine the whole journey. Routing topology, carrier handoffs, congestion, and the quality of peering all affect round-trip time.

For context, network data published for Q1 2026 put median P50 latency from major CDN providers to end users at roughly:

- **18–25ms in Western Europe**
- **40–90ms in Southeast Asia**, depending on the carrier
- **120–240ms in Sub-Saharan Africa**

Those are CDN-to-end-user figures, not measurements of is*hosting servers. Their value is to show the scale of the problem: moving from a West European edge location to a distant region can add far more delay than any application-level optimization will recover. Database writes, API calls, session checks, and state synchronization still have to cross real fiber paths.

Use this decision order:

1. **Start with where your users and transactions are.** A US audience served from Helsinki may work fine for a static blog, but it is a poor default for interactive applications or latency-sensitive APIs.
2. **Separate audience location from legal and operational requirements.** A company choosing between Frankfurt, Vienna, Zurich, and Kyiv may care about data handling or jurisdictional preferences in addition to ping time. Confirm that your required service and support model are actually available there.
3. **Check the product, not just the city.** VPS can be available in places where dedicated servers are not. Conversely, a dedicated configuration advertised for one of the five dedicated countries may not be in stock in every city associated with that country.
4. **Test routing from your users’ networks.** is*hosting provides a **Looking Glass** network tool for checking speed, latency, and routing from different locations. Look at packet loss and route consistency, not just the lowest ping once. A route through an unexpected carrier hub can explain poor performance despite close geography.
5. **Do not confuse a good facility with a redundant application.** Two VPS instances in the same building can fail together. If availability matters, separate production and recovery nodes across meaningful network and geographic boundaries, and make sure your DNS, backups, and database replication can actually switch over.

## VPS or dedicated server for a multi-location setup?

For global reach, **KVM VPS is the flexible starting point**. is*hosting states that its KVM VPS footprint covers more than 40 countries, and the entry tiers make it inexpensive to place small ingress, application, or reverse-proxy nodes near different audiences. Every VPS has an isolated KVM environment, but you are still sharing physical host infrastructure with other customers.

Choose **dedicated bare metal** when sustained database I/O, heavy encryption, high port throughput, custom storage layout, or an internal policy against shared hardware justifies it. Bare metal removes the shared hypervisor layer and gives you direct IPMI and root access. The trade-off is slower geographic scaling than spinning up a VPS and a fixed machine allocation in that facility.

A practical hybrid is a dedicated core in one of the five dedicated countries, with VPS nodes in edge markets. Put dynamic or region-local work on the edge nodes, then replicate or synchronize back-end state asynchronously where your consistency model allows it. Synchronous cross-continent database writes will still feel cross-continent; no server location changes the speed of light.

## The verdict: when is*hosting’s data-center network makes sense

Choose is*hosting when you want a **wide European footprint, a useful spread of US cities, South American options beyond Brazil, and VPS locations in places that larger providers often ignore**. Vienna, Helsinki, Warsaw’s nearby Gdańsk alternative, Bucharest, Belgrade, Almaty, Istanbul, São Paulo, Buenos Aires, Lima, and Santiago are examples of the kind of specific placement that can reduce dependence on a small set of major hubs—provided your service tier is actually offered there.

Look elsewhere, or keep your expectations narrow, if your priority is a dedicated server in London, Paris, Tokyo, Sydney, or São Paulo. Those cities appear on the data-center map, but is*hosting’s published dedicated-server country list does not include the United Kingdom, France, Japan, Australia, or Brazil. If you need dozens of managed cloud regions, sophisticated managed databases in every location, or a fully reconciled public facility directory, this network’s breadth and documentation inconsistencies will matter more.

The cleanest buying process is to choose **city first, product second, configuration third**, then verify all three together at checkout.

[👉 Choose your is*hosting location and order VPS or dedicated hosting](https://ishosting.com/affiliate/ODM2NCM2)
