---
title: "Previous Research"
layout: page
permalink: /research/previous/
---

# Previous Research

## 4G/5G PHY Layer Security

{% assign chart = '/images/research/Jamming_attacks_efficacy.png' | relative_url %}
<div style="display: flow-root" markdown="1">
<div markdown="0" class="float-md-end ms-md-4 mb-3 d-block" style="width: min(100%, 393px)">
<a href="{{ chart }}">
  <img src="{{ chart }}" alt="Complexity versus efficiency of jamming attacks on LTE channels" style="width: 100%; height: auto; background: white">
</a>
</div>

The overarching contribution of this research was the qualitative, quantitative, and empirical investigation of the resiliency of critical control channels of 4G and 5G networks to intentional and unintentional RF interference. A key outcome was the analysis and mitigation of reference signal/pilot and non-pilot interference (PI/NPI). Prior to this research, it was a widely held notion that pilot signals must always be protected from interference. While this is true for demodulation reference signals, my work demonstrated *for the first time* that this is not always the case. Specifically, it showed that PI is desirable for cellular systems employing link adaptation based on pilot-aided channel state information (CSI) estimates and limited feedback. It also showed that ultra-low latency communications are vulnerable to NPI, and advocated the use of hybrid CSI estimation methods (methods that use pilot-aided as well as blind estimates) for robust link adaptation.
</div>

<details class="relevant-publications" markdown="0">
<summary><strong>Relevant Publications</strong></summary>
{% capture papers %}
<ol class="mt-3">
<li class="mb-2" style="max-width: none">{% reference ieee7452266 %}</li>
<li class="mb-2" style="max-width: none">{% reference ieee8403769 %}</li>
<li class="mb-2" style="max-width: none">{% reference ieee8170787 %}</li>
<li class="mb-2" style="max-width: none">{% reference ieee8288187 %}</li>
<li class="mb-2" style="max-width: none">{% reference ieee8746307 %}</li>
</ol>
{% endcapture %}
{{ papers | replace: 'R. M. Rao', '<strong>R. M. Rao</strong>' }}
</details>


## Novel Cellular Link Adaptation Frameworks

There are diverse use-cases in 5G and beyond-5G networks, each with potentially different channel conditions. Therefore to improve performance, it makes sense to customize the link adaptation scheme to meet the performance requirements of the use-case under consideration. In this contribution, I developed new link adaptation frameworks for the following scenarios.

### Vehicular and UAV Communications

{% assign chart = '/images/research/Pilot_adapt_V2V_UAV_illustrate.png' | relative_url %}
<div style="display: flow-root" markdown="1">
<div markdown="0" class="float-md-end ms-md-4 mb-3 d-block" style="width: min(100%, 393px)">
<a href="{{ chart }}">
  <img loading="lazy" src="{{ chart }}" alt="Pilot spacing for different Doppler and delay spreads" style="width: 100%; height: auto; background: white">
</a>
</div>

Vehicular and UAV channels are known to be highly nonstationary, with different fading characteristics when compared to conventional cellular fading channels. To leverage this, I designed a rate-maximizing PHY layer adaptation protocol illustrated here, where the pilot overhead is dynamically adapted along the time axis as a function of the coherence time of the channel, and along the frequency axis as a function of the coherence bandwidth of the channel. Furthermore, I designed ‘channel statistics codebooks’ to quantize the fading conditions, and facilitate real-time waveform adaptation using limited CSI feedback schemes, to yield significant rate enhancements when compared to fixed pilot configurations.
</div>

### 4G LTE meets Massive MIMO

{% assign chart = '/images/research/Agile_BF_scheduler_scheme.png' | relative_url %}
<div style="display: flow-root" markdown="1">
<div markdown="0" class="float-md-end ms-md-4 mb-3 d-block" style="width: min(100%, 393px)">
<a href="{{ chart }}">
  <img loading="lazy" src="{{ chart }}" alt="Timing of beam switching, CSI feedback and user scheduling" style="width: 100%; height: auto; background: white">
</a>
</div>

The use of massive MIMO technologies were introduced in LTE-Advanced Pro (3GPP Release 14). Even though LTE-A Pro/5G massive MIMO base stations can improve the rate of 4G networks in theory, this is inhibited by the incompatibility of LTE’s CSI feedback mechanism with that of 5G. To bridge this gap, I designed a coordinated *agile beamformer-scheduler* system that is backward-compatible with 4G LTE, shown here. While the massive MIMO array generated rapidly time-varying (agile) narrow beams to improve SINR in all regions of the cell at different times, scheduler coordination ensured that users actually experiencing the instantaneous SINR gain are served. This scheme significantly enhanced the cell throughput performance when compared to legacy LTE schemes, demonstrating that it is possible to leverage 5G infrastructure to provide significant coverage and rate enhancements in 4G LTE networks.
</div>

### Pulsed Radar-Cellular Coexistence

{% assign chart = '/images/research/Fig_TVT_Act_vs_pilaid_SINR_frep_320.png' | relative_url %}
<div style="display: flow-root" markdown="1">
<div markdown="0" class="float-md-end ms-md-4 mb-3 d-block" style="width: min(100%, 393px)">
<a href="{{ chart }}">
  <img loading="lazy" src="{{ chart }}" alt="Actual post-equalizer SINR and pilot-aided SINR estimates across subframes" style="width: 100%; height: auto; background: white">
</a>
</div>

