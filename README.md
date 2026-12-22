# Gordon Bowser · Barred spiral galaxies

[![Hubble view of NGC 1300, showing two spiral arms curling away from a long stellar bar](https://assets.science.nasa.gov/dynamicimage/assets/science/missions/hubble/galaxies/spiral/STScI-01EVT1G6TZED22XN93TR47XF4C.png?w=1024&h=492&fit=clip)](https://science.nasa.gov/asset/hubble/spiral-galaxy-ngc-1300/)

*NGC 1300 through Hubble. Follow either spiral arm inwards and it brings you to the end of the long, straight bar of stars.*

## What does the light along a bar tell us?

I'm studying barred spiral galaxies for my MSc in astrophysics at the University of Central Lancashire. I use Python and images from ESA's **Euclid** mission to measure how the light changes from one end of a bar to the other.

Some bars look long and narrow. Others look shorter and rounder. Part of that difference can come from the angle at which we see the galaxy. I want to know what remains when we account for that tilt, and whether the same bar looks different in visible and near-infrared light.

<p align="center">
  <img src="images/spiral-18.png" width="32%" alt="Euclid visible-light image of a tightly wound spiral with a broad central bar">
  <img src="images/spiral-129.png" width="32%" alt="Euclid visible-light image of a spiral with a diagonal bar">
  <img src="images/ellipse-fit.png" width="32%" alt="Nested ellipses fitted to a tilted galaxy, with inner and outer ellipses at different angles">
</p>

*Two spiral galaxies from my Euclid DR1 study, followed by an example of the ellipse fitting I use to work out the orientation of a galaxy.*

## From an image to a light profile

<img align="right" width="29%" src="https://media.esa.int/legacy/web/images/esa_multimedia/images/2019/09/euclid_spacecraft2/19709682-1-eng-GB/232196/image-thumb__232196__fit_large/Euclid_spacecraft.5d83e393.webp" alt="Artist's impression of ESA's Euclid spacecraft">

1. **Check the redshift.** I compare Euclid's estimates with measurements from galaxy spectra where available.
2. **Find the disc and bar.** I mask foreground objects and fit ellipses along contours of equal brightness. The outer ellipses help me estimate the tilt of the disc. The inner ones help me locate the bar.
3. **Turn the galaxy face-on.** I correct for the tilt and rotate the image so that the bar runs horizontally.
4. **Trace the light.** I measure brightness along the bar in four bands, **VIS, Y, J and H**. I look for places where the light levels off before dropping again. Astronomers call these features *shoulders*.

I also model stellar orbits to explore how stars moving through a bar might produce the patterns we see in its light.

**Tools I use** · Python · NumPy · SciPy · Astropy · Photutils · Matplotlib · Jupyter

---

<details>
<summary>Images and credits</summary>

- [NGC 1300](https://science.nasa.gov/asset/hubble/spiral-galaxy-ngc-1300/) — NASA, ESA and the Hubble Heritage Team (STScI/AURA).
- Galaxy cutouts and ellipse fit from my December 2026 MSc presentation, *Euclid DR1 bar profiles*. Imaging from ESA's Euclid mission and the Euclid Consortium.
- [Euclid spacecraft illustration](https://www.esa.int/ESA_Multimedia/Images/2019/09/Euclid_spacecraft2) — ESA/ATG medialab (spacecraft). Background by NASA, ESA, CXC, C. Ma, H. Ebeling and E. Barrett (University of Hawaii/IfA), et al. and STScI.

</details>
