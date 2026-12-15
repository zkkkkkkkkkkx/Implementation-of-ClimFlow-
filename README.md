# ClimFlow: From Prediction to Discovery

Official implementation of the AAAI 2027 paper:

**From Prediction to Discovery: Learning Climate Teleconnections with Graph-Guided State Space Models**

## 🔍 Overview

ClimFlow is a physics-guided deep learning framework for
global climate forecasting and teleconnection discovery.

Existing climate forecasting models primarily focus on
predictive accuracy, while the underlying long-range
interactions between geographically distant regions
remain difficult to characterize.

ClimFlow integrates geographical proximity and atmospheric
moisture transport into a graph-guided state space model,
capturing both local climate dynamics and long-range
interregional dependencies. Beyond forecasting, ClimFlow
employs counterfactual perturbations to quantify directional
climate responses and investigate potential cascading
teleconnection pathways.

## 🏗️ Framework

<!-- Insert the framework figure here -->

💡 **Key idea:** Moving beyond climate prediction towards
the discovery of physically meaningful climate teleconnections.

## ✨ Highlights

- 🌍 **Global Climate Forecasting:** Predict monthly
  temperature (T2M) and vapor pressure deficit (VPD)
  anomalies across 46 IPCC AR6 land regions.

- 🕸️ **Physics-Guided Graph Modeling:** Integrate
  geographical proximity and atmospheric moisture
  transport to characterize complementary spatial
  dependencies.

- 🔄 **Graph-Guided State Space Modeling:** Incorporate
  graph-informed sequentialization into state space
  models to capture complex spatiotemporal dependencies.

- ⚙️ **Adaptive Dual-Graph Fusion:** Dynamically integrate
  geographical and atmospheric transport representations
  for climate forecasting.

- 🔎 **Climate Teleconnection Discovery:** Quantify
  directional climate responses through counterfactual
  perturbations of regional climate variables.

- 🌐 **Cascading Pathway Analysis:** Investigate how
  climate perturbations may propagate through
  intermediate regions and influence distant regions.

## 📊 Datasets

- ERA5: Meteorological and land surface variables.
- GIMMS LAI: Vegetation dynamics.
- UTrack: Atmospheric moisture transport.
- IPCC AR6: Regional spatial aggregation.

The dataset covers 46 global land regions from 1981 to 2021.

## 📝 Citation

If you find our work useful, please cite:

    @inproceedings{zhang2027climflow,
      title={From Prediction to Discovery: Learning Climate
             Teleconnections with Graph-Guided State Space Models},
      author={Zhang, Kexuan and Huang, Feini and
              Frazzetto, Paolo and Camps-Valls, Gustau and
              Tang, Yang and Kurths, Juergen},
      booktitle={Proceedings of the AAAI Conference
                 on Artificial Intelligence},
      year={2027}
    }