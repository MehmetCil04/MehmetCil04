# Hi, I'm Mehmet 👋

I'm a final-year computer engineering student in Türkiye, working where **embedded systems meet AI**: small models that run on microcontrollers, the industrial data pipelines around them, and AI agents whose answers can be checked.

**Open to junior full-time roles and freelance work** · [LinkedIn](https://www.linkedin.com/in/mehmet-%C3%A7il-3b2346172) · [Türkçe](#türkçe)

## Predictive maintenance, from sensor to dashboard

Three repositories that work as one system. Two detectors learn what a healthy machine looks or sounds like and score anything unusual. The gateway stack collects the scores and shows them live.

```
motor current ─► esp32-edge-ai-predictive-maintenance ─┐
                                                       ├─► MQTT ─► modbus-mqtt-gateway ─► Grafana
machine sound ─► acoustic-anomaly-edge ────────────────┘
```

![Grafana dashboard with live anomaly scores next to Modbus telemetry](https://raw.githubusercontent.com/MehmetCil04/modbus-mqtt-gateway/main/docs/grafana-edge-ai.png)

| Project | What it does | Worth a look |
|---|---|---|
| [esp32-edge-ai-predictive-maintenance](https://github.com/MehmetCil04/esp32-edge-ai-predictive-maintenance) | Flags motor faults from the current waveform, on an ESP32 | 5.9 KB int8 autoencoder on TensorFlow Lite Micro; trained on synthetic data |
| [acoustic-anomaly-edge](https://github.com/MehmetCil04/acoustic-anomaly-edge) | Scores abnormal fan and pump sounds (DCASE 2020 Task 2) | The C++ pipeline matches Python on the full test set: AUC 66.45 vs 66.44 (fan), 73.02 vs 73.02 (pump) |
| [modbus-mqtt-gateway](https://github.com/MehmetCil04/modbus-mqtt-gateway) | Reads industrial meters over Modbus RTU and sends the data to InfluxDB and Grafana over MQTT | Runs without hardware: one `docker compose up`, or a [virtual ESP32 in the browser](https://wokwi.com/projects/466439603334596609) |

These run in simulation and CI; I have not tested them on a real machine yet. Each README says what was measured and what was estimated.

## AI agents that have to prove their answers

- **[agent-ladder](https://github.com/MehmetCil04/agent-ladder)**: four agents, from a plain API loop to MCP + RAG, LangGraph and a Docker sandbox. The last one reads a bug report and tries to reproduce the bug by running it.
- **[ai-news-linkedin-agent](https://github.com/MehmetCil04/ai-news-linkedin-agent)**: collects about 650 AI news items a week and drafts Turkish posts. A second model checks the claims against the source, and a human approves each draft on Telegram.

## Also

- **[fpv-drone-simulator](https://github.com/MehmetCil04/fpv-drone-simulator)**: a browser simulator for an FPV quad and tail-sitter VTOLs. The flight physics and autopilot are written from scratch, and it connects to Mission Planner and QGroundControl over MAVLink.

## Tools I use

**Embedded:** C/C++, ESP32, FreeRTOS, PlatformIO, MSP430, Modbus RTU, Wokwi<br>
**Machine learning:** Python, TensorFlow Lite Micro, int8 quantization, PyTorch, librosa<br>
**Agents:** MCP, RAG, LangGraph, evals<br>
**Data and infrastructure:** MQTT, InfluxDB, Grafana, Docker, GitHub Actions

---

## Türkçe

Merhaba, ben Mehmet. Bilgisayar mühendisliği son sınıf öğrencisiyim ve **gömülü sistemler ile yapay zekanın** kesiştiği yerde çalışıyorum: mikrodenetleyicide çalışan küçük modeller, bunların etrafındaki endüstriyel veri hatları ve cevabı kontrol edilebilen yapay zeka ajanları.

Öne çıkan üç projem tek bir kestirimci bakım sistemi oluşturuyor: motor akımından ve makine sesinden anomali skoru üretiliyor, skorlar MQTT ile toplanıp Grafana'da canlı izleniyor. Üçü de kart gerektirmeden bilgisayarda denenebilir; henüz gerçek bir makinede sınanmadı.

**Tam zamanlı junior pozisyonlara ve freelance işlere açığım.** Bana [LinkedIn](https://www.linkedin.com/in/mehmet-%C3%A7il-3b2346172) üzerinden ulaşabilirsin.
