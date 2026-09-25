# User Experience & Network Operation

The URT Redux network is designed to be a "set-and-forget" power grid. In ideal cases, problems should be solved by launching more infrastructure, not extra micromanagement.

---

## Basic 1-to-1 Linking
Establishing a direct power link is straightforward:
1. Launch a vessel with a part that has a `URT_Transmitter` module and a vessel with a part containing a `URT_Receiver` module.
2. Activate both modules in the Part Action Window (PAW).
3. Set the transmitter's **Max Transmission Power** limit.
4. Set the receiver's **Requested Power** amount.
5. If the parts are wavelength-compatible, share a `resourceTypeTag`, and are within operational range (accounting for divergence and occlusion), they will **automatically link**.

---

## Many-to-Many: The Global Solver
For complex networks with *n* receivers and *m* transmitters, manually managing links slowly becomes impossible. URT Redux solves this using a global optimization loop:

* Every **20 seconds**, the mod's global solver evaluates the entire power network.
* It calculates all possible valid links across the solar system, factoring in distance, divergence, atmospheric attenuation, and occlusion.
* The solver then selects the combination of links that results in the **minimum wasted power** (maximizing network efficiency).
* Links are automatically established and broken based on this optimization pass.
* As part of this pass, some vessels that could have been satisfied will not be, due to a strict limit of one transmitter powering one, and only one receiver, and always picking the choice leading to the minimum energy loss. This can lead to a case as follows:
  * A transmitter, $A_t$ can transmit up to 10000 EC/s.
  * A transmitter, $B_t$ can transmit up to 100 EC/s.
  * Two receivers, $A_r$ and $B_r$, also exist, asking for 10 and 500 EC/s respectively.
  * Link efficiency follows this order:
    1. $A_t \to A_r$, at 99% efficiency.
    2. $A_t \to B_r$, at 50% efficiency.
    3. $A_t \to B_r$, at 45% efficiency.
    4. $B_t \to B_r$, at 40% efficiency.
  * The mod would then follow this logic:
    1. $A_t \to A_r$ is the most efficient link available, and is thus picked first. $\frac{10}{0.99} \approx 10.101$, so $A_t$ drains $10.101$ EC per second, and $A_r$ receives 10 EC/s.
    2. $A_t \to B_r$ and $B_t \to A_r$ are skipped for having a claimed transmitter and satisfied receiver respectively
    3. $B_t \to B_r$ is reached. $100 \times 0.4 = 40$, so the maximum $B_r$ can receive is 40 EC/s. $B_t$ drains 100 EC/s and $B_r$ receives 40 out of 500 requested EC/s

The mod intentionally prioritizes **maximal efficiency** in the ratio of received power to sent power, over **maximal satisfaction**. Exceptions to this rule are below.

## Vessel Prioritization
In a many-to-many network, the global solver will naturally distribute power evenly based on efficiency. However, you may want the vessel currently being piloted to receive priority over remote bases.

* **Active Vessel Priority:** Transmitters have a "Prioritize Active Vessel" toggle in the PAW.
  * When enabled, that transmitter is **exclusively reserved** for receivers on the active vessel.
  * The global solver will ignore this transmitter when calculating links for other vessels, ensuring your active mission always has first claim to the beam.
  * This is exceptionally useful for launch vehicles that are heavily dependent on beamed power.
  * NOTICE: Currently, it's implemented as reserving the beam, not just first claim. This can have some suboptimal impacts and means the network is not always optimally efficient. I may improve this in a future version of the mod.
* **Manual Transmitters:** In a future version of the mod, transmitters will be able to manually target a specific receiver and will be entirely exempt from the link optimization passes. This feature is currently in development.

