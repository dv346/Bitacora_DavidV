# Sesión — Control del Carrito con Visión ArUco y Bluetooth Serial

## 1. Resumen de lo realizado en la sesión

En esta sesión conectamos la detección visual de marcadores **ArUco** con el cálculo de velocidades para un robot diferencial y su envío por comunicación serial Bluetooth (`COM3` hacia el dispositivo `"Carrito"`):

- **Script de Visión y Cinemática (Python + OpenCV + Serial):** Detecta marcadores ArUco (`DICT_4X4_50`), calcula la orientación angular (`theta`) del marcador, obtiene el error respecto al centro `(320, 240)`, aplica control PID para `Vx` y `Vy`, convierte a velocidades angulares de ruedas (`wheel_left`, `wheel_right`) y las envía por puerto serie.
- **Código de Recepción (Arduino IDE / ESP32):** Inicializa `BluetoothSerial` con el nombre `"Carrito"`, lee líneas terminadas en `'\n'`, separa los valores izquierdo y derecho por la coma `','` y los convierte a `float`.

---

## 2. Código en Python: Visión ArUco, PID, Cinemática y Envío Serial

```python
import math
import time
import cv2
import numpy as np
import serial

# Formula Error: Error = meta - donde estoy
mx = 320
my = 240
error_x = 0
error_y = 0
error_x_ant = 0
error_y_ant = 0

Kp = 2
Kd = 1
Ki = 0.5
Kp_thetha = 1.0  # Ajustar según calibración angular
L = 1.0          # Semieje / distancia característica del robot
r = 1.0          # Radio de rueda (en unidades consistentes)

anterior = time.time()
integral_x = 0
integral_y = 0

PORT = "COM3"

qr_detector = cv2.QRCodeDetector()

aruco_dict = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_4X4_50)
aruco_detector = cv2.aruco.ArucoDetector(aruco_dict)

cap = cv2.VideoCapture(0)

while True:
    ret, frame = cap.read()
    bt = serial.Serial(PORT, 115200, timeout=0.1, write_timeout=0.1)
    if not ret:
        if bt is not None:
            bt.close()
        break

    # --- QR Code Detection ---
    data, points, _ = qr_detector.detectAndDecode(frame)

    if points is not None:
        pts = points.reshape(4, 2)
        cx, cy = np.mean(pts, axis=0).astype(int)

        cv2.polylines(frame, [pts.astype(int)], True, (0, 255, 0), 2)
        cv2.circle(frame, (cx, cy), 5, (0, 0, 255), -1)
        cv2.putText(
            frame,
            f"QR: ({cx}, {cy})",
            (cx + 10, cy - 10),
            cv2.FONT_HERSHEY_SIMPLEX,
            0.6,
            (0, 255, 0),
            2,
        )

    # --- ArUco Detection ---
    corners, ids, _ = aruco_detector.detectMarkers(frame)

    if ids is not None:
        cv2.aruco.drawDetectedMarkers(frame, corners, ids)

        for marker_id, corner in zip(ids.flatten(), corners):
            pts = corner.reshape(4, 2)

            # CENTRO DE MI ARUCO
            cx, cy = np.mean(pts, axis=0).astype(int)

            # Cálculo del ángulo del carro a partir del frente del marcador
            frente_X, frente_y = (pts[0] + pts[1]) / 2
            thetha_actual = math.atan2((cy - frente_y), (cx - frente_X))
            thetha_deg = np.rad2deg(thetha_actual)

            cv2.line(
                frame,
                (int(frente_X), int(frente_y)),
                (cx, cy),
                (0, 127, 0),
                thickness=2,
                lineType=cv2.LINE_AA,
            )
            cv2.putText(
                frame,
                f"Thetha: ({thetha_deg:.1f})",
                (0, 80),
                cv2.FONT_HERSHEY_SIMPLEX,
                0.5,
                (255, 0, 0),
                2,
            )

            # ERROR CON RESPECTO AL CENTRO DE MI PANTALLA (MX, MY)
            error_x = mx - cx
            error_y = my - cy

            # Tiempo transcurrido entre cálculos de error
            actual = time.time()
            dif_tiempo = actual - anterior
            anterior = actual

            # Derivada del error
            derivada_x = (error_x - error_x_ant) / dif_tiempo
            derivada_y = (error_y - error_y_ant) / dif_tiempo
            error_y_ant = error_y
            error_x_ant = error_x

            # Integral del error
            integral_x = integral_x + error_x * dif_tiempo
            integral_y = integral_y + error_y * dif_tiempo

            # Velocidad lineal deseada por PID
            Vx = error_x * Kp + Kd * derivada_x + Ki * integral_x
            Vy = error_y * Kp + Kd * derivada_y + Ki * integral_y

            print(f"Vx: {Vx}, Vy: {Vy}")
            cv2.circle(frame, (cx, cy), 5, (0, 0, 255), -1)
            cv2.line(
                frame,
                (mx, my),
                (cx, cy),
                (127, 127, 127),
                thickness=2,
                lineType=cv2.LINE_AA,
            )
            cv2.putText(
                frame,
                f"ID {marker_id}: ({cx}, {cy})",
                (cx + 10, cy + 20),
                cv2.FONT_HERSHEY_SIMPLEX,
                0.5,
                (255, 0, 0),
                2,
            )

            # Convertir a velocidad del robot diferencial
            thetha_desea = math.atan2(Vy, Vx)
            dif_thetha = thetha_desea - thetha_actual
            w = Kp_thetha * dif_thetha
            V = math.hypot(Vx, Vy)

            wheel_left = (V - L * w) / r
            wheel_right = (V + L * w) / r

            if bt is not None:
                mensaje = f"{wheel_left},{wheel_right}\n"
                bt.write(mensaje.encode("ascii"))

    cv2.circle(frame, (mx, my), 5, (255, 255, 0), -1)
    cv2.putText(
        frame,
        f"E_x: {error_x}, E_y: {error_y}",
        (0, 15),
        cv2.FONT_HERSHEY_SIMPLEX,
        1.0,
        (255, 255, 0),
        2,
    )

    cv2.imshow("QR + ArUco Detector", frame)

    if cv2.waitKey(1) & 0xFF == ord("q"):
        break

cap.release()
bt.close()
cv2.destroyAllWindows()

Explicación del Código en Python:frente_X, frente_y y math.atan2(...): Determinan la orientación actual 

frente_X, frente_y y math.atan2(...): Determinan la orientación actual ($\theta$) del marcador usando el punto medio de su borde superior.

Vx y Vy: Calculan la corrección en X y Y mediante la suma de acciones proporcional, derivativa e integral.thetha_desea, dif_thetha, w y V: Transforman el vector (Vx, Vy) en velocidad lineal V y velocidad angular w con un control proporcional angular.wheel_left y wheel_right:

 Aplican el modelo cinemático diferencial para obtener la velocidad de cada rueda y enviarla por Bluetooth como "izq,der\n".Nota de depuración: En el código original había un par de detalles por revisar al probar en hardware real, como Vy usando error_x*Kp en lugar de error_y*Kp, error_x_ant = error_x faltante, mayúsculas en W vs w, y abrir serial.Serial dentro del while True (conviene abrirlo antes del bucle para evitar saturar el puerto).

BluetoothSerial SerialBT;

void setup() {
    Serial.begin(115200);
    SerialBT.begin("Carrito");
}

void loop() {
    if (SerialBT.available()) {
        String message = SerialBT.readStringUntil('\n');
        message.trim();

        int comma = message.indexOf(',');

        if (comma >= 0) {
            float left = message.substring(0, comma).toFloat();
            float right = message.substring(comma + 1).toFloat();

            // Aplicar comandos al controlador de motores (puente H / PWM)
            // Establecer velocidad del motor izquierdo
            // Establecer velocidad del motor derecho

            Serial.printf("L: %.1f R: %.1f\n", left, right);
        }
    }
}
Explicación del Código en Arduino IDE:

#include "BluetoothSerial.h"

BluetoothSerial SerialBT;

void setup() {
    Serial.begin(115200);
    SerialBT.begin("Carrito");
}

void loop() {
    if (SerialBT.available()) {
        String message = SerialBT.readStringUntil('\n');
        message.trim();

        int comma = message.indexOf(',');

        if (comma >= 0) {
            float left = message.substring(0, comma).toFloat();
            float right = message.substring(comma + 1).toFloat();

            // Aplicar comandos al controlador de motores (puente H / PWM)
            // Establecer velocidad del motor izquierdo
            // Establecer velocidad del motor derecho

            Serial.printf("L: %.1f R: %.1f\n", left, right);
        }
    }
}