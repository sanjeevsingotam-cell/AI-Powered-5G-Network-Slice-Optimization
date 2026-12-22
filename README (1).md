# AI-Powered 5G Network Slice Performance Prediction and Intelligent Resource Optimization

Amrita Vishwa Vidyapeetham, Coimbatore. Team 7.

| Name | Roll Number | Area of ownership |
| --- | --- | --- |
| Pranav Senthil | CB.AI.U4AIM25047 | Dataset reading, flow and hop tables, features, train / validate / test split |
| Rajneesh Samala | CB.AI.U4AIM25033 | Models: formula baseline, Random Forest, gradient boosting, GNN, error tables |
| Sanjeev Singotam | CB.AI.U4AIM25039 | Flask server, website pages, SLA break detection |
| Srivatsav Reddy | CB.AI.U4AIM25019 | Website, weekly updates, report and coordination |

## Problem

A 5G network is split into slices for different jobs: eMBB (fast video and downloads), URLLC (very quick and reliable, such as control signals) and mIoT (many small sensors). Each slice has a promise, called an SLA, such as a maximum delay or a maximum packet loss. When traffic grows, some slices break their promise. This project trains AI models to predict delay, packet loss and jitter for every flow, warns when a slice will break its limit, and (in the second phase) suggests better bandwidth and queue settings and checks them in a simulator.

## Papers and data

| Role | Paper |
| --- | --- |
| Base paper | Farreras et al., "GNNetSlice: A GNN-based performance model to support network slicing in B5G networks", Computer Communications, vol. 232, 108044, 2025. https://doi.org/10.1016/j.comcom.2025.108044 |
| Supporting (GNN for network performance) | Rusek et al., "RouteNet: Leveraging Graph Neural Networks for Network Modeling and Optimization in SDN", IEEE JSAC, 2020. https://doi.org/10.1109/JSAC.2020.3000405 |
| Supporting (digital twin) | Wang et al., "A Graph Neural Network-Based Digital Twin for Network Slicing Management", IEEE Transactions on Industrial Informatics, 2022. https://doi.org/10.1109/TII.2020.3047843 |
| Background (survey) | Phyu et al., "Machine Learning in Network Slicing: A Survey", IEEE Access, 2023. https://doi.org/10.1109/ACCESS.2023.3267985 |
| Dataset | GNNetSlice dataset on Zenodo, https://doi.org/10.5281/zenodo.10610616 |

The dataset is simulated. It is not data from a real 5G network.

## Phases

| Phase | Goal | Dates |
| --- | --- | --- |
| Mid review | Predict delay, loss and jitter. Detect SLA breaks. Show five website pages | Weeks 1 to 7, review 1 to 7 Feb 2027 |
| Final review | Improve the models, find bottlenecks, build the digital twin, optimise settings, verify and explain | Weeks 8 to 12, review about 8 to 14 Mar 2027 |

## Models

1. Formula baseline (a plain queue formula, no learning)
2. Random Forest
3. Gradient boosting
4. Sensible (monotone) gradient boosting
5. Simple GNN (graph neural network)
6. Final phase: deeper GNN, XGBoost, differential-evolution optimiser, digital twin

Scores are reported together: MAE, R² and SMAPE, overall and per slice, with the paper's number next to ours. Tuning is done on the validation networks only. The test networks are scored once at the end.

## Repository layout

| Folder | Contents |
| --- | --- |
| `data/` | Notes on getting the dataset (the raw files are not stored in Git) |
| `features/` | Flow table, hop table and the 18 features |
| `models/` | Baseline, Random Forest, gradient boosting, sensible boosting |
| `gnn/` | Graph neural network code |
| `sla/` | SLA limits and break detection |
| `server/` | Flask server |
| `frontend/` | Website pages |
| `results/` | Error tables, plots and result files |
| `docs/weekly-log/` | One progress file per week |
| `docs/papers/` | Paper notes |

## Setup

Python 3.11 or 3.12 is the safest choice.

```
python -m pip install -r requirements.txt
python run.py
```

The dataset and the big model files (the Random Forest file is over 1 GB) are not stored in this repo. See `data/README.md` for how to download the dataset.

## Progress

See [docs/weekly-log/](docs/weekly-log/). It is updated every week.
