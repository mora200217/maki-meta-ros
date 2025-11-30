# maki-meta-ros  
Aplicación nativa de Android (Meta Quest / Android) para publicar datos a ROS 2

**maki-meta-ros** es una aplicación Android desarrollada en **Java/Kotlin + NDK** que permite enviar datos de sensores del dispositivo (IMU, posición, eventos) hacia un sistema **ROS 2 Humble/Foxy** usando el stack nativo `rcl`/`rclc`.

Este proyecto sirve como base para integrar **Meta Quest** (Quest 2/3/Pro) o cualquier dispositivo Android con un robot que utilice ROS 2.

Inspirado parcialmente en  
👉 https://quest2ros.github.io/q2r-web/  
pero implementado desde cero en **Android Studio Native**, sin Unity y sin WebSockets.

---

## ✨ Características

- ⚙️ App nativa Android (Java/Kotlin)  
- 🔧 Integración con **ROS 2** usando librerías nativas (`rcl`, `rclc`)  
- 📡 Publica tópicos ROS 2 directamente sobre la red local  
- 🧭 Acceso a sensores: IMU del dispositivo, orientación, aceleración  
- 💡 Pensado para funcionar en **Meta Quest** (APK instalable)  
- 🤝 Compatible con ROS 2 **Humble/Foxy/Galactic**  
- 📦 Proyecto listo para Android Studio + Gradle  

