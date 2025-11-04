# 🌊 Navier–Stokes–Inspired Quantitative Market Model  
### _A Fluid Dynamics Analogy for Financial Market Behavior_  

---

## 🚀 Overview  

This project presents a **quantitative market model** inspired by the **Navier–Stokes equations** — the fundamental laws governing fluid motion.  
By mapping **financial variables** to **physical analogues**, it explores how **market dynamics**, **liquidity**, and **sentiment shocks** evolve over time — similar to turbulence, viscosity, and external forces in fluid systems.  

The framework simulates and visualizes:
- Market “flow” using price velocity and sentiment forces  
- Turbulence and shock propagation through asset networks  
- Systemic stability using a market analog of the **Reynolds number**  

This work bridges **data science**, **quantitative finance**, and **complex systems modeling**, providing a fresh perspective on market behavior using tools from **mathematical physics**.  

---

## 🧠 Conceptual Mapping

| **Physics (Fluid Mechanics)** | **Finance Analogy** | **Meaning** |
|----------------|------------------|------------------|
| Velocity (v) | Price Returns | Speed of price change |
| Viscosity (μ) | Liquidity / Volatility Inverse | Resistance to movement |
| External Force (Fₑₓₜ) | Market Sentiment | Momentum injected by sentiment or news |
| Reynolds Number (Re) | Market Turbulence Index | Flow regime (calm → chaotic) |
| Diffusion | Risk Contagion | Shock spread across correlated assets |

---

## 🏗️ Project Workflow

| **Block** | **Description** |
|------------|-----------------|
| **1. Setup** | Imports, reproducibility, and environment setup |
| **2. Data Acquisition** | Downloads 8 major S&P 500 tickers via Stooq API |
| **3. Feature Engineering** | Computes price velocity, sentiment forces, and synthetic viscosity |
| **4. Navier–Stokes Simulation** | Simulates market velocity dynamics using a fluid-inspired update rule |
| **5. Turbulence & Diffusion Analysis** | Visualizes volatility waves and sentiment shock propagation |
| **6. Market Reynolds Number** | Quantifies turbulence and classifies flow regimes |
| **7. Model Evaluation** | Compares simulated vs actual dynamics (correlation, RMSE, R²) |
| **8. Network Construction** | Builds correlation-based market flow network |
| **9–10. Shock Diffusion Simulation** | Simulates and animates sentiment shock spreading across assets |
| **11. Sensitivity Analysis** | Identifies major transmitters and absorbers of shocks |

---

## 📊 Key Insights

- **High-volatility assets (e.g., NVDA)** act as **shock transmitters**, amplifying systemic risk.  
- **Low-volatility, stable assets (e.g., JNJ)** serve as **shock absorbers**, dampening volatility waves.  
- The **Market Reynolds Number** serves as a novel turbulence indicator, distinguishing between **laminar (stable)** and **turbulent (unstable)** market phases.  
- Demonstrates a **data-driven analogy** between market microstructure and **nonlinear fluid flow equations**.  

---

## 🧩 Technologies Used

- **Python Libraries:**  
  `pandas`, `numpy`, `matplotlib`, `seaborn`, `pandas_datareader`, `networkx`, `scikit-learn`, `matplotlib.animation`
- **Data Source:** [Stooq Market Data API](https://stooq.com)
- **Visualization:** Seaborn heatmaps, dynamic network graphs, and flow field animations  

---

## 📈 Sample Outputs

### 🔹 Market Flow Simulation
Simulated vs actual price velocity dynamics mapped through Navier–Stokes analogues.  

### 🔹 Turbulence Visualization
Heatmaps showing volatility diffusion and turbulence build-up over time.  

### 🔹 Network Shock Diffusion
Visual propagation of sentiment shocks through a correlation-weighted financial network.  

### 🔹 Shock Sensitivity Analysis
Identifies assets that **transmit or absorb** systemic shocks most effectively.  

---

## 💡 Research & Quantitative Relevance

This model aligns with themes in:
- **Quantitative Finance** – nonlinear dynamics, volatility modeling, systemic risk  
- **Data Science** – multivariate time series analysis, graph modeling  
- **Computational Physics** – fluid analogies in stochastic systems  
- **Machine Learning for Finance** – simulation-based approaches to behavioral modeling  

The approach demonstrates strong cross-domain reasoning, bridging **statistical learning**, **market microstructure**, and **theoretical modeling** — ideal for roles in **quant research, financial engineering, or risk analytics**.  

---

## ⚙️ Installation & Usage

```bash
git clone https://github.com/Kluxuva/-Navier-Stokes-inspired-quantitative-model.git
cd -Navier-Stokes-inspired-quantitative-model
pip install -r requirements.txt
python main.py
```

> _Ensure internet access for Stooq API calls when running the notebook._

---

## 📜 License  
MIT License © 2025 — **Kluxuva**  

---

## 🧭 Author  
**Kluxuva**  
Quantitative Research | Data Science | Market Systems Modeling  
📫 [GitHub](https://github.com/Kluxuva)