Unlike conventional cellular systems, intermittent pulsed radar interference in shared spectrum results in two channel states: (a) *‘fading channel (FC) state’* in the absence of radar, and (b) *‘interference channel (IC) state’* in the presence of radar, as shown in the figure. I demonstrated that limited CSI feedback schemes based on pilot-aided estimates fail to estimate the IC’s CSI, rendering the cellular system vulnerable to link adaptation failure. I resolved this by proposing a comprehensive semi-blind SINR estimation framework using pilot-aided estimates and a robust max-min heuristic to compute the wideband SINR of radar-impaired subframes. To handle channel bimodality, I proposed (a) *dual CSI feedback*, where all users report their quantized CSI for both channel states, and (b) *radar indicator feedback*, where a single user per cell feeds back quantized information about future radar-impaired subframes. Unifying these schemes resulted in huge simultaneous improvements in the downlink throughput, BLER, and latency.
</div>

<details class="relevant-publications" markdown="0">
<summary><strong>Relevant Publications</strong></summary>
{% capture papers %}
<ol class="mt-3">
<li class="mb-2" style="max-width: none">{% reference ieee8031997 %}</li>
<li class="mb-2" style="max-width: none">{% reference ieee8690764 %}</li>
<li class="mb-2" style="max-width: none">{% reference ieee8891428 %}</li>
<li class="mb-2" style="max-width: none">{% reference ieee9082626 %}</li>
<li class="mb-2" style="max-width: none">{% reference ieee9115897 %}</li>
<li class="mb-2" style="max-width: none">{% reference US11196470B2 %}</li>
</ol>
{% endcapture %}
{{ papers | replace: 'R. M. Rao', '<strong>R. M. Rao</strong>' }}
</details>



## Mathematical Modeling of Spectrum Sharing Scenarios

{% assign chart = '/images/research/Fig1_Radar_mMIMO_SpecShare_Illustration.png' | relative_url %}
<div style="display: flow-root" markdown="1">
<div markdown="0" class="float-md-end ms-md-4 mb-3 d-block" style="width: min(100%, 393px)">
<a href="{{ chart }}">
  <img src="{{ chart }}" alt="Radar exclusion zone surrounded by massive MIMO base stations and cellular users" style="width: 100%; height: auto; background: white">
</a>
</div>

Tractable mathematical modeling of large spectrum sharing networks can yield fundamental insights into macro-scale performance trends, which are hard to obtain using sophisticated protocol-oriented system-level simulation studies. I developed a tractable stochastic geometry-based framework to analyze performance of underlay radar-massive MIMO cellular spectrum sharing scenarios. Major novelties of this work was the modeling of 3D beamforming capabilities of the radar and the BSs, which uncovered the relationship between the cell-size and worst-case BS transmit beamforming gain. The analytical framework presented in this work (a) enables network designers to systematically isolate and evaluate the impact of each deployment parameter on the worst-case radar performance, and (b) complements industry-standard simulation methodologies, by establishing a baseline performance for each  set of deployment parameters.

We proposed a mathematical framework to harmonize spectral efficiency and coverage performance in underlay spectrum sharing scenarios between 3D UAV and D2D networks, using tools from stochastic geometry and machine learning. A major novelty was the flexibility of this framework to incorporate arbitrary distributions of UAVs in 3D space.
</div>

<details class="relevant-publications" markdown="0">
<summary><strong>Relevant Publications</strong></summary>
{% capture papers %}
<ol class="mt-3">
<li class="mb-2" style="max-width: none">{% reference ieee9013615 %}</li>
<li class="mb-2" style="max-width: none">{% reference ieee9440894 %}</li>
<li class="mb-2" style="max-width: none">{% reference ieee9102315 %}</li>
</ol>
{% endcapture %}
{{ papers | replace: 'R. M. Rao', '<strong>R. M. Rao</strong>' }}
</details>


## Short-Range Radar Localization and Sensing

{% assign chart = '/images/research/Four_radar_schematic.png' | relative_url %}
<div style="display: flow-root" markdown="1">
<div markdown="0" class="float-md-end ms-md-4 mb-3 d-block" style="width: min(100%, 393px)">
<a href="{{ chart }}">
  <img loading="lazy" src="{{ chart }}" alt="Four radars at the corners of a rectangular sensing area with a target inside" style="width: 100%; height: auto; background: white">
</a>
</div>

Short-range radar sensors have recently become cost-effective to permeate consumer electronic devices on an unprecedented scale. In this research, I developed short-range radar-based applications for mobile devices and TVs, based on millimeter-wave (mmWave) and ultrawideband (UWB) radars. Noteworthy applications include contactless vital sign estimation (respiration and heart-rate), gesture recognition, radar-based touch interaction on large display devices, and presence detection.
</div>

<details class="relevant-publications" markdown="0">
<summary><strong>Relevant Publications</strong></summary>
{% capture papers %}
<ol class="mt-3">
<li class="mb-2" style="max-width: none">{% reference US12791660B2 %}</li>
<li class="mb-2" style="max-width: none">{% reference US12761722B2 %}</li>
<li class="mb-2" style="max-width: none">{% reference US12541016B2 %}</li>
<li class="mb-2" style="max-width: none">{% reference US12353638B2 %}</li>
<li class="mb-2" style="max-width: none">{% reference US12313772B2 %}</li>
<li class="mb-2" style="max-width: none">{% reference ieee10757951 %}</li>
</ol>
{% endcapture %}
{{ papers | replace: 'R. M. Rao', '<strong>R. M. Rao</strong>' }}
</details>
