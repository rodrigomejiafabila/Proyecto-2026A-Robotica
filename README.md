# Proyecto-2026A-Robotica
 Repositorio Git estructurado con:   Código fuente del ESP32 (setup, captura, preprocesamiento, detección, control).  o Scripts de calibración de color (opcional pero valorado).   README.md con instrucciones de compilado, flasheo y diagrama de conexiones.

Instrucciones de compilado:
Para poner en marcha este proyecto, necesitas preparar el entorno en el IDE de Arduino para la placa ESP32-CAM y luego ejecutar el script de Python en tu computadora.

Preparación en el IDE de Arduino

Abre el IDE de Arduino y ve a Archivo > Preferencias.

En el campo Gestor de URLs Adicionales de Tarjetas, pega el siguiente enlace:
https://dl.espressif.com/dl/package_esp32_index.json

Ve a Herramientas > Placa > Gestor de Tarjetas..., busca esp32 e instala la última versión estable (de la empresa Espressif Systems).

Configuración del proyecto:
Crea un nuevo boceto (sketch).

Copia el Primer Código Arduino en la pestaña principal (por ejemplo, llámalo Robot_Main.ino).

Crea una nueva pestaña (en el icono de tres puntos o flecha arriba a la derecha) con el nombre exacto de app_httpd.cpp y pega allí el Segundo Código Arduino.

En el menú Herramientas, selecciona los siguientes parámetros:

Placa (Board): AI Thinker ESP32-CAM

Flash Frequency: 80MHz

Partition Scheme: Huge APP (3MB No OTA/1MB SPIFFS) (Crucial para que quepa el servidor de cámara)

PSRAM: Enabled

Conexión de Hardware y Flasheo (Carga del Código)

Conecta el programador FTDI a tu computadora mediante el cable USB.

Selecciona el puerto COM correcto en Herramientas > Puerto.

Presiona el botón Reset (RST) físico en la parte trasera de la ESP32-CAM.

Haz clic en el botón Subir (Flecha hacia la derecha) en el IDE de Arduino.

Espera a que la barra de progreso llegue al 100% (Done uploading).

¡IMPORTANTE DESPUÉS DE FLASHEAR!

Desconecta el cable USB de la computadora.

Retira el puente entre GPIO 0 y GND (si lo dejas puesto, el robot nunca iniciará el modo de ejecución).

Vuelve a conectar el cable para alimentar la placa o enciende el robot.

Configuración y Ejecución en Python

En tu computadora, busca las redes Wi-Fi disponibles y conéctate a la red "Robot A55" (no requiere contraseña).

Asegúrate de tener instalado Python 3 y las librerías necesarias ejecutando en tu terminal o consola:

pip install opencv-python numpy requests tensorflow

Guarda el código de Python en un archivo llamado brain_inference.py.

Coloca tu archivo de red neuronal entrenado (model.tflite) en la misma carpeta donde guardaste el archivo de Python.

Ejecuta el script desde tu terminal:

python brain_inference.py

El script abrirá una ventana de telemetría visual mostrando lo que ve la cámara del robot y comenzará a enviarle comandos HTTP en tiempo real según las predicciones de color del modelo. Para cerrar el programa, simplemente presiona la tecla Q mientras estás en la ventana de video.
