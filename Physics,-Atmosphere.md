# Atmospheric Scattering & Attenuation

While the vacuum of space allows beams to travel vast distances limited only by diffraction, planetary atmospheres introduce a dense, often hostile medium that actively drains energy from your beam.

When a beamed power transmission grazes or passes through a planetary atmosphere, it suffers from **atmospheric attenuation**—a reduction in transmitted power caused by the atmosphere absorbing and scattering the photons.

Unlike solid occlusion (where a moon or planet completely blocks the beam for a 0% efficiency yield), atmospheric attenuation is a sliding scale. The beam generally still gets through, but only a fraction of the power arrives at the receiver.

---

## The Two Main Influences

The exact percentage of power lost to an atmosphere is governed primarily by two factors:

### 1. Path Density (Pressure & Altitude)
The most significant factor is how much air is sitting between the transmitter and the receiver.
* **Pressure:** High-pressure atmospheres (like Eve or Kerbin at sea level) contain a massive column of gas molecules that aggressively absorb and scatter the beam. Low-pressure atmospheres (like Duna) cause significantly less attenuation.
* **Grazing Angle:** Because atmospheric density drops exponentially with altitude, a beam aimed straight down through the atmosphere travels through a much shorter, denser column of air. A beam that grazes the atmosphere at a shallow angle cuts through a massive, long wedge of the upper atmosphere, often resulting in severe losses despite the lower pressure.

### 2. Wavelength (Scattering Cross-Section)
The physical length of the electromagnetic wave dictates *how* it interacts with the gas molecules:
* **Short Wavelengths (Lasers/UV/Visible):** Short wavelengths are highly susceptible to **Rayleigh Scattering**. The tiny gas molecules in the air easily bounce these short waves in random directions, causing rapid power loss. A blue or UV laser will struggle immensely to penetrate a thick atmosphere.
* **Long Wavelengths (Microwaves/Radio):** Long wavelengths are vastly larger than the gas molecules, making them practically immune to Rayleigh scattering. They cut through atmospheric haze, clouds, and weather with minimal losses, making microwave transmitters the superior choice for surface-to-orbit power grids in thick atmospheres.

---

## The Math Behind the Loss

Atmospheric attenuation is modeled using the **Beer-Lambert Law**, which dictates that intensity drops exponentially as it travels through a medium.

To accurately calculate the slant-path integration of an exponential atmosphere (accounting for the curvature of the planet and the varying densities along a grazing beam), URT Redux utilizes the **Chapman Function**.

*(For the comprehensive mathematical breakdown of how the Chapman function is applied to beam pathing, please refer to the detailed technical writeup in the repository. [Link here](https://github.com/ProgrammerFailure/UniversalResourceTransferRedux/blob/master/src/UniversalResourceTransferRedux.Core/TechnicalDetails.pdf))*