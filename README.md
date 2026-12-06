# 🌍 Open-Source Geotechnical Engineering & Geospatial Calculators

A collection of **38 standalone, client-side HTML/JavaScript calculation tools** for geotechnical
engineers, civil engineering researchers, and geospatial analysts, developed by
**Ali Gheysari, PhD P.Eng.**.

🌐 **[Open the interactive portal](https://agheysari.github.io/geotechnical-toolbox/)**

🔗 **[Full versions of these calculators on geotechsuite.com](https://geotechsuite.com/)**

[![Live portal](https://img.shields.io/badge/Live%20portal-GitHub%20Pages-success.svg)](https://agheysari.github.io/geotechnical-toolbox/)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Calculators](https://img.shields.io/badge/Calculators-38-blue.svg)](https://github.com/agheysari/geotechnical-toolbox)

---

## ⚡ Key features

* **Runs entirely in your browser.** No backend, no build step, nothing uploaded. Open a file
  locally or serve it from any static host.
* **One file per tool.** Each calculator is a self-contained HTML page with its CSS and JavaScript
  inline, so it can be dropped into a portal, a course, or an intranet as-is.
* **Consistent SI units.** Every input label, result and chart axis states its unit explicitly
  (m, kPa, kN/m³, mm, years). Settlements are reported in mm, times in years.
* **Report-ready figures.** Charts share one theme, with consistent type, palette, gridlines and
  axis labelling, so a figure can be pasted straight into a report.
* **Consistent page shell.** All 38 pages share the same header, container, results and footer
  structure, and validate your inputs the same way before calculating.

---

## 📚 Calculation modules

| # | Module | Run it | Full version | Source | Key methods / theories |
|---|--------|--------|--------------|--------|------------------------|
| 1 | **Deep Foundation Axial Capacity** | [Launch](https://agheysari.github.io/geotechnical-toolbox/deep_foundation_capacity.html) | [Open](https://geotechsuite.com/tools/deep-foundation-capacity) | [`deep_foundation_capacity.html`](./deep_foundation_capacity.html) | Driven piles: Alpha (API RP 2A), Lambda, Beta, uplift. Drilled shafts: O'Neill & Reese (1999) / FHWA GEC-10, IGM, belled bases |
| 2 | **Pile Group Efficiency & Settlement** | [Launch](https://agheysari.github.io/geotechnical-toolbox/pile_group_efficiency.html) | [Open](https://geotechsuite.com/tools/pile-group-efficiency) | [`pile_group_efficiency.html`](./pile_group_efficiency.html) | Converse-Labarre, Los Angeles Group Action, cohesive block shear, 2:1 raft model |
| 3 | **Shallow Bearing Capacity** | [Launch](https://agheysari.github.io/geotechnical-toolbox/bearing_capacity.html) | [Open](https://geotechsuite.com/tools/bearing-capacity) | [`bearing_capacity.html`](./bearing_capacity.html) | Terzaghi, Meyerhof, Hansen, Vesic general formulations |
| 4 | **Lateral Pile P-y Curves** | [Launch](https://agheysari.github.io/geotechnical-toolbox/lateral_pile_py_curves.html) | [Open](https://geotechsuite.com/tools/lateral-pile-py-curves) | [`lateral_pile_py_curves.html`](./lateral_pile_py_curves.html) | Matlock (1970) soft clay, API RP 2A sand |
| 5 | **Lateral Earth Pressure** | [Launch](https://agheysari.github.io/geotechnical-toolbox/earth_pressure.html) | [Open](https://geotechsuite.com/tools/earth-pressure) | [`earth_pressure.html`](./earth_pressure.html) | Rankine & Coulomb theories (Ka, Kp, Ko, surcharge) |
| 6 | **Cantilever Retaining Wall Stability** | [Launch](https://agheysari.github.io/geotechnical-toolbox/retaining_wall_stability.html) | [Open](https://geotechsuite.com/tools/retaining-wall-stability) | [`retaining_wall_stability.html`](./retaining_wall_stability.html) | Sliding, overturning, base contact & eccentricity checks |
| 7 | **1D Consolidation Settlement** | [Launch](https://agheysari.github.io/geotechnical-toolbox/consolidation_calculator.html) | [Open](https://geotechsuite.com/tools/consolidation-calculator) | [`consolidation_calculator.html`](./consolidation_calculator.html) | Terzaghi primary NC/OC settlement, secondary compression |
| 8 | **Terzaghi Time Rate & Isochrones** | [Launch](https://agheysari.github.io/geotechnical-toolbox/terzaghi_consolidation.html) | [Open](https://geotechsuite.com/tools/terzaghi-consolidation) | [`terzaghi_consolidation.html`](./terzaghi_consolidation.html) | Tv vs. U% Fourier-series excess pore pressure dissipation |
| 9 | **Immediate Elastic Settlement** | [Launch](https://agheysari.github.io/geotechnical-toolbox/elastic_settlement.html) | [Open](https://geotechsuite.com/tools/elastic-settlement) | [`elastic_settlement.html`](./elastic_settlement.html) | Theory of elasticity (Fox / Bowles) & Schmertmann (1978) CPT |
| 10 | **Multi-Layer Stratigraphy Settlement** | [Launch](https://agheysari.github.io/geotechnical-toolbox/layered_settlement.html) | [Open](https://geotechsuite.com/tools/layered-settlement) | [`layered_settlement.html`](./layered_settlement.html) | Sublayer integration & Boussinesq attenuation |
| 11 | **USCS Soil Classification** | [Launch](https://agheysari.github.io/geotechnical-toolbox/uscs_classifier.html) | [Open](https://geotechsuite.com/tools/uscs-classifier) | [`uscs_classifier.html`](./uscs_classifier.html) | ASTM D2487 decision tree & Casagrande plasticity chart |
| 12 | **Particle Size Distribution (PSD)** | [Launch](https://agheysari.github.io/geotechnical-toolbox/gradation_plotter.html) | [Open](https://geotechsuite.com/tools/gradation-plotter) | [`gradation_plotter.html`](./gradation_plotter.html) | Semi-log sieve curve, D10/D30/D60, Cu, Cc |
| 13 | **Proctor Compaction Curve Analyzer** | [Launch](https://agheysari.github.io/geotechnical-toolbox/proctor_analyzer.html) | [Open](https://geotechsuite.com/tools/proctor-analyzer) | [`proctor_analyzer.html`](./proctor_analyzer.html) | Quadratic regression, OMC, MDD & zero air voids (ZAV) |
| 14 | **Stress Distribution Calculator** | [Launch](https://agheysari.github.io/geotechnical-toolbox/stress_calculator.html) | [Open](https://geotechsuite.com/tools/stress-calculator) | [`stress_calculator.html`](./stress_calculator.html) | Boussinesq point/line/area load vertical stress isobars |
| 15 | **Rock Mass Classification** | [Launch](https://agheysari.github.io/geotechnical-toolbox/rock_mass_classification.html) | [Open](https://geotechsuite.com/tools/rock-mass-classification) | [`rock_mass_classification.html`](./rock_mass_classification.html) | Bieniawski RMR89, Barton Q-system, Hoek GSI matrix |
| 16 | **Hoek-Brown Failure Criterion** | [Launch](https://agheysari.github.io/geotechnical-toolbox/hoek_brown_criterion.html) | [Open](https://geotechsuite.com/tools/hoek-brown-criterion) | [`hoek_brown_criterion.html`](./hoek_brown_criterion.html) | Generalized Hoek-Brown (2002/2019) & equivalent Mohr-Coulomb |
| 17 | **Seismic Site Classification** | [Launch](https://agheysari.github.io/geotechnical-toolbox/seismic_site_classification.html) | [Open](https://geotechsuite.com/tools/seismic-site-classification) | [`seismic_site_classification.html`](./seismic_site_classification.html) | ASCE 7-16/22 & Eurocode 8 Vs30/N60 site class & response spectra |
| 18 | **CPT Soil Behavior Type (SBT)** | [Launch](https://agheysari.github.io/geotechnical-toolbox/cpt_soil_classification.html) | [Open](https://geotechsuite.com/tools/cpt-soil-classification) | [`cpt_soil_classification.html`](./cpt_soil_classification.html) | Robertson (1990/2016) normalized & non-normalized SBT charts |
| 19 | **Soil Permeability Calculator** | [Launch](https://agheysari.github.io/geotechnical-toolbox/soil_permeability.html) | [Open](https://geotechsuite.com/tools/soil-permeability) | [`soil_permeability.html`](./soil_permeability.html) | Constant head, falling head & Hazen empirical conductivity |
| 20 | **Soil Phase Relationships** | [Launch](https://agheysari.github.io/geotechnical-toolbox/soil_phase_relationships.html) | [Open](https://geotechsuite.com/tools/soil-phase-relationships) | [`soil_phase_relationships.html`](./soil_phase_relationships.html) | 3-phase weight-volume solver (w, e, n, Sr, Gs, unit weights) |
| 21 | **Liquefaction Potential Analyzer** | [Launch](https://agheysari.github.io/geotechnical-toolbox/liquefaction_potential.html) | [Open](https://geotechsuite.com/tools/liquefaction-potential) | [`liquefaction_potential.html`](./liquefaction_potential.html) | Idriss & Boulanger (2008) SPT triggering procedure |
| 22 | **Spatial & GIS Format Converter** | [Launch](https://agheysari.github.io/geotechnical-toolbox/spatial_converter.html) | [Open](https://geotechsuite.com/tools/spatial-converter) | [`spatial_converter.html`](./spatial_converter.html) | GeoJSON, KML, KMZ, GPX, CSV multi-format transformation |
| 23 | **CSV to KML Batch Converter** | [Launch](https://agheysari.github.io/geotechnical-toolbox/csv_to_kml.html) | [Open](https://geotechsuite.com/tools/csv-to-kml) | [`csv_to_kml.html`](./csv_to_kml.html) | Borehole & CPT coordinate transform to styled Google Earth KML |
| 24 | **Geometry Simplifier & Optimizer** | [Launch](https://agheysari.github.io/geotechnical-toolbox/geometry_simplifier.html) | [Open](https://geotechsuite.com/tools/geometry-simplifier) | [`geometry_simplifier.html`](./geometry_simplifier.html) | Douglas-Peucker vertex reduction & interactive map preview |
| 25 | **Stress Calculator (Simple Edition)** | [Launch](https://agheysari.github.io/geotechnical-toolbox/stress_calculator_simple.html) | [Open](https://geotechsuite.com/tools/stress-calculator) | [`stress_calculator_simple.html`](./stress_calculator_simple.html) | Lightweight single-point Boussinesq & Westergaard solver |
| 26 | **AASHTO Flexible Pavement Design** | [Launch](https://agheysari.github.io/geotechnical-toolbox/flexible_pavement.html) | [Open](https://geotechsuite.com/tools/flexible-pavement) | [`flexible_pavement.html`](./flexible_pavement.html) | Calculate required Structural Number (SN) using AASHTO 1993 |
| 27 | **AASHTO Rigid Pavement Design** | [Launch](https://agheysari.github.io/geotechnical-toolbox/rigid_pavement.html) | [Open](https://geotechsuite.com/tools/rigid-pavement) | [`rigid_pavement.html`](./rigid_pavement.html) | Calculate required concrete slab thickness (D) using AASHTO 1993 |
| 28 | **ESAL Calculator** | [Launch](https://agheysari.github.io/geotechnical-toolbox/esal_calculator.html) | [Open](https://geotechsuite.com/tools/esal-calculator) | [`esal_calculator.html`](./esal_calculator.html) | Estimate cumulative traffic loading (W18) over pavement design life |
| 29 | **Atterberg Limits & Flow Curve** | [Launch](https://agheysari.github.io/geotechnical-toolbox/atterberg_limits.html) | [Open](https://geotechsuite.com/tools/atterberg-limits) | [`atterberg_limits.html`](./atterberg_limits.html) | Liquid limit flow curve (semi-log regression), flow index, PI and LI |
| 30 | **Mohr-Coulomb Failure Envelope** | [Launch](https://agheysari.github.io/geotechnical-toolbox/mohr_coulomb_analyzer.html) | [Open](https://geotechsuite.com/tools/mohr-coulomb-analyzer) | [`mohr_coulomb_analyzer.html`](./mohr_coulomb_analyzer.html) | Triaxial c' and φ' by regression on σ1-σ3, Mohr circles |
| 31 | **SPT N-Value Correction** | [Launch](https://agheysari.github.io/geotechnical-toolbox/spt_correction.html) | [Open](https://geotechsuite.com/tools/spt-correction) | [`spt_correction.html`](./spt_correction.html) | N60 and (N1)60: overburden (Liao & Whitman), energy, rod length, borehole, sampler |
| 32 | **CBR & Subgrade Correlations** | [Launch](https://agheysari.github.io/geotechnical-toolbox/cbr_correlations.html) | [Open](https://geotechsuite.com/tools/cbr-correlations) | [`cbr_correlations.html`](./cbr_correlations.html) | DCP to CBR (USACE), resilient modulus (AASHTO 1993, MEPDG), subgrade modulus k |
| 33 | **Drawdown Analyzer (Pumping Test)** | [Launch](https://agheysari.github.io/geotechnical-toolbox/pumping_test.html) | [Open](https://geotechsuite.com/tools/pumping-test) | [`pumping_test.html`](./pumping_test.html) | Cooper-Jacob straight-line transmissivity and storativity |
| 34 | **RQD & Core Recovery Log** | [Launch](https://agheysari.github.io/geotechnical-toolbox/rqd_core_recovery.html) | [Open](https://geotechsuite.com/tools/rqd-core-recovery) | [`rqd_core_recovery.html`](./rqd_core_recovery.html) | Rock Quality Designation and total core recovery from core run lengths |
| 35 | **Stereonet Plotter** | [Launch](https://agheysari.github.io/geotechnical-toolbox/stereonet_plotter.html) | [Open](https://geotechsuite.com/tools/stereonet-plotter) | [`stereonet_plotter.html`](./stereonet_plotter.html) | Kinematic stereonet of dip / dip direction structural data |
| 36 | **Sheet Pile Wall Design** | [Launch](https://agheysari.github.io/geotechnical-toolbox/sheet_pile_wall.html) | [Open](https://geotechsuite.com/tools/sheet-pile-wall) | [`sheet_pile_wall.html`](./sheet_pile_wall.html) | Cantilever (simplified method), anchored free and fixed earth support (Blum), layered c'-φ' soil, hydrostatic or seepage water, moment and section modulus |
| 37 | **Seismic Earth Pressure (Mononobe-Okabe)** | [Launch](https://agheysari.github.io/geotechnical-toolbox/seismic_earth_pressure.html) | [Open](https://geotechsuite.com/tools/seismic-earth-pressure) | [`seismic_earth_pressure.html`](./seismic_earth_pressure.html) | K_AE / K_PE with wall friction, slope and batter, Seed & Whitman dynamic increment, submerged backfill, critical wedge |
| 38 | **Geotechnical Unit Converter** | [Launch](https://agheysari.github.io/geotechnical-toolbox/unit_converter.html) | [Open](https://geotechsuite.com/tools/unit-converter) | [`unit_converter.html`](./unit_converter.html) | Pressure, unit weight, density, hydraulic conductivity, intrinsic permeability, cv, force, line load, moment, subgrade modulus, flow, slope and more |

---

## Disclaimer

> **These tools are for preliminary estimation, screening, educational and verification purposes
> only.**
>
> Geotechnical engineering involves site-specific ground conditions, stratigraphy, soil-structure
> interaction and subsurface uncertainty. All results, methods and charts produced by these
> calculators **must be reviewed and validated by a licensed Professional Engineer**
> before use in final design, construction documents, or safety-critical decisions.
>
> The author assumes no liability for errors, omissions, or damages arising from the use or
> interpretation of these calculators.

---

## Support

These tools are free and open-source. If they save you time on a project or in the classroom, you
can buy me a coffee. Entirely optional, and never required to use anything here.

<a href="https://buymeacoffee.com/agheysari"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy me a coffee" height="45"></a>

---

## 📄 License

Released under the [GNU General Public License v3.0](LICENSE).
