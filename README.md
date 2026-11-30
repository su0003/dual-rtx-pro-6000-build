# Two RTX PRO 6000 GPUs in an Autonomous Computer 2 Case: My Build for Local AI Inference

<table>
  <tr>
    <td rowspan="9" width="36%" align="center" valign="middle">
      <a href="images/07-finished-build.jpg">
        <img src="images/07-finished-build.jpg" width="400" alt="Completed Autonomous Computer 2 workstation">
      </a>
    </td>
    <th align="left">Component</th>
    <th align="left">Installed in this build</th>
  </tr>
  <tr>
    <td>Case</td>
    <td>Autonomous Computer 2 DIY kit: Case and PCIe 5.0 risers</td>
  </tr>
  <tr>
    <td>GPUs</td>
    <td>2 × RTX PRO 6000 Workstation Edition, 96 GB each, 600 W per card, +6000 memory offset, PCIe 5.0 ×8/×8</td>
  </tr>
  <tr>
    <td>CPU and board</td>
    <td>AMD Ryzen 9 9950X3D2<br>ASUS ProArt X870E-CREATOR WIFI</td>
  </tr>
  <tr>
    <td>System memory</td>
    <td>192 GB DDR5 (4 × 48 GB UDIMMs), running at 6000 MT/s with EXPO I enabled</td>
  </tr>
  <tr>
    <td>CPU cooling</td>
    <td>Noctua NL-LC1-24 240 mm AIO with the NL-ACF1 auxiliary fan</td>
  </tr>
  <tr>
    <td>Fans and filters</td>
    <td>11 × Noctua NF-A12x25 G2 PWM chromax.black<br>Eight mounting brackets and five intake filters</td>
  </tr>
  <tr>
    <td>Power supply</td>
    <td>Seasonic PRIME TX-1600 Noctua Edition</td>
  </tr>
  <tr>
    <td>Storage</td>
    <td>Samsung 9100 PRO 8 TB and 990 PRO 4 TB NVMe SSDs<br>Seagate IronWolf Pro 28 TB SATA HDD</td>
  </tr>
</table>

From the outside, the perforated panels are about the only clue to what’s inside. That was the point of keeping an enclosure: the cards are protected, neither needs a water block for running them at their full 600 Watts, and I can put the workstation in the room where I use it. 



## AI model performance measured on this build

