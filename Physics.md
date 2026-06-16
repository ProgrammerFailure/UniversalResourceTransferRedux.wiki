# Beam Divergence in a Vacuum

In the vacuum of space, your beamed power lines are completely free from atmospheric scattering or cloud blockages. However, they are still bound by the absolute laws of wave physics.

Even in a perfect vacuum, a beamed power transmission (whether a microwave beam or a laser) cannot remain a perfectly narrow cylinder forever. Because of a physical phenomenon called **diffraction**, the beam will naturally spread out as it travels through space. This spreading is known as **beam divergence**.

If a beam spreads out so wide that it becomes larger than your receiving antenna, some of the energy spills off into the empty void of space, resulting in power loss.

---

## The Physics of Diffraction

When electromagnetic waves exit a circular aperture (like a transmitter dish or a laser lens), they interfere with one another, causing the beam to cone outward. The absolute minimum angle at which a beam must spread is called the **diffraction limit**.

For a standard circular transmitter, this divergence half-angle is calculated using the **Airy Disk** formula:

> **θ = K * (λ / D)**

Where:
* **θ (Theta):** The divergence half-angle (in radians). This is the angle at which the beam spreads outward from the center line.
* **K:** The divergence constant (determined by the beam profile, default 1.22).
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

---

## Appendix: The Divergence Constant (K) and Beam Profiles

The formula **θ = K * (λ / D)** relies on a constant **K**. The well-known value for this constant is **1.22**, but this is not a universal law—it is the result of a specific beam shape (profile) hitting a sharp metal edge.

### Where does 1.22 come from?
The 1.22 factor is derived from wave mathematics. When a flat, uniform wavefront passes through a circular aperture, the waves interfere to create a target-like pattern of concentric light and dark rings known as the **Airy Pattern**.

The bright central circle of this pattern (the **Airy Disk**) contains about 84% of the beam's total power. Mathematically, the boundary of this central disk is dictated by a Bessel function of the first kind. The first "zero" (dark ring) of this mathematical function occurs at a value of roughly 3.8317. When you convert this into a physical angle, the math simplifies to:

> **3.8317 / π ≈ 1.22**

This 1.22 factor defines the half-angle of the Airy Disk for a **Uniform Circular Aperture**—a beam where the power density is perfectly flat across the entire face of the transmitter dish.

### Why Lasers use a different constant (K = 0.64)
Microwave dishes approximate a uniform profile, meaning high-intensity light scrapes right against the hard metal edge of the dish. This sharp boundary causes severe **edge diffraction**, which scatters light outward at high angles, forcing the constant up to 1.22.

A laser, however, operates in a fundamental Gaussian mode (TEM00). Instead of a flat profile, a laser is extremely bright in the center and fades exponentially toward the edges. Because almost no light touches the physical edge of the transmitting lens, there is virtually no edge diffraction.

Because a Gaussian beam suffers less edge diffraction, it actually spreads **less** than a uniform beam. For a Gaussian beam, the divergence half-angle is calculated using:

> **K = 2 / π ≈ 0.64**

*(Note: You will sometimes see lasers listed with a constant of 1.27 in optical textbooks. This is the **full-angle** of the Gaussian cone. Dividing 1.27 in half for the half-angle gives you 0.64).*

**In Practice:** Microwave parts in URT Redux will use the default **K = 1.22**. High-quality Laser parts will use **K = 0.64**, allowing them to maintain tight, needle-like beams over vastly superior distances.