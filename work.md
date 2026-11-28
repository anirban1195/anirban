---
layout: page
title: My work
permalink: /work/
---

Projects and figures from my research, starting with what I'm working on now.

## Neural networks for faint galaxies (current project)

I'm testing how well three neural networks measure the size, shape and brightness of low surface brightness galaxies: two large pretrained models (AION-1 and Zoobot) and a much smaller network (GaLNet). Lower is better. This is early work, and the results may change.

<img class="figure" src="{{ '/images/lsb/ml_comparison.png' | relative_url }}" alt="Scatter of AION-1, GaLNet and Zoobot measurements versus surface brightness" loading="lazy">
<p class="caption">Scatter (NMAD) of each model's recovered radius, S&eacute;rsic index, axis ratio and magnitude versus surface brightness.</p>

## Euclid vs. LSST

To see how well detection software copes with ground-based data, I simulated LSST-like images of a patch of the Perseus cluster, starting from a Euclid image. Each pair shows one dwarf galaxy as Euclid sees it (left) and as the simulated LSST image shows it (right).

<div class="cutouts">
  <img src="{{ '/images/lsb/cutout_1.png' | relative_url }}" alt="Dwarf galaxy cutout 1: Euclid (left) and simulated LSST (right)" loading="lazy">
  <img src="{{ '/images/lsb/cutout_2.png' | relative_url }}" alt="Dwarf galaxy cutout 2: Euclid (left) and simulated LSST (right)" loading="lazy">
  <img src="{{ '/images/lsb/cutout_3.png' | relative_url }}" alt="Dwarf galaxy cutout 3: Euclid (left) and simulated LSST (right)" loading="lazy">
  <img src="{{ '/images/lsb/cutout_4.png' | relative_url }}" alt="Dwarf galaxy cutout 4: Euclid (left) and simulated LSST (right)" loading="lazy">
  <img src="{{ '/images/lsb/cutout_5.png' | relative_url }}" alt="Dwarf galaxy cutout 5: Euclid (left) and simulated LSST (right)" loading="lazy">
  <img src="{{ '/images/lsb/cutout_6.png' | relative_url }}" alt="Dwarf galaxy cutout 6: Euclid (left) and simulated LSST (right)" loading="lazy">
</div>
<p class="caption">Six dwarf galaxies in Perseus, 20&Prime; across. Left of each pair: Euclid. Right: simulated LSST.</p>

## Weak lensing around galaxy clusters

<img class="figure" src="{{ '/images/research/a115_lensing.png' | relative_url }}" alt="Weak lensing significance contours over galaxy number density in Abell 115" loading="lazy">
<p class="caption">Abell 115. Blue contours show where weak lensing detects mass. The color map shows the density of galaxies. Lensing picks up galaxy groups and filaments around the cluster. From <a href="{{ '/about/#publications' | relative_url }}">Dutta et al. 2025</a>.</p>

## Telescope images

Images from the WIYN telescope and the UVIT instrument.

![The core of galaxy cluster Abell 2390 in a WIYN color image]({{ "/images" | relative_url }}/about_images/a2390_center.png)
*The core of Abell 2390, a massive galaxy cluster at redshift z = 0.23. This is a color composite of z-, i- and r-band stacks from the WIYN 3.5 m telescope and its ODI camera, built from hundreds of 60-second exposures taken between 2017 and 2023.*


![The full WIYN field of view around Abell 2390]({{ "/images" | relative_url }}/about_images/a2390_wide.png)
*The full WIYN/ODI field around Abell 2390, which spans roughly 43′ × 49′ on the sky. At this scale the cluster is only a small part of the image.*


![NGC 2336]({{ "/images" | relative_url }}/header_img.png)
*The galaxy NGC 2336, viewed by the UVIT instrument. This was one of the very first images used for its performance verification. (Familiar readers might remember it as dataset 1191!)*
