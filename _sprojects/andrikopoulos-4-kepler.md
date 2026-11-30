---
archived: false
status: "Available"
category: Software & Architecture Analytics Projects
is_group: false
keywords:
- Cloud Computing
- Carbon Footprint
- Open Source Software
posted: 2026-11-30
description: 
contact:
  header: Supervisor(s)
  members:
  - v.andrikopoulos@rug.nl
  - binh.tran@rug.nl
title: Train VM Power Models for incorporation into Kepler (in collaboration with CERN)
types:
- MSc
- MSc Int
---

*Goal*: This project aims to address the issues with the power modeling of Kepler by (re)training appropriate VM models as discussed in the project’s [issue tracker](https://github.com/sustainable-computing-io/kepler/issues/2596). 

*Background*: VMs do not allow for the use of hardware- or performance-counter based tools such as RAPL for measuring power draw during software execution. Observability solutions such as Kepler rely on modelling rather than measuring power draw as a result, see for example [Amaral et al.](https://ieeexplore.ieee.org/abstract/document/10254956/) The recent re-architecting of Kepler requires the training of (new) such models for virtualized environments, as discussed also in this [recent blog post](https://www.cncf.io/blog/2026/06/30/kepler-re-architected-improved-power-accuracy-and-a-community-call-to-action/) and the [release notes](https://sustainable-computing.io/blog/kepler-0-10-rewrite/) for the last version of Kepler.

*Description*: The project is meant to combine the approach discussed in [Amaral et al.](https://ieeexplore.ieee.org/abstract/document/10254956/) and [Choochotkaew et al.](https://arxiv.org/abs/2407.00878) with the techniques developed and lessons learned while developing KubeWatt [Pijnacker et al.](https://ieeexplore.ieee.org/abstract/document/11179878/) to develop new power models for Kepler to use. These models are to be trained on data collected through controlled experiments on a number of predefined hardware configurations representing typical use cases. 

The CERN institute will provide access to a number of hardware solutions and the instrumentation required for collecting power draw data directly from them. This data are then to be used to train the models and act as ground truth for validating them.

*Profile*: The project requires familiarity with a. basic and advanced machine learning techniques as discussed e.g. in the Introduction to Data Science and similar courses, b. cloud-native architectures (e.g. Cloud-computing and Cloud-based Applications course), and c. processes for setting up empirical performance analysis as covered by e.g. the Performance Engineering course. 

The project is available as both a Master’s thesis or a Research Internship project; in the latter case the self-tuning part of the model will need to be scoped separately as e.g. a different internship project. 

