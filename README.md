### Hi, I'm Muammer Bayram

2nd-year Software Engineering student at **Karabük University**, focusing on **Embedded Systems**, **Firmware Development**, and **Real-Time C/C++** applications.

- 🎯 **Focus Areas:** Bare-metal / RTOS firmware, hardware-software communication protocols, real-time computer vision & embedded integration
- 🌱 **Currently Learning:** STM32 (ARM Cortex-M), FreeRTOS, CMake, and binary telemetry protocols (CRC / framing)
- 📫 **Reach me:** [LinkedIn](https://www.linkedin.com/in/muammer-bayram-401569425/) · [Email](mailto:mammerbayram20@gmail.com)

---

### Technical Stack

| Category | Technologies & Tools |
|---|---|
| **Languages** | C, C++, Python, Java |
| **Microcontrollers & Hardware** | ESP32, Arduino (AVR), UART / Serial, GPIO, Relays |
| **Libraries & Runtime** | OpenCV, ONNX Runtime (CPU / CUDA), Wi-Fi AP / Embedded Web Server |
| **Tools & Environment** | Git, Visual Studio, Arduino IDE, PlatformIO *(in progress)* |

---

### Featured Embedded & Hardware Projects

| Project | Stack | Summary |
|---|---|---|
| [**zone-watch**](https://github.com/muammerbyrm/zone-watch) | `C++` `ONNX Runtime` `OpenCV` `UART` `Arduino` | Real-time YOLOv8-Pose zone intrusion detection with hysteresis filtering and serial event dispatch to microcontroller hardware. |
| [**ESP32-ROLE-CONTROL**](https://github.com/muammerbyrm/ESP32-ROLE-CONTROL) | `C++` `ESP32` `Wi-Fi AP` `HTTP` | 4-channel active-LOW relay controller running on ESP32 in standalone Access Point mode with momentary pulse triggering. |

---

### Roadmap
- [ ] Port `ESP32-ROLE-CONTROL` to non-blocking timer / FreeRTOS architecture (ESP-IDF / PlatformIO)
- [ ] Add `CMake` build system and CRC-framed binary serial protocol to `zone-watch`
- [ ] Build a hardware-agnostic C99 ring buffer & telemetry packet parser with unit tests and GitHub Actions CI
- [ ] Develop an STM32 + FreeRTOS IMU/barometer telemetry node over I2C/SPI + UART DMA
