# TerraSense — Requirements

Project: TerraSense — An IoT Sensor Network for Predictive Irrigation and Crop Stress Monitoring
Team: Hector Franco (Team Lead), Drew Urenko, Paul Davis

Each item is marked **Required**, **Desired**, or **Aspirational**.

---

## 1. Hardware & Firmware

**1.1** [Required] User's deployed sensor node reads soil moisture, ambient temperature/humidity, and ambient light at a configurable interval (e.g., every 5–15 minutes).
*Hardware: ESP32 + capacitive soil moisture sensor + SHT31 + BH1750. See Design Image #1 (node wiring diagram — link).*

**1.2** [Required] Sensor node publishes each reading, tagged with node ID and timestamp, over WiFi to the MQTT broker.

**1.3** [Required] Sensor node runs on solar + battery power and survives outdoor weather exposure (IP65 enclosure).

**1.4** [Desired] Sensor node enters a low-power sleep state between readings to extend battery life through low-sun winter days.

**1.5** [Aspirational] Sensor node includes an infrared (MLX90614) leaf/canopy temperature sensor for crop-stress detection.

**1.6** [Aspirational] Node firmware supports over-the-air (OTA) updates so firmware fixes don't require physically retrieving each node.

---

## 2. Backend & Data Pipeline

**2.1** [Required] Backend runs an MQTT broker (Mosquitto) that receives telemetry from all deployed nodes.

**2.2** [Required] Backend ingests incoming MQTT messages and stores each reading in a time-series database (QuestDB), keyed by node ID and timestamp.

**2.3** [Required] Backend runs continuously on a local always-on gateway (Raspberry Pi), independent of any team member's personal laptop.

**2.4** [Required] Backend periodically calls an evapotranspiration API (NASA POWER and/or Weatherbit) for the deployment location and stores the returned ET value alongside sensor data.

**2.5** [Required] Backend computes an irrigation recommendation per node using the soil-water-balance method (ET − rainfall − irrigation vs. sensor-measured soil moisture).

**2.6** [Desired] Backend also computes a simple threshold-based recommendation (e.g., "moisture below X%") as a baseline shown alongside the ET-based recommendation.

**2.7** [Desired] Backend exposes a REST API that the dashboard queries for live and historical data per node.

**2.8** [Desired] Backend caches the most recent ET value and falls back to the threshold-only recommendation if the external API is temporarily unavailable.

**2.9** [Aspirational] Backend trains and serves a lightweight ML model (e.g., XGBoost or Random Forest) that corrects the ET-based prediction using accumulated local sensor history, and reports accuracy against the ET-only baseline.

---

## 3. Web Dashboard

**3.1** [Required] User can view a list of all deployed nodes/plots on the dashboard's main screen. *See Design Image #2 (dashboard mockup — link).*

**3.2** [Required] User can select a node/plot and see its current soil moisture, temperature/humidity, light reading, and current irrigation recommendation ("water now" / "no action needed").

**3.3** [Desired] User can view a historical graph of a node's sensor readings over a selectable time range (24h / 7d / 30d). *See Design Image #3 (history chart view — link).*

**3.4** [Desired] Dashboard updates automatically (polling or WebSocket) within ~5 seconds of a new reading arriving, without a manual page refresh.

**3.5** [Desired] Dashboard displays a simple comparison of the ET-based recommendation vs. the threshold baseline for the same node.

**3.6** [Desired] Dashboard layout is usable on a phone-sized screen, not just desktop.

**3.7** [Aspirational] User receives an email or dashboard notification/alert when a plot is predicted to need water soon.

**3.8** [Aspirational] User can export a node's historical data as a CSV file.

**3.9** [Aspirational] Dashboard displays the ML-corrected prediction alongside the ET-based baseline, once the ML component (2.9) exists.

---

## 4. Deployment & Validation

**4.1** [Required] At least one sensor node is physically deployed at a real (or fallback) growing site and logs continuously for a sustained period.

**4.2** [Required] Soil moisture readings are calibrated against manual gravimetric soil samples at deployment.

**4.3** [Desired] At least two sensor nodes are deployed simultaneously across distinct plots/plant types to test generalization.

**4.4** [Desired] The ET-based recommendation is validated against real sensor readings, with calibration constants adjusted based on observed error.

**4.5** [Aspirational] A solenoid valve automatically triggers irrigation based on the system's recommendation, with a hardware failsafe against a stuck-open valve.

---

## Proof of Concept (PoC) Scope

The following Required items above are targeted for the end-of-semester PoC. Each has (or will have) a corresponding GitHub Issue labeled `enhancement`, `milestone:proof-of-concept` at some point: 

1. ESP32 firmware reads soil moisture, temperature/humidity, and light sensors and publishes over MQTT (Reqs 1.1, 1.2)
2. Deploy Mosquitto broker and QuestDB on the Raspberry Pi gateway (Req 2.1, 2.2, 2.3)
3. Store incoming MQTT sensor data into QuestDB with node ID and timestamp (Req 2.2)
4. Integrate NASA POWER (or Weatherbit) API call and store returned ET data (Req 2.4)
5. Compute a basic threshold-based irrigation flag as an initial baseline (Req 2.6)
6. Build a minimal web dashboard showing live sensor readings and current recommendation for at least one node (Req 3.1, 3.2)
7. Deploy one sensor node to a real or fallback site and confirm continuous logging over at least two weeks (Req 4.1)
8. Calibrate the soil moisture sensor against a manual gravimetric measurement (Req 4.2)