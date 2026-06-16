# Beam Divergence in a Vacuum

In the vacuum of space, your beamed power lines are completely free from atmospheric scattering or cloud blockages. However, they are still bound by the absolute laws of wave physics.

Even in a perfect vacuum, a beamed power transmission (whether a microwave beam or a laser) cannot remain a perfectly narrow cylinder forever. Because of a physical phenomenon called **diffraction**, the beam will naturally spread out as it travels through space. This spreading is known as **beam divergence**.

If a beam spreads out so wide that it becomes larger than your receiving antenna, some of the energy spills off into the empty void of space, resulting in power loss.

---

## The Physics of Diffraction

When electromagnetic waves exit a circular aperture (like a transmitter dish or a laser lens), they interfere with themselves, causing the beam to cone outward. The absolute minimum angle at which a beam must spread is called the **diffraction limit**.

For a circular transmitter assuming a plane wave, this divergence angle is calculated using the **Airy Disk** formula:

> **θ = 1.22 * (λ / D)**

Where:
* **θ (Theta):** The divergence half-angle (in radians). This is the angle at which the beam spreads outward from the center line.
* **λ (Lambda):** The wavelength of the transmitter (in meters).
* **D:** The diameter of the transmitting dish or lens (in meters).

---

## How Spot Size Scales with Distance

As the beam travels across the vacuum, the radius of the beam spot at a given distance ($d$) is determined by simple trigonometry:

> **Spot Radius = d * tan(θ)**

*(Because the divergence angle is usually very small, this can be simplified to: **Spot Radius ≈ d * θ**)*

The total area of the beam spot when it reaches the target is:

> **Spot Area = π * (Spot Radius)²**

---

## The Efficiency Threshold

Your receiver has a physical size (its own area, calculated from its diameter). The relationship between the **Beam Spot Area** and the **Receiver Area** determines your transmission efficiency:

1. **100% Capture (Within the Rayleigh Range):** If the beam spot is smaller than or equal to the size of your receiver, the receiver captures 100% of the arriving energy. Your only losses are the hardware inefficiencies of the transmitter and receiver.
2. **Spillover Loss (Beyond the Rayleigh Range):** If the beam spot has spread out wider than your receiver, the receiver can only capture a fraction of the energy. The efficiency drops proportionally to the ratio of the areas:
   * **Capture Ratio = Receiver Area / Beam Spot Area**

---

## The Gameplay Balance: Microwaves vs. Lasers

Because the divergence angle ($\theta$) is directly proportional to wavelength ($\lambda$) and inversely proportional to transmitter diameter ($D$), players face two distinct engineering choices when designing space networks:

### 1. The Microwave Approach (Long Wavelengths)
* **Wavelength (λ):** Large (e.g., 1.2 centimeters to 5 centimeters).
* **Divergence:** High. The beam spreads out very rapidly over short distances.
* **The Gameplay Impact:** To beam microwave power across orbital distances (e.g., 100 km+), you must construct **gargantuan transmitting dishes** (50 to 100 meters wide) or fly your vessels extremely close to each other.

### 2. The Laser Approach (Short Wavelengths)
* **Wavelength (λ):** Tiny (e.g., 1 micrometer/infrared or 500 nanometers/visible light).
* **Divergence:** Extremely Low. The beam remains focused over thousands of kilometers.
* **The Gameplay Impact:** You can easily beam power across interplanetary distances using standard-sized (5-meter) satellite dishes, making lasers the ultimate choice for long-range orbital networks.