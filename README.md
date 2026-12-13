






# 🏎️ SF1000 Custom SimRacing Wheel — ESP32-S3 Native LVGL & Telemetry Firmware

https://ko-fi.com/s/cdf13f5114

Firmware nativo ad alte prestazioni sviluppato per la corona **Ferrari SF1000** basato su **ESP32-S3** con display **4.3" RGB parallelo (480×272)**, 21 LED indirizzabili **WS2812B** e comunicazione **SPI hardware** con le basi Thrustmaster.

### 🎥 Video Dimostrativo

[![Guarda il video dimostrativo](https://youtube.com)](https://youtu.be/8zcKX8GY4vc)

---

## 🔒 Stato del Progetto & Rilascio File

> **⚠️ Nota Importante:** Al momento **non viene rilasciato alcun file (né codice sorgente, né binari, né schemi PCB) né documentazione tecnica aggiuntiva**.  
> Questo repository ha scopo esclusivamente dimostrativo per mostrare lo stato di avanzamento dello sviluppo.  
> Affinché il progetto possa proseguire, maturare ed essere eventualmente condiviso in futuro, **è fondamentale il supporto della community**.

---

## ☕ Sostieni il Progetto (Buy Me a Coffee)

Lo sviluppo hardware e software di questo firmware richiede centinaia di ore di progettazione, test su banco e prototipazione. Se apprezzi il lavoro svolto e vuoi contribuire alla continuazione dello sviluppo:

👉 **[Offrimi un caffè su Buy Me a Coffee / Ko-fi](https://buymeacoffee.com)** *(sostituisci con il tuo link personale)*

Ogni contributo aiuta direttamente a finanziare prototipi, componenti e nuove funzionalità!

---

## ✨ Caratteristiche Principali

### 🖥️ Interfaccia Grafica Nativa (LVGL)
* **Rendering 100% Nativo:** Interfaccia fluida e reattiva progettata su misura per display 4.3" RGB parallelo.
* **Dashboard Telemetria in Tempo Reale:** Marcia inserita, velocità, giri motore (RPM), delta sul giro, stato DRS, temperature/pressioni gomme e mappa del circuito.
* **Menu di Sistema Integrato:**
  * **Calibrazione Touch Screen:** Procedura guidata a 4 punti con salvataggio permanente in memoria.
  * **Mappatura Pulsanti & DMF:** Sistema di auto-apprendimento standalone direttamente dal volante senza PC.
  * **Controllo Luminosità & Diagnostica:** Regolazione retroilluminazione e monitoraggio risorse di sistema in tempo reale.

### 🎛️ Controlli Fisici & Integrazione Base
* **Emulazione Nativa SF1000:** Comunicazione SPI slave dedicata a bassa latenza con le basi Thrustmaster.
* **Gestione Completa Ingressi:** Pulsanti, encoder rotativi, manettini multi-posizione e palette analogiche DAP (Freno/Gas, Frizione, Doppia Frizione F1).
* **Switch Fisico `Y / N`:** Spegnimento istantaneo di pannello LCD e retroilluminazione per la guida in VR o notturna, mantenendo attivi telemetria UDP e LED di cambiata.

### 💡 Barra LED RPM & Flag (21 × WS2812B)
* **15 LED RPM + 6 LED Flag Laterali** con indicazione progressiva dei giri, punto di cambiata, stato **DRS** e bandiere di gara.

### 📡 Connettività Wi-Fi, Telemetria UDP & OTA
* **Bridge Telemetria Multi-Simulatore:** Ricezione pacchetti UDP a bassa latenza (Assetto Corsa, ACC, F1, iRacing, ecc.).
* **Aggiornamenti Over-The-Air (OTA):** Aggiornamento firmware via Wi-Fi senza aprire la corona.


# 🏎️ SF1000 Custom SimRacing Wheel — ESP32-S3 Native LVGL & Telemetry Firmware

https://ko-fi.com/s/cdf13f5114

High-performance native firmware developed for the **Ferrari SF1000** sim racing wheel, powered by **ESP32-S3** with a **4.3" parallel RGB display (480×272)**, 21 addressable **WS2812B** LEDs, and hardware **SPI communication** with Thrustmaster wheelbases.

### 🎥 Showcase Video

[![Watch the showcase video](https://youtube.com)](https://youtu.be/8zcKX8GY4vc)

---

## 🔒 Project Status & File Availability

> **⚠️ Important Notice:** At this stage, **no files (no source code, binaries, or PCB schematics) and no additional technical information will be released**.  
> This repository serves strictly as a showcase to demonstrate the current progress of the project.  
> For this project to move forward and potentially be shared in the future, **active support from the community is essential**.

---

## ☕ Support the Project (Buy Me a Coffee)

Developing this custom hardware and native firmware requires hundreds of hours of engineering, bench testing, and prototyping. If you appreciate the work and want to help keep this project alive and moving forward:

👉 **[Support my work on Buy Me a Coffee / Ko-fi](https://buymeacoffee.com)** *(replace with your personal link)*

Every coffee directly funds new hardware revisions, components, and upcoming features!

---

## ✨ Key Features

### 🖥️ Native Graphical Interface (LVGL)
* **100% Native Rendering:** Smooth and responsive UI custom-built for the 4.3" parallel RGB display.
* **Real-Time Telemetry Dashboard:** Gear indicator, speed, RPM, lap delta, DRS status, tire temperatures/pressures, and live track map.
* **Built-in System Menu:**
  * **Touch Screen Calibration:** 4-point guided wizard with permanent non-volatile memory storage.
  * **Button & MFD Mapping:** Standalone self-learning mapping system directly on the wheel without needing a PC.
  * **Brightness & Diagnostics:** Backlight dimming control and real-time system resource monitoring.

### 🎛️ Physical Controls & Wheelbase Integration
* **Native SF1000 Emulation:** Dedicated low-latency SPI slave communication with Thrustmaster wheelbases.
* **Full Input Handling:** Pushbuttons, rotary encoders, multi-position rotary switches, and dual analog DAP paddles (Brake/Throttle, Clutch, F1 Dual-Clutch Bite-Point).
* **Physical `Y / N` Switch:** Instant LCD panel and backlight shutdown for VR or night driving, while keeping UDP telemetry and shift LEDs fully active.

### 💡 RPM & Flag LED Bar (21 × WS2812B)
* **15 RPM LEDs + 6 Side Flag LEDs** featuring progressive rev scaling, shift point alerts, **DRS** indicators, and race flag signals.

### 📡 Wi-Fi Connectivity, UDP Telemetry & OTA
* **Multi-Sim Telemetry Bridge:** Low-latency UDP packet reception (Assetto Corsa, ACC, F1, iRacing, etc.).
* **Over-The-Air (OTA) Updates:** Wireless firmware updates via Wi-Fi without disassembling the wheel.
