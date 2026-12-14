# ChainShield AI
### Supply Chain Collapse Prediction & Network Resilience Intelligence

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-XGBoost-orange)
![Graph Theory](https://img.shields.io/badge/Graph%20Theory-NetworkX-green)
![Optimization](https://img.shields.io/badge/Optimization-Dynamic%20Programming-purple)
![Platform](https://img.shields.io/badge/Platform-Google%20Colab-yellow)
![Challenge](https://img.shields.io/badge/Daily%20Data%20Science-Day%2032-black)

> Predict disruptions. Understand systemic dependencies. Optimize resilience.

## 1. Project Overview

ChainShield AI is an advanced supply chain intelligence research system designed to investigate operational disruptions, cascading network failures, financial exposure and strategic resilience.

The project integrates machine learning, graph theory, statistical modelling, Monte Carlo simulation, Gaussian copulas and dynamic programming into a unified analytical framework.

Unlike conventional supplier risk prediction systems that evaluate suppliers individually, ChainShield AI investigates how interconnected failures propagate across suppliers, factories, warehouses, distributors and markets.

The system extends beyond predictive analytics by evaluating alternative sourcing strategies, budget-constrained protection portfolios and operational recovery mechanisms.

Developed as Day 32 of the Daily Data Science Challenge.

---

## 2. Real-World Problem

Modern supply chains operate through highly interconnected global networks. A disruption affecting a single critical supplier can create downstream consequences across multiple industries.

Organizations face several operational challenges:

- Unexpected supplier failures.
- Excessive single-source dependency.
- Manufacturing and transportation disruptions.
- Inventory shortages and production delays.
- Correlated regional and industry-level disruptions.
- Limited budgets for risk mitigation.
- Difficulty identifying structurally critical dependencies.
- Uncertainty surrounding financial exposure and recovery duration.

ChainShield AI investigates these challenges through a reproducible synthetic supply chain environment.

The objective is not simply to predict whether a supplier will fail, but to understand the potential system-wide consequences and evaluate strategies for reducing operational vulnerability.

---

## 3. Project Scale

| Component | Specification |
|---|---|
| Development phases | 3 |
| Synthetic observations | 12,000 |
| Supplier profiles | 100 |
| Supply chain entities | 180 |
| Machine learning algorithms | 3 |
| Analytical visualizations | 27 |
| DSA algorithms | 3 |
| Baseline Monte Carlo simulations | 600 |
| Correlation scenario simulations | 1,500 |
| Bootstrap iterations | 2,500 configured across phases |
| Network architecture | Multi-tier directed graph |
| Development environment | Google Colab |
| Dataset generation | Integrated and reproducible |

These specifications describe the implemented experimental configuration. Actual evaluation metrics and simulation outcomes are recorded in the generated research reports.

---

## 4. System Architecture

```mermaid
flowchart TD
    A[Synthetic Supply Chain Dataset] --> B[Feature Engineering]
    B --> C[Machine Learning Risk Engine]
    C --> D[Supplier Risk Intelligence]
    D --> E[Supply Chain Digital Twin]
    E --> F[Graph Intelligence]
    E --> G[Monte Carlo Simulation]
    F --> H[Critical Connection Detection]
    G --> I[Cascading Failure Analysis]
    H --> J[Resilience Optimization]
    I --> J
    J --> K[Budget-Constrained Investment]
    K --> L[Correlated Disruption Modelling]
    L --> M[Systemic Stress Testing]
    M --> N[Operational Recovery Analysis]
    N --> O[Strategic Research Reports]
```

---

## 5. Development Phases

### Phase 1 — Predictive and Network Intelligence

The first phase establishes the foundational supply chain intelligence system.

Key implementations:

- Synthetic supplier dataset generation.
- Exploratory data analysis.
- Feature engineering.
- Supplier-level grouped model evaluation.
- Machine learning model comparison.
- Permutation feature importance.
- Supplier disruption probability estimation.
- Multi-tier supply chain digital twin.
- Critical connection and articulation point detection.
- Monte Carlo cascading failure simulation.
- Financial exposure analysis.
- Scenario-based stress testing.
- Executive analytical dashboard.

### Phase 2 — Prescriptive Intelligence and Optimization

The second phase investigates how organizations can allocate limited resources to improve network resilience.

Key implementations:

- Protection investment intelligence.
- Budget-constrained resource allocation.
- Dynamic programming optimization.
- Random and greedy strategy benchmarking.
- Alternative supply connection identification.
- Network redundancy analysis.
- Budget sensitivity analysis.
- Bootstrap confidence intervals.
- Three-dimensional vulnerability modelling.
- Dependency-aware operational recovery simulation.

### Phase 3 — Research-Grade Systemic Intelligence

The final phase introduces advanced statistical validation and correlated disruption modelling.

Key implementations:

- Disjoint supplier-level training, validation and testing.
- Validation-based model selection.
- Isotonic probability calibration.
- Supplier-cluster bootstrap uncertainty estimation.
- Gaussian copula-based correlated failures.
- Global, regional and industry risk factors.
- Extreme financial exposure analysis.
- Targeted network stress testing.
- Systemic collapse threshold analysis.
- Disjoint Set Union-based connectivity restoration.
- Final research intelligence dashboard.

---

## 6. Dataset and Feature Engineering

The dataset is generated programmatically using controlled probability distributions and reproducible random seeds.

No external dataset download is required.

### Primary Features

| Feature | Description |
|---|---|
| Delivery delay | Supplier delivery delays in days |
| Financial health | Simulated financial stability |
| Supplier reliability | Historical operational reliability |
| Inventory days | Available inventory coverage |
| Geopolitical risk | Regional disruption exposure |
| Weather risk | Environmental disruption exposure |
| Transport cost index | Transportation cost pressure |
| Demand volatility | Variability in market demand |
| Quality defect rate | Product quality risk |
| Capacity utilization | Production capacity pressure |
| Single-source dependency | Dependence on limited suppliers |
| Alternative suppliers | Availability of alternative sourcing |
| Lead time | Expected procurement duration |
| Cyber risk | Digital infrastructure exposure |
| Energy cost index | Energy-related operational pressure |

### Engineered Features

**Inventory Buffer Ratio**

```text
Inventory Buffer Ratio = Inventory Days / Lead Time
```

**Operational Pressure**

```text
Operational Pressure = Capacity Utilization × (1 + Demand Volatility)
```

**Dependency Pressure**

```text
Dependency Pressure = Single Source Dependency / (1 + Alternative Suppliers)
```

### Prediction Target

```text
0 = No disruption
1 = Supplier disruption
```

The target variable is generated through a probabilistic synthetic risk model.

---

## 7. Machine Learning Framework

Three classification algorithms are evaluated.

| Algorithm | Purpose |
|---|---|
| Logistic Regression | Interpretable statistical baseline |
| Random Forest | Nonlinear ensemble classification |
| XGBoost | Gradient-boosted disruption prediction |

### Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Average Precision
- Brier Score
- Precision-Recall Curve
- Confusion Matrix
- Probability Calibration Curve

Phase 3 uses a supplier-level grouped split to separate training, validation and test suppliers.

Model selection and decision threshold optimization are performed using validation data. The final test partition is used for subsequent performance evaluation.

Isotonic regression is applied to investigate probability calibration, while supplier-cluster bootstrap sampling estimates performance uncertainty.

---

## 8. Supply Chain Digital Twin

The supply chain is represented as a directed graph.

```text
Suppliers
    ↓
Factories
    ↓
Warehouses
    ↓
Distributors
    ↓
Markets
```

### Network Composition

| Entity | Count |
|---|---:|
| Suppliers | 100 |
| Factories | 25 |
| Warehouses | 20 |
| Distributors | 25 |
| Markets | 10 |
| Total | 180 |

Each network entity contains attributes such as:

- Failure probability.
- Daily economic value.
- Estimated recovery duration.
- Entity classification.

Each network connection contains:

- Dependency strength.
- Supply capacity.
- Transportation duration.

The graph supports structural vulnerability analysis and directed cascading failure simulations.

---

## 9. Graph Intelligence

ChainShield AI evaluates network vulnerability using multiple graph-theoretic techniques.

### Structural Intelligence

- Degree centrality.
- Betweenness centrality.
- Articulation point detection.
- Critical connection detection.
- Connected component analysis.
- Downstream dependency analysis.

### Systemic Risk Scoring

The composite systemic risk score combines:

```text
Systemic Risk Score =
    35% Failure Probability
  + 20% Normalized Betweenness Centrality
  + 25% Normalized Downstream Economic Exposure
  + 10% Articulation Point Indicator
  + 10% Critical Connection Indicator
```

The weights are illustrative research assumptions rather than empirically optimized parameters.

---

## 10. Monte Carlo Cascading Failure Simulation

The simulation engine generates repeated disruption scenarios to investigate how failures propagate across the supply chain.

The process consists of:

1. Generate initial entity failures using disruption probabilities.
2. Calculate lost upstream supply capacity.
3. Compare lost capacity against operational tolerance.
4. Propagate failures to dependent entities.
5. Repeat until no additional failures occur.
6. Calculate network disruption and gross financial exposure.

### Simulation Outputs

- Initial failures.
- Cascading failures.
- Total failed entities.
- Market disruptions.
- Propagation rounds.
- Network failure percentage.
- Gross financial exposure.

The framework evaluates multiple external shock intensities, ranging from normal operations to extreme synthetic global disruptions.

---

## 11. Correlated Disruption Modelling

Independent failure assumptions may underestimate the variability and extreme consequences of interconnected disruptions.

ChainShield AI introduces a Gaussian latent-factor model to represent shared risk factors.

```text
Latent Risk =
    Global Risk Factor
  + Country Risk Factor
  + Industry Risk Factor
  + Entity-Specific Risk Factor
```

The latent Gaussian variables are transformed into correlated uniform random draws using the normal cumulative distribution function.

Three scenarios are investigated:

- Independent failures.
- Moderate correlation.
- High correlation.

The research compares average network failure, exposure variability, extreme exposure percentiles and systemic collapse frequency.

The correlation parameters are synthetic experimental assumptions.

---

## 12. Financial Exposure Intelligence

The project evaluates simulated gross economic exposure through:

- Mean and median exposure.
- Standard deviation.
- 95th percentile exposure.
- 99th percentile exposure.
- Conditional tail exposure.
- Maximum simulated exposure.
- Estimated exposure reduction.
- Gross benefit-cost ratio.

The financial exposure metric is calculated using simulated entity-level economic values and recovery durations.

These values represent modelled gross exposure rather than verified accounting losses or realized financial profit.

---

## 13. DSA Problem 1 — Critical Connections in a Network

**Problem:** LeetCode 1192 — Critical Connections in a Network

**Difficulty:** Hard

**Algorithm:** Tarjan's Bridge-Finding Algorithm

### Problem Statement

Given an undirected network containing vertices and connections, identify every connection whose removal increases the number of connected components.

Such connections are known as bridges.

### Example

```python
n = 4
connections = [
    [0, 1],
    [1, 2],
    [2, 0],
    [1, 3]
]
```

Expected output:

```python
[[1, 3]]
```

Removing the connection between nodes 1 and 3 disconnects node 3 from the remaining network.

### Python Solution

```python
from typing import List

class Solution:

    def criticalConnections(
        self,
        n: int,
        connections: List[List[int]]
    ) -> List[List[int]]:

        graph = [[] for _ in range(n)]

        for u, v in connections:
            graph[u].append(v)
            graph[v].append(u)

        discovery = [-1] * n
        low = [-1] * n
        bridges = []
        timer = 0

        for start in range(n):

            if discovery[start] != -1:
                continue

            discovery[start] = low[start] = timer
            timer += 1

            stack = [(start, -1, 0)]

            while stack:

                node, parent, index = stack[-1]

                if index < len(graph[node]):

                    neighbor = graph[node][index]

                    stack[-1] = (
                        node, parent, index + 1
                    )

                    if neighbor == parent:
                        continue

                    if discovery[neighbor] == -1:

                        discovery[neighbor] = timer
                        low[neighbor] = timer
                        timer += 1

                        stack.append(
                            (neighbor, node, 0)
                        )

                    else:

                        low[node] = min(
                            low[node],
                            discovery[neighbor]
                        )

                else:

                    stack.pop()

                    if parent != -1:

                        low[parent] = min(
                            low[parent],
                            low[node]
                        )

                        if low[node] > discovery[parent]:

                            bridges.append(
                                [parent, node]
                            )

        return bridges
```

### Algorithm Explanation

The algorithm maintains two values for each vertex:

- `discovery[u]`: The time at which vertex `u` is first discovered.
- `low[u]`: The earliest discovery time reachable from its DFS subtree through permitted tree and back edges.

An edge is a bridge when:

```text
low[v] > discovery[u]
```

The condition indicates that the DFS subtree rooted at `v` has no alternative connection to `u` or its ancestors.

### Complexity Analysis

| Parameter | Complexity |
|---|---|
| Time complexity | O(V + E) |
| Auxiliary space | O(V) |
| Total space including adjacency list | O(V + E) |

The iterative implementation above avoids Python recursion-depth limitations. The original project notebook uses the recursive version on its smaller simulated network.

### Real-World Application

The algorithm identifies structurally critical connections in the undirected projection of the supply chain graph.

Directed operational dependencies are evaluated separately using the cascading failure engine.

Problem link: https://leetcode.com/problems/critical-connections-in-a-network/

---

## 14. DSA Problem 2 — 0/1 Knapsack

**Algorithm:** Dynamic Programming

### Problem Statement

Given a collection of supply chain entities, each with a protection cost and estimated benefit, select the combination that maximizes total estimated benefit without exceeding the available investment budget.

### Example

```python
costs = [10, 20, 30]
benefits = [60, 100, 120]
budget = 50
```

Expected output:

```python
220
```

The optimal combination selects the second and third entities.

### Python Solution

```python
def knapsack(weights, values, capacity):

    dp = [0] * (capacity + 1)

    for weight, value in zip(weights, values):

        for budget in range(
            capacity,
            weight - 1,
            -1
        ):

            dp[budget] = max(
                dp[budget],
                dp[budget - weight] + value
            )

    return dp[capacity]


print(
    knapsack(
        [10, 20, 30],
        [60, 100, 120],
        50
    )
)
```

### Complexity Analysis

| Parameter | Complexity |
|---|---|
| Time complexity | O(N × B) |
| Space complexity | O(B) |

The space-optimized implementation above returns the maximum objective value. The project uses a two-dimensional dynamic programming table with O(N × B) space to reconstruct the selected investment portfolio.

### Real-World Application

ChainShield AI uses dynamic programming to identify protection portfolios under a fixed investment budget.

The optimization objective assumes additive estimated benefits. Joint portfolio effectiveness is subsequently evaluated through Monte Carlo simulation because interacting network failures can produce non-additive outcomes.

---

## 15. DSA Problem 3 — Number of Provinces

**Problem:** LeetCode 547 — Number of Provinces

**Difficulty:** Medium

**Algorithm:** Disjoint Set Union

### Problem Statement

Given an adjacency matrix representing connections between cities, determine the number of independent connected groups.

### Example

```python
isConnected = [
    [1, 1, 0],
    [1, 1, 0],
    [0, 0, 1]
]
```

Expected output:

```python
2
```

### Python Solution

```python
from typing import List

class Solution:

    def findCircleNum(
        self,
        isConnected: List[List[int]]
    ) -> int:

        n = len(isConnected)

        parent = list(range(n))
        size = [1] * n

        def find(x):

            while parent[x] != x:

                parent[x] = parent[parent[x]]
                x = parent[x]

            return x

        def union(a, b):

            a = find(a)
            b = find(b)

            if a == b:
                return False

            if size[a] < size[b]:
                a, b = b, a

            parent[b] = a
            size[a] += size[b]

            return True

        components = n

        for i in range(n):

            for j in range(i + 1, n):

                if isConnected[i][j]:

                    if union(i, j):
                        components -= 1

        return components
```

### Complexity Analysis

| Parameter | Complexity |
|---|---|
| Adjacency matrix implementation | O(N² α(N)) upper bound |
| Edge-list DSU implementation | O(V + E α(V)) |
| Auxiliary space | O(V) |

Here, α represents the inverse Ackermann function, which grows extremely slowly.

### Real-World Application

Disjoint Set Union is used to evaluate structural network fragmentation and incremental connectivity restoration.

The algorithm tracks connected components as entities are restored following a simulated disruption.

Problem link: https://leetcode.com/problems/number-of-provinces/

---

## 16. Research Experiments

| Experiment | Research Objective |
|---|---|
| Model comparison | Identify the strongest validation-performing classifier |
| Probability calibration | Evaluate predicted probability reliability |
| Supplier-cluster bootstrap | Estimate model performance uncertainty |
| Monte Carlo simulation | Quantify cascading disruption variability |
| Protection benchmarking | Compare alternative mitigation strategies |
| Budget sensitivity | Investigate investment efficiency |
| Network redesign | Evaluate alternative supply connections |
| Correlated failures | Investigate shared disruption mechanisms |
| Regional shock analysis | Evaluate synthetic regional vulnerabilities |
| Targeted stress testing | Compare targeted and random entity failures |
| Tipping-point analysis | Estimate systemic collapse thresholds |
| Recovery simulation | Investigate operational restoration |
| DSU restoration | Evaluate structural connectivity recovery |

---

## 17. Analytical Visualizations

### Executive Intelligence Dashboard

![Executive Dashboard](visualizations/10_executive_dashboard.png)

### Supply Chain Digital Twin

![Supply Chain Network](visualizations/05_supply_chain_digital_twin.png)

### Advanced Prescriptive Intelligence

![Advanced Dashboard](advanced_intelligence/08_advanced_executive_dashboard.png)

### Three-Dimensional Systemic Risk Landscape

![3D Risk Landscape](advanced_intelligence/06_3d_systemic_risk.png)

### Research Intelligence Dashboard

![Research Dashboard](research_lab/09_research_dashboard.png)

### Systemic Collapse Threshold

![Tipping Point Analysis](research_lab/07_systemic_tipping_points.png)

### Correlated Financial Exposure

![Correlated Exposure](research_lab/03_correlated_exposure_distribution.png)

---

## 18. Technology Stack

| Technology | Application |
|---|---|
| Python | Core development |
| NumPy | Numerical computation |
| Pandas | Data processing and analysis |
| Scikit-learn | Machine learning and calibration |
| XGBoost | Gradient boosting |
| NetworkX | Graph intelligence |
| SciPy | Statistical distributions |
| Matplotlib | Analytical visualizations |
| Seaborn | Statistical visualization |
| Joblib | Model serialization |
| Dynamic Programming | Investment optimization |
| Monte Carlo | Probabilistic simulation |
| Google Colab | Development environment |
| GitHub | Version control and documentation |

---

## 19. Repository Structure

```text
ChainShield-AI/
│
├── data/
│   ├── supply_chain_dataset.csv
│   ├── supplier_profiles.csv
│   ├── network_connections.csv
│   ├── network_entities.csv
│   └── supply_chain_network.graphml
│
├── dsa/
│   └── tarjan_algorithm.py
│
├── reports/
│   ├── model_comparison.csv
│   ├── supplier_risk_intelligence.csv
│   ├── critical_connections.csv
│   ├── systemic_network_risk.csv
│   ├── monte_carlo_simulation.csv
│   ├── stress_testing.csv
│   ├── financial_risk.json
│   ├── project_summary.json
│   └── research_findings.md
│
├── visualizations/
│
├── advanced_intelligence/
│   ├── knapsack_algorithm.py
│   ├── optimal_protection_portfolio.csv
│   ├── strategy_benchmarking.csv
│   ├── budget_sensitivity_analysis.csv
│   ├── operational_recovery_simulation.csv
│   └── advanced_research_findings.md
│
├── research_lab/
│   ├── independent_test_metrics.json
│   ├── model_bootstrap_uncertainty.csv
│   ├── correlated_risk_benchmark.csv
│   ├── regional_shock_intelligence.csv
│   ├── systemic_tipping_points.csv
│   ├── disjoint_set_union.py
│   ├── phase3_research_summary.json
│   └── research_paper_findings.md
│
├── ChainShield_AI_Day32.ipynb
├── ChainShield_AI_Phase2.ipynb
├── ChainShield_AI_Phase3.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

Large serialized models and optional visualizations may be excluded from the lightweight GitHub package. They can be regenerated by executing the notebooks.

---

## 20. Installation and Execution

### Install Dependencies

```bash
pip install numpy pandas scikit-learn xgboost networkx scipy matplotlib seaborn joblib nbformat
```

### Google Colab Execution

1. Open `ChainShield_AI_Day32.ipynb`.
2. Execute the complete Phase 1 implementation.
3. Execute the Phase 2 code in the same Colab runtime.
4. Execute the Phase 3 code in the same runtime.
5. Review the generated analytical reports.
6. Download the final GitHub package.

The implementation generates its synthetic dataset automatically.

No API keys, paid services or external dataset downloads are required.

---

## 21. Experimental Results

Actual experimental results are available in the following generated reports:

| Report | Location |
|---|---|
| Model comparison | `reports/model_comparison.csv` |
| Baseline project results | `reports/project_summary.json` |
| Financial exposure | `reports/financial_risk.json` |
| Investment optimization | `advanced_intelligence/advanced_project_summary.json` |
| Strategy benchmarking | `advanced_intelligence/strategy_benchmarking.csv` |
| Final model evaluation | `research_lab/independent_test_metrics.json` |
| Correlated risk analysis | `research_lab/correlated_risk_benchmark.csv` |
| Final research summary | `research_lab/phase3_research_summary.json` |

The project does not assume a predetermined model accuracy or guaranteed resilience improvement. All reported performance values are generated during execution.

---

## 22. Potential Industry Applications

ChainShield AI demonstrates analytical concepts relevant to:

- Automotive manufacturing.
- Semiconductor supply chains.
- Electric vehicle component procurement.
- Industrial logistics.
- Pharmaceutical distribution.
- Retail inventory management.
- Enterprise risk management.
- Manufacturing resource planning.
- Strategic procurement.
- Business continuity planning.

These represent potential application areas rather than validated commercial deployments.

---

## 23. Research Limitations

- The dataset, network topology and financial values are synthetic.
- Disruption relationships are generated through assumed probabilistic mechanisms.
- Correlation parameters are not estimated from historical supplier failures.
- Phase 3 uses disjoint supplier groups within its experiment, but the overall dataset was previously explored in earlier phases.
- Undirected graph connectivity does not guarantee directed operational supply feasibility.
- Alternative sourcing assumes compatible products and available capacity.
- Financial exposure may include overlapping economic activity across supply chain tiers.
- Investment benefits may interact and are not necessarily additive.
- Recovery simulations assume simplified repair durations and operational dependencies.
- Bootstrap intervals quantify sampling uncertainty rather than real-world predictive validity.

The project is intended as a research and educational prototype, not a production-validated commercial risk assessment system.

---

## 24. Future Enhancements

- Integration with real-world supplier and procurement datasets.
- Graph Neural Networks for dependency-aware risk prediction.
- Bayesian hierarchical disruption modelling.
- Time-dependent supply chain digital twins.
- Multi-objective procurement optimization.
- Reinforcement learning for adaptive mitigation.
- Inventory-aware operational simulation.
- Mixed-integer programming for alternative sourcing.
- Real-time model monitoring and drift detection.
- External validation against historical disruption events.

---

## 25. Skills Demonstrated

- Advanced Python programming.
- Machine learning engineering.
- Statistical modelling.
- Graph theory and network science.
- Data structures and algorithms.
- Dynamic programming.
- Probability calibration.
- Monte Carlo simulation.
- Correlated risk modelling.
- Financial exposure analytics.
- Mathematical optimization.
- Research methodology.
- Explainable machine learning.
- Reproducible analytical experimentation.

---

## 26. Conclusion

ChainShield AI demonstrates how machine learning, graph algorithms, probabilistic simulation and mathematical optimization can be integrated into a comprehensive supply chain intelligence framework.

The project progresses from individual supplier disruption prediction to systemic network analysis, strategic investment optimization and correlated global risk modelling.

By incorporating predictive, prescriptive and probabilistic intelligence, ChainShield AI explores how data science can support more informed operational resilience decisions.

The central research objective is to understand not only which entities may fail, but also how those failures propagate, which dependencies matter most and how limited resources can be allocated to reduce vulnerability.

---

## Author

**Aditya Dhage**

Data Science & Artificial Intelligence



**Project:** ChainShield AI

**Domain:** Supply Chain Intelligence | Machine Learning | Graph Theory | Operations Research | DSA

---

*Turning interconnected data into actionable resilience intelligence.*

  unleash the unlimit
