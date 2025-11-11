##  Smart Data Ingestion Pipeline for EPICS -> InfluxDB 2.0

**Proposed by:** : Namrata Joshi Lohani/ Bhabha Atomic Research Center
**Category:** Data Archiving / Performance Optimization  
**Languages:** Python, EPICS CA/PVA, InfluxDB Client  

---

#### Description
This project aims to develop a **smart and modular data ingestion pipeline** in Python that bridges **EPICS Process Variables (PVs)** to **InfluxDB 2.0**, enabling efficient and intelligent time-series data storage.

Unlike traditional archiving systems that push every update, this design emphasizes **context-aware ingestion**, sending updates only when meaningful changes occur, thereby reducing network load and improving scalability in large control systems.

---

#### Motivation
EPICS installations often generate high-frequency process data with minimal variations - similar to IoT and industrial sensor networks.  
Archiving every PV update leads to redundant data, excessive disk usage, slower query performance, and reduced scalability when monitoring thousands of channels. Modern **Time Series Databases (TSDBs)** like **InfluxDB2.x** are purpose-built for this kind of data - offering efficient storage, fast aggregation queries, and retention policies optimized for streaming sensor or control-system data.  

By combining EPICS with a TSDB-based ingestion layer, this project aims to:
- Leverage **TSDB time-based indexing** for millisecond-scale PV trend analysis.  
- Enable **real-time correlation** between diverse sensors and process variables.    
- Bring EPICS closer to **Industrial IoT (IIoT)** practices, where edge devices publish only significant state changes instead of continuous streams.

---

This “smart” data pipeline thus introduces **adaptive, context-aware data storage** — deciding what, when, and how to persist PV updates — making EPICS data handling more efficient, scalable, and ready for next-generation accelerator and facility control systems.

---

#### Key Features
| Feature | Description |
|----------|-------------|
| **Optimized Data Writes** | Uses InfluxDB WriteAPI with configurable batch size and flush interval for high-throughput inserts. |
| **Smart Scraper Logic** | Sends updates only when PV change exceeds a configurable threshold (ΔPV > ε). |
| **Bucket Isolation** | Groups PVs into dedicated InfluxDB buckets based on system type (e.g., RF, Power, Vacuum). |
| **Noise Control** | Integrates deduplication and rate-limiting to suppress small oscillations and reduce flooding. |
| **Reliable Delivery** | Implements retries with exponential backoff wait during PV/ network downtime. |
| **Configurable Mapping** | Reads PV name, alias, bucket, and threshold values from a CSV or YAML configuration file. |

---

#### Technical Approach
- **Language:** Python (`asyncio`, `influxdb-client`, `pyepics`)  
- **EPICS Interface:** Monitors PV updates via Channel Access or PV Access.  
- **Database:** InfluxDB 2.x  
- **Deployment:** Standalone service or sidecar to an IOC.  
- **Configuration:** `epics_pv.csv` file maps PVs to buckets and threshold limits.

**Workflow Summary:**
1. Scraper subscribes to EPICS PVs.
2. Compares each new PV value to its previous value.
3. If Δ > threshold ->  enqueue data for batch write.
4. Periodically flush batched data to InfluxDB.
5. During downtime, writes are buffered locally for guaranteed delivery.

---

#### Expected Deliverables
- Modular Python package: `epics_influx_bridge/`
- Configurable CSV/YAML mapping for PV thresholds and buckets
- Logging and metrics support for monitoring ingestion rates
- Documentation and setup guide for developers

---

#### Impact on EPICS Community
- Reduces redundant PV data in archiving systems using influxDB
- Improves efficiency and scalability for large-scale deployments  
- Enables real-time EPICS → InfluxDB visualization (e.g., Grafana dashboards)  
- Demonstrates a modern, lightweight data bridge for next-generation control systems  

---

####  Collaboration
Open for collaboration with teams working on:
- EPICS Archiver Appliance modernization  
- InfluxDB / Grafana integration  
- Data reliability and buffering mechanisms  

---

#### Expected Outcome
A working prototype of a **smart EPICS -> InfluxDB bridge** with configurable thresholds, batching, and reliability features — ready to integrate into operational control environments.
