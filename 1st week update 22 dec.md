# Team 7, update 1

## Summary

This week we studied the problem and the base paper, chose our approach, planned the whole project and set up the GitHub repository. We have not trained any model yet. Coding starts with the data in update 2.

## 1. Understanding the problem

- A 5G network is split into slices. We work with three: eMBB (fast video and downloads), URLLC (very quick and reliable, such as control signals) and mIoT (many small sensors).
- Each slice has a promise, called an SLA, with limits on delay and packet loss. In the dataset these are about 10 ms and 10% loss for eMBB, 0.5 ms and 0.001% loss for URLLC, and 10 s and 1% loss for mIoT. The dataset has no jitter limit, so we predict jitter but do not check it against a limit.
- When traffic grows, queues build up and some flows break their limits. Operators need to know this before it happens. Queueing-theory formulas are too simple for this, and simulators are too slow.
- Our goal: train AI models to predict delay, packet loss and jitter for every flow, then warn when a flow will break its limit.

## 2. The base paper and the dataset

- Base paper: GNNetSlice (Farreras et al., Computer Communications 2025). It uses a graph neural network (GNN) to predict the performance of network slices in the core and transport network.
- Dataset: the public GNNetSlice dataset on Zenodo. It holds 7,900 simulated networks in 79 files. It is simulated data, not measurements from a real 5G network, and we will say so in every report.
- Why a GNN: a network is a graph of links and flows. A GNN passes information along that graph, so it can learn how flows sharing a link affect each other.

## 3. Reading

We found and read the abstracts of three supporting papers:
- RouteNet (Rusek 2020): the GNN idea that GNNetSlice builds on.
- A GNN-based digital twin for network slicing (Wang 2022): supports our final review phase.
- A survey of machine learning in network slicing (Phyu 2023): background for the report.

We have read these abstracts only. We will read the methods before quoting any number from them.

## 4. Plan and design

- Mid review: predict delay, loss and jitter, and detect SLA breaks.
- Final review: improve the models, find bottlenecks, build a digital twin, optimise the settings and check them in the twin.
- Models for the mid review: a formula baseline, Random Forest, gradient boosting, sensible (monotone) gradient boosting and a simple GNN.
- Scores: MAE, R² and SMAPE together, with the paper's number next to ours. We tune on the validation networks and score the test networks once at the end.
- Data plan: 30 networks from each of the 79 files, which gives 2,370 networks. We split by whole network into 2,054 train, 237 validate and 79 test, so the test networks are never seen in training.
- Website plan: five pages for the mid review. They are Network overview, AI prediction center, SLA monitoring, Model performance and How it works.
- Weekly plan: 12 updates, one per week, with the dates and the task for each.

## 5. Repository

- Created the GitHub repo with a README (problem, papers, phases, models and folder layout) and the `docs/weekly-log/` folder for these updates.
- Agreed who owns which area: data and features, models, server and website, and report and coordination.

## Problem

No blocker yet, but we expect one. The dataset is large (79 result files), and the authors' reader keeps every network it opens in memory, so we cannot load everything at once. We plan to read 30 networks from each file, which gives 2,370 networks. We will check the memory use on our laptops next week.

## Next week

- Install Python and the libraries, download the GNNetSlice dataset from Zenodo, and run `week1/week1_one_network.py` to open one network and count its nodes, links, flows and slices.
- Read 2,370 networks (30 per file) into a flow table and a hop table, and make the 2,054 / 237 / 79 split. Led by Pranav.
