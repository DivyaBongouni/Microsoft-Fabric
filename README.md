# Microsoft-Fabric
# 🔵 PPU (Premium Per User)

👉 Use when:

- Small teams / individual users  
- Only need Power BI Premium features  
- No full Fabric platform required  

🧠 Think: **“Premium Power BI per person”**

---

# 🟢 Fabric Capacity (F SKU)

👉 Use when:

- Enterprise / large-scale analytics  
- Need full Microsoft Fabric (Lakehouse, Eventhouse, pipelines, OneLake)  
- Multiple teams/workspaces share compute  

🧠 Think: **“Full Fabric platform for organization”**

# ⚖️ PPU vs Fabric Capacity Comparison

| Feature                      | PPU                      | Fabric Capacity |
|------------------------------|--------------------------|
| Semantic models              | Yes                      | Yes |
| Large models                 | Yes                      | Yes |
| Write to OneLake Delta tables| ❌ Limited/Not supported | ✅ Fully supported |
| Direct Lake integration      | ❌                       | ✅ |

# ⚡ Event Hub vs Eventstream vs Eventhouse (Short Difference)

## 🔵 Event Hub (Azure Ingestion Layer)
👉 Purpose: Collect real-time streaming data  
- High-volume event ingestion (IoT, apps, logs)  
- Entry point for streaming data  
🧠 Think: **“Data entry gate”**

---

## 🟣 Eventstream (Fabric Processing Layer)
👉 Purpose: Process & transform streaming data in real time  
- Filter, aggregate, route data  
- No/low-code streaming pipeline in Fabric  
🧠 Think: **“Real-time data pipeline”**

---

## 🟢 Eventhouse (Fabric Analytics Layer)
👉 Purpose: Store & analyze streaming data  
- KQL-based analytics engine  
- Fast querying for real-time insights  
🧠 Think: **“Real-time analytics database”**

---

## 🚀 One-line flow

Event Hub → Eventstream → Eventhouse  
(Ingest → Process → Analyze)
