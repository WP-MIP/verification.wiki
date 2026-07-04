# Verification within the WP-MIP Project

Verification of physically based, AI and hybrid models is an essential component of the WP-MIP project.  The techniques developed and refined within WP-MIP will help to identify the strengths and weaknesses of the existing generation of prediction systems for short- and medium-range forecasts.  This information will be used to develop guidance for national meteorological and hydrological centres around the development, testing and deployment of the next generation of models through the WMO Integrated Processing and Prediction Systems (WIPPS).

Verification activities are coordinated at a high level by the Joint Working Group for Forecast Verification Research (JWGFVR) to encourage collaboration and avoid duplication of efforts; however, research and development tasks will be led and executed by independent groups of researchers.  Verification activities have been listed independently in the [WP-MIP White Paper](https://docs.google.com/document/d/1d6hh2C2YXvGsqgB6mnjhCEsjjHTHLz_HHqwcyqIX-ug/edit?tab=t.0) and in the outcomes of the VerAIOps Workshop (October 2025).  The purpose of this project is to centralize these streams of coordination so that a single point of reference exists for WP-MIP verification activities.

# Working with WP-MIP Data

The WP-MIP forecast archive is accessible through the "Download Data" button on the [project website](https://www.wcrp-esmo.org/activities/wp-mip).  This provides access to the WP-MIP Data Portal, where all project data can be downloaded following the instructions provided within the portal.  All WP-MIP data is covered by the Collective Commons [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/deed.en) license, which provides unlimited access to the data under the condition of attribution to both the originating centre and the WP-MIP project.

As a WMO project, forecasts in the WP-MIP archive are stored in the GRIB2 format.  This international exchange standard is convenient for operational workflows; however, it does not provide the flexibility of more recent data formats.  Fortunately, the ECMWF-supported [earthkit](https://earthkit.ecmwf.int) package makes handling GRIB2 data as xarrays within python extremely easy.

[Instructions for processing WP-MIP data with python](Processing-WP‐MIP-data-with-python)

# Verification Activities

Verification activities, themes and contributors are identified in the table below.  The progress of individual activities is tracked using tasks in the [WP-MIP verification and analysis project](https://github.com/orgs/WP-MIP/projects/2).

| Contributors | Research questions and plan | Theme | Github issue |
| :----------- | :-------------------------------------------------------------------------------- | :------------ | -------: |
| Linus Magnusson (ECMWF), Inna Polichtchouk (ECMWF) | Run traditional WIPPS scores, OIC and SIC against own and ECMWF analysis, and against observations. This study addresses dataset incestuousness. | Traditional verification | ? |
| TBD | Repeat traditional verification but separating stationary versus transient weather, for sample and ERA5 climatology (the latter to quantify sensitivity to different climatologies). | Traditional verification | ? |
| Linus Magnusson (ECMWF) | Error backtracking – do AI and NWP models bust concurrently? | Falsification (explainability) | ? |
| Sabrina Wahl (DWD), Felix Fundel (DWD) | Identify regions / variables where AI prediction performs better / worse than NWP prediction: can we identify the source? | Falsification (explainability) | ? |
| Felix Fundel (DWD) | Work towards a list of collected un-physical behaviors of AI models & how to monitor this operationally (both for trivial and less trivial physical behaviors). | Falsification | ? |
| Zied Ben Bouallegue (ECMWF), Marion Mittermaier (UK Met Office), Barbara Casati (ECCC) | Develop methodologies to assess physical coherence; Multivariate analysis, variable inter-relationships consistency in AI models. | Falsification (physical consistency) | ? |
| Massimo Bonavita (ECMWF) | Assess dynamical balance. | Falsification (physical consistency) | ? |
| Martin Köhler and Michael Denhard (DWD) | Focus on surface/TOA fluxes and precipitation, water and energy budget: assess kinetic and thermal energy, total water and orographic precipitation, and the diurnal cycle. | Falsification (physical consistency) | ? |
| Maren Höver (Oxford Univ.)? | Test generalizability of AI models swapping lat-lon. | Falsification | ? |
| Bobby Antonio (Oxford Univ.), Dom Brunet (ECCC), Barbara Casati (ECCC), Greg Skok (Ljubljana Univ.) | Evaluate FSS, Brier Div SS, SSIM, SBE. Compare discriminatory power and model ranking of different scores. Analyze sensitivity of different summary measures (e.g. SBE, SSMI) to the individual score components (mean, variance, corr). Hedging: analyze sensitivity of scores to synthetic perturbations (e.g. for precip. increase intensity, extent, smoothing, noise).| Spatial (neighbourhood) | ? |
| Barbara Casati (ECCC), Marion Mittermaier (UK Met Office), Sebastian Lerch (Marburg Univ.), Joel Stein, Fabien Stoop, Maxime Taillardat (Meteo France), Nick Loveday (BoM) | Compare the neighbourhood CRPS (Stein and Stoop, 2023) versus potential CRPS (Gneiting et al 2025 arxiv) for the verification of smooth fields. | Spatial (neighbourhood) | [neighbour-vs-potential CRPS](https://github.com/WP-MIP/verification/issues/5) |
| Leo Separovic (ECCC), Barbara Casati (ECCC), Cristian Lussana (MetNorway), Sebastian Buschow (U.Bonn), Britta Seegebrecht (DWD) | This group addresses a series of WP-MIP verification activities focusing on scale-separation methods. The two investigated filters are spherical harmonics and wavelets, which seem more suitable for global versus regional studies, respectively. Further than assessing the scale structure and effective resolution, a variety of scoring methods are investigated: as an example, the error decomposition into noise+information error (Bonavita and Geer, 2025) is applied to spherical harmonic components; amplitude and phase error are assessed separately by the activity ratio and coherence (Husain et al 2025) as orthogonal metrics. Sensitivity of the results to different climatologies, transient versus stationary weather, spatial filters and signal direction are also explored. | Spatial (scale separation) | ? |
| Greg Skok (Ljubljana Univ.), Llorenç Lledó (ECMWF) | Test PAD, on anomalies for the smooth fields / continuous variables, and on precipitation vs IMERG | Spatial (distances) | (https://github.com/WP-MIP/verification/issues/6) |
| Kathryn Newman (NCAR), Michelle Harrold (NCAR), Reza Khanarmuei (BoM) | Test MODE, on anomalies for the smooth fields / continuous variables, and on precipitation vs IMERG | Spatial (distances) | (https://github.com/WP-MIP/verification/issues/6) |
| Reza Khanarmuei (BoM), Dominique Brunet (ECCC) | Test distance metrics on anomalies for the smooth fields / continuous variables, and on precipitation vs IMERG | Spatial (distances) | (https://github.com/WP-MIP/verification/issues/6) |
| Marion Mittermaier (UK Met Office), Jacob Francis (Imperial college, UK) | Test optimal transport, compare to DAS (Keil and Craig 2007,2009), optical flow (Marzban and Sandgathe, 2010) and other morphing techniques. | Spatial (morphing) | ? |
| Nick Loveday (BoM, lead) + all spatial contributors? | Do spatial verification methods reproduce human judgment? Compare objective with subjective verification. | Spatial (overarching project) | [Subjective comparison](https://github.com/WP-MIP/.github/issues/26) |
| Nick Loveday (BoM), Romain Pic (Geneva Univ.) | Compute threshold weighted scores to evaluate extremes including out of sample events | Extremes | ? |
| Amy McGovern (Brightband) | Identify case studies and display verification in Extreme Weather Bench (EWB). | Extremes | ? |
| Linus Magnusson (ECMWF), Inna Polichtchouk (ECMWF) | Identify case studies for ECMWF extreme event catalogue for the study period (2024). | Extremes | ? |
| Pan Liujie (CMA Shaanxi Meteorological Observatory) | Apply BC-SEDI to WP-MIP forecasts to evaluate model performance for extreme events. This work will compare AI, NWP and hybrid model behaviour for selected extreme cases, and assess whether BC-SEDI provides useful information for extremes verification. | Extremes | ? |
| all extremes contributors? | Identify extreme weather case studies, rank the models with different scores? Does the objective verification reproduce human judgment? | Extremes (overarching project) | ? |
| Stephen Haddad and Duncan Ackerly (UK Met Office) | Extratropical cyclone tracking and evaluation | Extratropical cyclones | ? |
| Anumeha Dube (NCMRWF), Guomin Chen (Shanghai Typhoon Institute), Masashi Ujiie (JMA), Jan-Huey Chen (GFDL), Mohau Mateysi (CSIR) | Tropical cyclones verification, including: (along and cross) track error; intensity error; categorical statistics based on hits and near hits (misses and false alarms), for cyclone position; landing time and position. | Tropical cyclones | [Tracking](https://github.com/WP-MIP/verification/issues/2) |
| Ankur Srivastava (IITM) | Monsoon depressions, extreme rainfall and heat. | Tropical Meteorology | ? |
| Fanglin Yang, Wei Li, Xiaqiong Zhou and Jun Wang (NOAA) | MJO, Monsoon Index. | Tropical Meteorology | ? |
| Zhuo Wang, Hui Yu, Hongyan Zhu (TMR) | Convectively coupled equatorial waves and other tropical processes. | Tropical Meteorology (SP1+SP2) | ? |
| Debbie Hudson (BoM & WGSIP), Mohau Mateysi (CSIR) | Evaluation of results related to the sub-seasonal timescale processes (e.g., MJO, SAM, monsoon … ) | Sub-seasonal (SP2) | ? |
| Marion Mittermaier (UK Met Office), Linus Magnusson (ECMWF)? | Multivariate in-depth analysis following specific weather event (e.g. atmospheric rivers). | Case-studies | ? |
| Alfred Kondowe (Tanzania Meteorological Authority), Ramon de Elia (SMN Argentina), Barbara Casati (ECCC) and the PCAPS verification TT? | Analyze the performance of the global models on different regions of the world (leveraging on local knowledge / tailored observations): e.g. Africa, South Asia, South America, Polar regions. | Regional studies | ? |
| Rob Johnson (BoM) | Quantify forecast revision stability using the flip-flop index | Forecast stability | ? |