As of November 2026, I’m running [DeepSeek-V4.1-Flash-1017](https://github.com/AzallazA/RTX-PRO-6000-TP3-Inference-Recipes/blob/main/DeepSeek-V4.1-Flash%20Hyperflare-tp2-exl3-20261124/README.md) on NVIDIA Hyperflare, with EXL3 3-bit experts split across both GPUs and the Engram tables in system RAM.

| Context (tokens) | Prefill (input tok/s) | Decode: 1 request (tok/s) | Decode: 8 requests combined (tok/s) |
| ---: | ---: | ---: | ---: |
| 0 | N/A | 251.2 | 856.5 |
| 32K | 11,278 | 239.8 | 903.4 |
| 64K | 11,471 | 241.1 | 872.5 |
| 128K | 12,184 | 241.2 | 872.9 |

*I benchmarked the WARMIND export on Ubuntu 26.04 using Local Inference Lab’s `lil-bench` 1.7.1, with WARMIND steering turned off.*



## Inside look and build modifications

<table>
<tr><th width="50%">Motherboard side</th><th width="50%">GPU side</th></tr>
<tr>
<td width="50%" valign="top"><a href="images/06-open-case.jpg"><img src="images/06-open-case.jpg" width="475" alt="Completed build with the motherboard-side panel removed."></a></td>
<td width="50%" valign="top"><a href="images/04-gpu-installation.jpg"><img src="images/04-gpu-installation.jpg" width="475" alt="Both GPUs installed, with the front card in its reoriented support."></a></td>
</tr>
</table>

I started with the [Autonomous Computer 2 DIY kit](https://www.autonomous.ai/computer-2?p=1) sold by Autonomous.ai, which differs slightly from their published [open-source design](https://github.com/autonomous-ai/Personal-AI-Computer/tree/main/2x-6000). Here’s what I changed:

- The front GPU is flipped for improved GPU temperature control,
- I reversed the top GPU case fans from exhaust to intake,
- there are 6 additional GPU case fans (3 intake and 3 exhaust),
- the CPU is water-cooled, using a custom 3d-printed radiator mount, for improved noise levels (instead of air-cooled with a 2U heatsink with a max. height of 75mm),
- there is an additional custom 3d-printed HDD Enclosure for adding a high capacity (28TB) disk, and
- I chose a consumer-grade CPU, motherboard, and RAM to keep the cost down.

<table align="center" width="100%">
<tr><th width="25%">Airflow and case modifications</th><th width="25%">Fan panels</th><th width="25%">Installed radiator mount</th><th width="25%">Radiator mount parts</th></tr>
<tr>
<td width="25%" align="center" valign="top"><a href="images/03-case-modifications.jpg"><img src="images/03-case-modifications.jpg" width="100%" alt="Airflow arrows and numbered case modifications."></a></td>
<td width="25%" align="center" valign="top"><a href="images/02-fan-panels.jpg"><img src="images/02-fan-panels.jpg" width="100%" alt="Front exhaust panel and filtered GPU-side intake panel."></a></td>
<td width="25%" align="center" valign="top"><a href="images/05-installed-hanger.jpg"><img src="images/05-installed-hanger.jpg" width="100%" alt="3D-printed radiator mount installed in the case."></a></td>
<td width="25%" align="center" valign="top"><a href="images/01-radiator-mount.jpg"><img src="images/01-radiator-mount.jpg" width="100%" alt="Printed hangers and crossbar, loose and assembled."></a></td>
</tr>
</table>

**The biggest improvement came from flipping the front GPU.** Originally, both cards exhausted air toward the rear of the case. Even with the separator installed, exhaust from the front card left the rear card running up to 10 °C hotter. Since the flip, the two run at nearly the same temperature. To mount the flipped GPU, I used two existing threaded holes near the bottom front of the case’s middle plate.

The six additional fans bring in more cool air and help remove hot air from the front GPU. I used fan mounting brackets similar to [these](https://www.amazon.com/Computer-Mounting-Bracket-Support-Positioning/dp/B0HQWJQ9R2/) to create two clusters of three fans, reducing the number of cable ties needed to secure them to the side panels. I also added dust filters similar to [these](https://www.amazon.com/Filters-Magnetic-Washable-Durable-Tool-Free/dp/B0H2YHPM51/) to the top and side intake fans to reduce the amount of dust reaching the GPUs (and an [air purifier](https://www.iqair.com/products/air-purifiers/healthpro-plus?Model=XE) in my office helps keep dust levels even further down).

The consumer-grade AM5 motherboard lets me use this [CPU liquid cooler](https://www.noctua.at/en/products/nl-lc1-24), which is barely audible in quiet mode with its fans in a push configuration. The cooler is secured to the top of the case using this [custom 3-d printed mount](./models/).

Unfortunately, I can’t share my modified 3D-printed HDD mount because the original model’s license does not allow sharing adaptations. However, you can find the original modular 3.5-inch drive enclosure [here](https://makerworld.com/en/models/1688057-modular-stackable-3-5-hd-enclosure#profileId-1789060). I modified its bottom section to fit snugly into the slot at the base of the case and to be able to secure it with a screw.

I used this [filament](https://shop.polymaker.com/products/polymaker-ht-pla-gf?variant=44469752692793) for all 3d-printed parts for added strength and heat resistance.



## Noise and temperature levels

Subjectively, the computer feels quiet during typical inference workloads, and the noise remains tolerable for me even when both GPUs run at their full 600 W each. It is audible though and as noise tolerance is individual, I will share my noise measurements further below.

I used [CoolerControl](https://docs.coolercontrol.org/) to adjust the GPU case fan speeds based on the temperature of the hotter RTX card. See the fan curve settings below. At 1,000–1,200 W combined GPU power, the cards averaged 79.7 °C and the meter averaged 46.7 dB at 1.5 m. The highest sampled readings were 84 °C and 50.2 dB. These highest readings were recorded during deliberately extreme workloads. 

<div><a href="images/measurement-setup.png"><img src="images/measurement-setup.png" width="100%" alt="Synchronized view of the CoolerControl fan curve, both GPUs’ power and temperature readings, and the sound meter at 1.5 metres."></a></div>

I sampled combined GPU power, mean GPU temperature, and sound at 1.5 m (the actual distance to my desk chair) every five seconds (while excluding sound readings during meter restarts, handling, or unclear displays) during an 11-minute test.

![Two scatter plots against combined GPU power: mean GPU temperature above and sound level at 1.5 metres below. Diamonds mark averages in 200 W bands.](images/temperature-and-noise.png)



## Thank you ❤️

- **[Autonomous.ai](https://www.autonomous.ai/computer)** for this amazing case, and especially **Dee**, for your support and guidance every step of the way.
- **[The Local Inference Lab community](https://discord.com/channels/1466898002793857221/)** for sharing lessons from your own builds, pushing the boundaries of local AI, and making that knowledge available to everyone.



## Disclosure

I have no affiliations with any of the products or services mentioned above. I bought all parts myself, received no payment, and none of the links above are affiliate links. I am posting this only to share my results and what worked for me.

