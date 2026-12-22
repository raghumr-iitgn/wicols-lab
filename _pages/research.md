---
title: "Current Research"
layout: page
permalink: /research/
---

# Current Research

## Wireless Communications

How can a receiver recover a message when several copies of the signal arrive at different times? We study how reflections affect wireless communication.
### PHY Layer Design of Non-Terrestrial Networks

<div class="row g-3 align-items-start mb-3" markdown="1">
<div class="col-lg-8" markdown="1">

5G non-terrestrial networks (NTNs) can extend mobile coverage beyond the reach of ground-based infrastructure, but connecting a handheld device to a low Earth orbit (LEO) satellite is challenging. The received signal is weak, and the satellite’s rapid motion shifts its frequency and changes its arrival time from one synchronization burst to the next. This makes it harder for a phone to detect a cell and lock onto its carrier frequency, especially when satellite navigation (GNSS) is unavailable and synchronization bursts are widely spaced. Our ongoing work quantifies how much Doppler offset remains after correction using satellite orbit data and how that residual impacts demodulation performance after accounting for post-equalizer PHY signal processing tasks. 
Furthermore, we are working on incorporating this analysis to design PHY layer procedures that are resilient to the high delay/doppler regime of LEO NTNs. 

</div>

{% assign ntn_doppler_map = '/images/research/dopp_map.png' | relative_url %}
<figure class="figure col-lg-4 text-center mb-0" markdown="0">
  <a href="{{ ntn_doppler_map }}">
    <img class="figure-img img-fluid bg-white"
         style="max-width: min(100%, 360px)" src="{{ ntn_doppler_map }}"
         width="875" height="657" loading="lazy"
         alt="Doppler shift map with negative values in the southwest and positive values in the northeast.">
  </a>
</figure>

</div>

## Localization

We study how devices can estimate their position using wireless signals. For example, differences in arrival time can help determine how far a device is from nearby transmitters.

### Localization Beyond the Convex Hull

<div class="row g-3 align-items-start mb-3" markdown="1">
<div class="col-lg-7" markdown="1">

In this research, we study how accurately a group of wireless anchors can locate a device outside the region they enclose? The figure shows this geometry for a cluster of UAV-mounted anchors and a distant target. Time-of-arrival (ToA) localization estimates the distance from each anchor to the target by measuring the time taken for radio propagation. The anchor geometry can amplify errors in those distances into much larger errors in the estimated position. Our work shows that, for a target sufficiently far from the anchors and along a fixed direction, this amplification, known as *dilution of precision* (DOP), grows approximately linearly with distance.

These results guide how (a) anchors can be placed to minimize worst-case positioning error in the coverage region, and (b) we can *adapt the dimension*, i.e. adaptively engage only a subset of anchors to track the user only in dimensions where positioning performance is reliable. In ongoing work, we also study how heterogeneous and unbiased range errors impact the limits of positioning error in such systems, and extend it to other popular schemes such as time-difference-of-arrival (TDoA). 

</div>
{% assign bch_diagram = '/images/research/bch_diagram_website.png' | relative_url %}
<figure class="figure col-lg-5 text-center mb-0" markdown="0">
  <a href="{{ bch_diagram }}">
    <img class="figure-img img-fluid bg-white p-2" src="{{ bch_diagram }}"
         width="2391" height="1088" loading="lazy"
         alt="Seven UAV-mounted anchors form a shaded convex hull, with a distant aircraft outside it.">
  </a>
</figure>
</div>

<details class="relevant-publications" markdown="0">
<summary><strong>Relevant Publications</strong></summary>
{% capture papers %}
<ol class="mt-3">
<li class="mb-2" style="max-width: none">{% reference ieee9531485 %}</li>
<li class="mb-2" style="max-width: none">{% reference ieee10384763 %}</li>
<li class="mb-2" style="max-width: none">{% reference US11343646B2 %}</li>
</ol>
{% endcapture %}
{{ papers | replace: 'R. M. Rao', '<strong>R. M. Rao</strong>' }}
</details>

## Sensing
### Integrated Sensing and Communications

<div class="row g-3 align-items-start mb-3" markdown="1">
<div class="col-lg-7" markdown="1">

Integrated sensing and communications (ISAC) uses the same wireless signals to carry data and sense the surrounding environment. We study how 5G and future 6G signals based on orthogonal frequency-division multiplexing (OFDM) can estimate the range and radial velocity of multiple objects. We are particularly focused on analysis and design of 6G waveforms that enable reliable range and doppler estimation of fast-moving as well as slow-moving targets. 

</div>

{% assign isac_ghost_targets = '/images/research/isac-ghost-targets.png' | relative_url %}
<figure class="figure col-lg-5 text-center mb-0" markdown="0">
  <a href="{{ isac_ghost_targets }}">
    <img class="figure-img img-fluid bg-white" src="{{ isac_ghost_targets }}"
         width="1600" height="787" loading="lazy"
         alt="Two range–velocity maps show four true targets. The pilot-only map also contains many repeated peaks.">
  </a>
</figure>

</div>

