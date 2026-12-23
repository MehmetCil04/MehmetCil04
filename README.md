<p align="center">
  <img src="assets/banner.gif" width="100%" alt="Pixel art engineer at an electronics workbench at night">
</p>

<p align="right"><b>English</b> · <a href="README_TR.md">Türkçe</a></p>

<h1 align="center">Hi 👋, I'm Mehmet Çil</h1>
<h3 align="center">Computer Engineer · Embedded Systems + AI</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/mehmet-%C3%A7il-3b2346172"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://wokwi.com/projects/466439603334596609"><img src="https://img.shields.io/badge/Live_demo-1f9e82?style=for-the-badge" alt="Live demo in the browser"></a>
</p>

I put small AI models on microcontrollers and build the system around them, from the sensor to the dashboard. I also build AI agents that have to check their own answers. I'm currently an AI intern at **İLGE AI**. I study at **Sakarya University of Applied Sciences** and graduate in January 2027.

<p><picture><source media="(max-width: 767px)" srcset="assets/en/impact-mobile.svg"><img src="assets/en/impact.svg" width="100%" alt="5.9 KB neural network on an ESP32, one command starts the whole stack, tokens per question cut from 49k to 7.4k, 80 simulator tests"></picture></p>

## 🏭 Machines that report their own faults

Two detectors and a gateway that work as one predictive maintenance system:

<p><picture><source media="(max-width: 767px)" srcset="assets/en/pipeline-mobile.svg"><img src="assets/en/pipeline.svg" width="100%" alt="Sensor, features, int8 model, MQTT, Grafana"></picture></p>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MehmetCil04/esp32-edge-ai-predictive-maintenance"><img src="assets/motor.jpg" width="100%" alt="Grafana: anomaly score rising above the threshold"></a><br>
      <b>⚡ <a href="https://github.com/MehmetCil04/esp32-edge-ai-predictive-maintenance">Motor fault detector</a></b><br>
      Watches a motor's current on an ESP32 and raises an alarm when the waveform looks wrong. The score goes live to Grafana.<br><br><b>Path:</b> 1600 Hz sampling → 8 features → int8 autoencoder<br><b>Size:</b> 5.9 KB model
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MehmetCil04/acoustic-anomaly-edge"><img src="assets/en/sound.svg" width="100%" alt="Drawing: spectrogram with an anomaly and its score"></a><br>
      <b>🔊 <a href="https://github.com/MehmetCil04/acoustic-anomaly-edge">Machine listener</a></b><br>
      Learns how a healthy fan or pump sounds and scores what does not fit. The same C++ code runs in the firmware and in the tests.<br><br><b>Path:</b> audio → log-mel → int8 autoencoder<br><b>Check:</b> C++ matches Python on the full test set (pump AUC 73.02 in both)
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MehmetCil04/modbus-mqtt-gateway"><img src="assets/gateway.jpg" width="100%" alt="Virtual ESP32 reading a power meter in Wokwi"></a><br>
      <b>🔌 <a href="https://github.com/MehmetCil04/modbus-mqtt-gateway">Industrial IoT gateway</a></b><br>
      Reads energy meters over Modbus RTU and sends the data to InfluxDB and Grafana over MQTT. Setup from the browser, updates over the air.<br><br><b>Try it:</b> <a href="https://wokwi.com/projects/466439603334596609">virtual ESP32 in your browser</a>, with a Modbus chip I wrote in C
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MehmetCil04/esp32-dht22-telegram-bot"><img src="assets/en/bot.svg" width="100%" alt="Drawing: Telegram chat with temperature report and alarm"></a><br>
      <b>🌱 <a href="https://github.com/MehmetCil04/esp32-dht22-telegram-bot">Greenhouse Telegram bot</a></b><br>
      Reads temperature and humidity on one ESP32 core and talks to Telegram on the other. Warns every 10 seconds while it is too hot.<br><br><b>Inside:</b> FreeRTOS tasks, mutex, event group
    </td>
  </tr>
</table>

<sub>No physical board yet: these run in Wokwi, Docker and CI. The motor model is trained on synthetic data, the sound model on DCASE 2020 recordings. The sound and greenhouse images are drawings.</sub>

