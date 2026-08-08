# Yuanyuan(Chloe) Wang
**Senior AI/ML Applied Scientist | AI Solutions Architect**

I focus on model architecture improvement and increasing predictive accuracy for industrial AI applications. My core engineering work involves training machine learning models on CPU/GPU clusters and designing streaming ETL pipelines to handle high-frequency manufacturing data.

## Architectural Approach

Below is a reference architecture for an Industrial AI Diagnostic System. It demonstrates the integration of predictive modeling, high-throughput streaming pipelines, and Explainable AI within a GenAI context:

```mermaid
graph TD
    A[FDC Sensor Data] -->|Streaming Ingestion| B(Apache Kafka)
    B -->|ETL & State Storage| C[(MongoDB)]
    C -->|Distributed Processing| D{Apache Beam}
    D -->|CPU/GPU Cluster Training| E[PyTorch & Scikit-learn]
    E -->|Predictive Output| F[Virtual Metrology System]
    E -->|Feature Importance| G[SHAP Analysis]
    G -->|Explainable Context| H[GenAI Diagnostic Agent]
