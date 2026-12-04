# Sesión 6 — Control PID

# Sesión — Detección de QR / ArUco y Control PID para el Carrito

## 1. Resumen de lo realizado en la sesión

En esta sesión probamos dos scripts de visión por computadora con **OpenCV** aplicados a códigos **QR** y marcadores **ArUco** (`DICT_4X4_50`):

- **Primer código (Detección + Error respecto al centro + PID):**

 Calcula el centroide del marcador/código, mide el error respecto al centro de la pantalla `(mx, my) = (320, 240)` y aplica un control PID para calcular las velocidades de corrección `Vx` y `Vy`.

- **Segundo código (Detección y lectura base):** Detecta códigos QR (mostrando su contenido decodificado) y marcadores ArUco (imprimiendo su `ID` en consola) sin cálculo de control PID.

---

## 2. Código 1: Detección QR/ArUco con Error al Centro y Control PID

```
import time
import cv2
import numpy as np

actual = time.time()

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
anterior = time.time()
integral_x = 0
integral_y = 0

qr_detector = cv2.QRCodeDetector()

aruco_dict = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_4X4_50)
aruco_detector = cv2.aruco.ArucoDetector(aruco_dict)

cap = cv2.VideoCapture(0)

while True:
    ret, frame = cap.read()
    if not ret:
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
            # Centro de mi ARUCO
            cx, cy = np.mean(pts, axis=0).astype(int)

            # ERROR CON RESPECTO A EL CENTRO DE MI PANTALLA (MX, MY)
            error_x = mx - cx
            error_y = my - cy
            actual = time.time()
            dif_tiempo = actual - anterior
            anterior = actual

            # SACA EL TIEMPO TRANSCURRIDO Y LA DERIVADA
            derivada_x = (error_x - error_x_ant) / dif_tiempo
            derivada_y = (error_y - error_y_ant) / dif_tiempo
            error_y_ant = error_y
            error_x_ant = error_x

            # CALCULA LA INTEGRAL DEL ERROR
            integral_x = integral_x + error_x * dif_tiempo
            integral_y = integral_y + error_y * dif_tiempo

            # CALCULA LA VELOCIDAD LINEAL PARA MOVERME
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
            cv2.circle(frame, (mx, my), 5, (255, 255, 0), -1)

        cv2.putText(
            frame,
            f"E_x: {error_x},E_y: {error_y}",
            (0, 15),
            cv2.FONT_HERSHEY_SIMPLEX,
            1.0,
            (255, 255, 0),
            -2,
        )

    cv2.imshow("QR + ArUco Detector", frame)

    if cv2.waitKey(1) & 0xFF == ord("q"):
        break

cap.release()
cv2.destroyAllWindows()
Explicación del Código 1 (Control PID con visión):mx = 320, my = 240: Define el punto central objetivo en la imagen (meta).cx, cy = np.mean(pts, axis=0).astype(int): Calcula el centro del marcador/código promediando las coordenadas de sus esquinas.error_x = mx - cx y error_y = my - cy: Mide qué tan lejos está el objetivo del centro de la pantalla en cada eje.dif_tiempo = actual - anterior: Obtiene el intervalo de tiempo ($\Delta t$) entre iteraciones para que la derivada y la integral sean consistentes.derivada_x / derivada_y: Mide qué tan rápido está cambiando el error ($\frac{\Delta e}{\Delta t}$) para frenar o anticipar el movimiento.integral_x / integral_y: Acumula el error en el tiempo ($\sum e \cdot \Delta t$) para corregir desfasamientos persistentes.Vx y Vy: Combinan las ganancias Kp = 2, Kd = 1 y Ki = 0.5 para generar la señal de corrección de velocidad hacia el centro.3. Código 2: Detección Base de QR y ArUcoPythonimport cv2

# Initialize detectors
qr_detector = cv2.QRCodeDetector()

aruco_dict = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_4X4_50)
aruco_detector = cv2.aruco.ArucoDetector(aruco_dict)

# Open webcam
cap = cv2.VideoCapture(0)

while True:
    ret, frame = cap.read()
    if not ret:
        break

    # --- QR Code Detection ---
    data, points, _ = qr_detector.detectAndDecode(frame)

    if points is not None:
        pts = points.astype(int).reshape(-1, 1, 2)
        cv2.polylines(frame, [pts], True, (0, 255, 255), 2)

        if data:
            cv2.putText(
                frame,
                data,
                tuple(pts[0, 0]),
                cv2.FONT_HERSHEY_SIMPLEX,
                0.7,
                (0, 255, 0),
                2,
            )

    # --- ArUco Detection ---
    corners, ids, _ = aruco_detector.detectMarkers(frame)

    if ids is not None:
        cv2.aruco.drawDetectedMarkers(frame, corners, ids)

        for marker_id in ids.flatten():
            print("ArUco ID:", marker_id)

    cv2.imshow("QR + ArUco Detector", frame)

    if cv2.waitKey(1) & 0xFF == ord("q"):
        break

cap.release()
cv2.destroyAllWindows()

```

Explicación del Código 

2 (Lectura y visualización):

qr_detector.detectAndDecode(frame): Localiza un código QR, devuelve sus vértices (points) y decodifica el texto o enlace guardado 

(data).cv2.polylines(...) y cv2.putText(...): Dibujan el contorno del QR y muestran el mensaje decodificado sobre el video.aruco_detector.detectMarkers(frame): Detecta marcadores ArUco del diccionario DICT_4X4_50 y extrae su ID numérico para mostrarlo en la terminal.4.

 Pruebas con el Carrito y Códigos QRAplicación en el carrito: Usar el centro del código/marcador como referencia visual permite que el sistema ubique el objetivo en el cuadro de la cámara y calcule hacia dónde debe orientarse o desplazarse para centrarlo.
 
 Diferencia entre ambos scripts: El segundo código sirve para validar que la cámara lee bien los QR y los ArUco, mientras que el primero ya traduce esa posición en un error y una salida PID (Vx, Vy) lista para enviarse al control de movimiento del carrito.