## 🤖 AI agents that check themselves

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MehmetCil04/agent-ladder"><img src="assets/en/ladder.svg" width="100%" alt="Drawing: four agent stages"></a><br>
      <b>🪜 <a href="https://github.com/MehmetCil04/agent-ladder">agent-ladder</a></b><br>
      Four agents, each harder than the last. The final one takes a bug report and tries to reproduce the bug in a locked Docker sandbox before it answers.<br><br><b>Lesson:</b> one required field in a tool schema did what the prompt could not: 49k → 7.4k tokens
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MehmetCil04/ai-news-linkedin-agent"><img src="assets/en/news.svg" width="100%" alt="Drawing: news funnel"></a><br>
      <b>📰 <a href="https://github.com/MehmetCil04/ai-news-linkedin-agent">AI news agent</a></b><br>
      Collects about 650 AI news items a week and drafts Turkish LinkedIn posts. Every number must appear in the source, and a second model checks the claims.<br><br><b>Cost:</b> $0 a month<br><b>Last word:</b> a human, on Telegram
    </td>
  </tr>
</table>

🧰 **[agy-delegate](https://github.com/MehmetCil04/agy-delegate):** a Claude Code skill that hands coding tasks to another AI worker, then re-runs the tests itself instead of trusting the report.

## 🚁 Flight simulator, no game engine

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MehmetCil04/fpv-drone-simulator"><img src="assets/drone.jpg" width="100%" alt="FPV quad in the simulator"></a><br>
      <b>🎮 <a href="https://github.com/MehmetCil04/fpv-drone-simulator">FPV drone</a></b><br>
      Runs in the browser. I wrote the flight physics, PID controller and autopilot from scratch in JavaScript. Has a race track, city maps and multiplayer.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MehmetCil04/fpv-drone-simulator"><img src="assets/vtol.jpg" width="100%" alt="Tail-sitter VTOL in wing flight"></a><br>
      <b>✈️ <a href="https://github.com/MehmetCil04/fpv-drone-simulator">Tail-sitter VTOL</a></b><br>
      Takes off on its tail, then tips over and flies on its wing. Connects to Mission Planner and QGroundControl over MAVLink, like a real aircraft.
    </td>
  </tr>
</table>

## 🛠️ Technologies

<p align="center">
  <img src="https://skillicons.dev/icons?i=c,cpp,python,js,nodejs,threejs,arduino,docker,grafana,pytorch,tensorflow,linux,git,githubactions&perline=7" alt="C, C++, Python, JavaScript, Node.js, three.js, Arduino, Docker, Grafana, PyTorch, TensorFlow, Linux, Git, GitHub Actions">
</p>
<p align="center">
  <img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white" alt="ESP32">
  <img src="https://img.shields.io/badge/FreeRTOS-5B9E3F?style=flat-square" alt="FreeRTOS">
  <img src="https://img.shields.io/badge/TFLite%20Micro-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow Lite Micro">
  <img src="https://img.shields.io/badge/PlatformIO-F5822A?style=flat-square" alt="PlatformIO">
  <img src="https://img.shields.io/badge/MSP430-CC0000?style=flat-square" alt="MSP430">
  <img src="https://img.shields.io/badge/Modbus%20RTU-555555?style=flat-square" alt="Modbus RTU">
  <img src="https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white" alt="MQTT">
  <img src="https://img.shields.io/badge/InfluxDB-22ADF6?style=flat-square&logo=influxdb&logoColor=white" alt="InfluxDB">
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square" alt="LangGraph">
  <img src="https://img.shields.io/badge/MCP-444444?style=flat-square" alt="MCP">
</p>

## 📬 Contact

I'm looking for a **junior role** or **freelance work** in embedded systems, industrial IoT or applied AI. Write to me on LinkedIn.

<p align="center">
  <a href="https://www.linkedin.com/in/mehmet-%C3%A7il-3b2346172"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://wokwi.com/projects/466439603334596609"><img src="https://img.shields.io/badge/Live_demo-1f9e82?style=for-the-badge" alt="Live demo in the browser"></a>
</p>
