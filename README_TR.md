<p align="center">
  <img src="assets/banner.gif" width="100%" alt="Gece elektronik tezgahında çalışan mühendis, pixel art">
</p>

<p align="right"><a href="README.md">English</a> · <b>Türkçe</b></p>

<h1 align="center">Merhaba 👋, ben Mehmet Çil</h1>
<h3 align="center">Bilgisayar Mühendisi · Gömülü Sistemler + Yapay Zeka</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/mehmet-%C3%A7il-3b2346172"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://wokwi.com/projects/466439603334596609"><img src="https://img.shields.io/badge/Canl%C4%B1_demo-1f9e82?style=for-the-badge" alt="Tarayıcıda canlı demo"></a>
</p>

Küçük yapay zeka modellerini mikrodenetleyicilere sığdırıyor, etrafındaki sistemi sensörden panoya kadar kuruyorum. Bir yandan da kendi cevabını kontrol etmek zorunda olan yapay zeka ajanları geliştiriyorum. Şu an **İLGE AI**'de yapay zeka stajyeriyim. **Sakarya Uygulamalı Bilimler Üniversitesi**'nden Ocak 2027'de mezun oluyorum.

<p><picture><source media="(max-width: 767px)" srcset="assets/tr/impact-mobile.svg"><img src="assets/tr/impact.svg" width="100%" alt="ESP32 üzerinde 5,9 KB sinir ağı, tek komutla bütün sistem, soru başına token 49 binden 7,4 bine, simülatörde 80 test"></picture></p>

## 🏭 Arızasını kendi bildiren makineler

Tek bir kestirimci bakım sistemi gibi çalışan iki dedektör ve bir gateway:

<p><picture><source media="(max-width: 767px)" srcset="assets/tr/pipeline-mobile.svg"><img src="assets/tr/pipeline.svg" width="100%" alt="Sensör, öznitelik, int8 model, MQTT, Grafana"></picture></p>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MehmetCil04/esp32-edge-ai-predictive-maintenance"><img src="assets/motor.jpg" width="100%" alt="Grafana: anomali skoru eşiğin üstüne çıkıyor"></a><br>
      <b>⚡ <a href="https://github.com/MehmetCil04/esp32-edge-ai-predictive-maintenance">Motor arıza dedektörü</a></b><br>
      ESP32 üzerinde motorun akımını izliyor, dalga şekli bozulunca alarm veriyor. Skor canlı olarak Grafana'ya düşüyor.<br><br><b>Hat:</b> 1600 Hz örnekleme → 8 öznitelik → int8 autoencoder<br><b>Boyut:</b> 5,9 KB model
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MehmetCil04/acoustic-anomaly-edge"><img src="assets/tr/sound.svg" width="100%" alt="Çizim: anomalili spektrogram ve skoru"></a><br>
      <b>🔊 <a href="https://github.com/MehmetCil04/acoustic-anomaly-edge">Makine dinleyici</a></b><br>
      Sağlam bir fanın ya da pompanın sesini öğreniyor, uymayan sese yüksek skor veriyor. Firmware ve testler aynı C++ kodunu çalıştırıyor.<br><br><b>Hat:</b> ses → log-mel → int8 autoencoder<br><b>Kontrol:</b> tam test setinde C++ ile Python aynı sonucu veriyor (pompa AUC ikisinde de 73,02)
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MehmetCil04/modbus-mqtt-gateway"><img src="assets/gateway.jpg" width="100%" alt="Wokwi'de enerji sayacı okuyan sanal ESP32"></a><br>
      <b>🔌 <a href="https://github.com/MehmetCil04/modbus-mqtt-gateway">Endüstriyel IoT gateway</a></b><br>
      Enerji sayaçlarını Modbus RTU ile okuyor, veriyi MQTT üzerinden InfluxDB ve Grafana'ya gönderiyor. Tarayıcıdan ayarlanıyor, uzaktan güncelleniyor.<br><br><b>Dene:</b> <a href="https://wokwi.com/projects/466439603334596609">tarayıcıda sanal ESP32</a>, C ile yazdığım Modbus çipiyle
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MehmetCil04/esp32-dht22-telegram-bot"><img src="assets/tr/bot.svg" width="100%" alt="Çizim: sıcaklık raporu ve alarm gelen Telegram sohbeti"></a><br>
      <b>🌱 <a href="https://github.com/MehmetCil04/esp32-dht22-telegram-bot">Telegram sera botu</a></b><br>
      ESP32'nin bir çekirdeği sıcaklık ve nemi okuyor, diğeri Telegram'la konuşuyor. Çok sıcaksa 10 saniyede bir uyarıyor.<br><br><b>İçinde:</b> FreeRTOS görevleri, mutex, event group
    </td>
  </tr>
</table>

<sub>Henüz fiziksel kart yok: projeler Wokwi, Docker ve CI üzerinde çalışıyor. Motor modeli sentetik veriyle, ses modeli DCASE 2020 kayıtlarıyla eğitildi. Ses ve sera görselleri çizimdir.</sub>

## 🤖 Kendini kontrol eden yapay zeka ajanları

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MehmetCil04/agent-ladder"><img src="assets/tr/ladder.svg" width="100%" alt="Çizim: dört ajan aşaması"></a><br>
      <b>🪜 <a href="https://github.com/MehmetCil04/agent-ladder">agent-ladder</a></b><br>
      Her biri öncekinden zor dört ajan. Sonuncusu bir hata raporunu alıyor ve cevap vermeden önce hatayı kapalı bir Docker sandbox'ında gerçekten üretmeye çalışıyor.<br><br><b>Ders:</b> prompt'un yapamadığını araç şemasındaki tek zorunlu alan yaptı: 49k → 7,4k token
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MehmetCil04/ai-news-linkedin-agent"><img src="assets/tr/news.svg" width="100%" alt="Çizim: haber hunisi"></a><br>
      <b>📰 <a href="https://github.com/MehmetCil04/ai-news-linkedin-agent">YZ haber ajanı</a></b><br>
      Haftada yaklaşık 650 yapay zeka haberi topluyor, Türkçe LinkedIn taslakları yazıyor. Her sayı kaynakta geçmek zorunda; iddiaları ikinci bir model kontrol ediyor.<br><br><b>Maliyet:</b> ayda 0 $<br><b>Son söz:</b> Telegram'dan onaylayan insanda
    </td>
  </tr>
</table>

🧰 **[agy-delegate](https://github.com/MehmetCil04/agy-delegate):** kod işlerini başka bir yapay zeka işçisine veren Claude Code skill'i. Rapora güvenmiyor, testleri kendisi yeniden çalıştırıyor.

## 🚁 Oyun motorsuz uçuş simülatörü

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MehmetCil04/fpv-drone-simulator"><img src="assets/drone.jpg" width="100%" alt="Simülatörde FPV dron"></a><br>
      <b>🎮 <a href="https://github.com/MehmetCil04/fpv-drone-simulator">FPV dron</a></b><br>
      Tarayıcıda çalışıyor. Uçuş fiziğini, PID kontrolcüyü ve otopilotu JavaScript ile sıfırdan yazdım. Yarış parkuru, şehir haritaları ve çok oyunculu mod var.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MehmetCil04/fpv-drone-simulator"><img src="assets/vtol.jpg" width="100%" alt="Kanatla uçan tail-sitter VTOL"></a><br>
      <b>✈️ <a href="https://github.com/MehmetCil04/fpv-drone-simulator">Tail-sitter VTOL</a></b><br>
      Kuyruğunun üstünde kalkıyor, sonra yatıp kanadıyla uçuyor. Gerçek bir araç gibi MAVLink ile Mission Planner ve QGroundControl'e bağlanıyor.
    </td>
  </tr>
</table>

## 🛠️ Teknolojiler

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

## 📬 İletişim

Gömülü sistemler, endüstriyel IoT ve uygulamalı yapay zeka alanında **junior pozisyon** ya da **freelance iş** arıyorum. Bana LinkedIn'den yazabilirsin.

<p align="center">
  <a href="https://www.linkedin.com/in/mehmet-%C3%A7il-3b2346172"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://wokwi.com/projects/466439603334596609"><img src="https://img.shields.io/badge/Canl%C4%B1_demo-1f9e82?style=for-the-badge" alt="Tarayıcıda canlı demo"></a>
</p>
