# 05. Tiempo, Red, Gráficos, OCR, GUI Automation y Voz (Capítulos 19 al 24 - 3ª Edición)

Referencia de automatización avanzada: control del tiempo, notificaciones push, generación de gráficos, reconocimiento óptico de caracteres (OCR), control GUI y motores de voz.

---

## Cap 19: Tiempo, Programación e Hilos (`time`, `datetime`, `threading`, `subprocess`)

### Temporización y Fechas
```python
import time
from datetime import datetime, timedelta

# Pausas y deltas de tiempo
start_time = time.time()
time.sleep(1.0)
elapsed = time.time() - start_time

# Fechas complejas
now = datetime.now()
due_date = now + timedelta(days=3, hours=5)
formatted_str = now.strftime('%Y-%m-%d %H:%M:%S')
```

### Ejecución Multithread (`threading`)
```python
import threading

def download_task(url):
    print(f"Descargando {url}...")

# Lanzar hilo en segundo plano
thread = threading.Thread(target=download_task, args=('https://example.com/file.zip',))
thread.start()
thread.join() # Bloquear hasta finalización
```

### Subprocesos Externos (`subprocess`)
```python
import subprocess

# Ejecutar comando del SO y capturar salida
res = subprocess.run(['python3', '--version'], capture_output=True, text=True)
print(res.stdout)

# Lanzar aplicación independiente
proc = subprocess.Popen(['gedit', 'nota.txt'])
```

---

## Cap 20: Email, SMS y Push Notifications (`smtplib`, `twilio`, `ntfy`)

### Push Notifications con `ntfy` / HTTP (NUEVO en 3ª Edición)
Envío instantáneo de notificaciones Push a smartphones sin configurar servidores SMTP complejos.

```python
import requests

# Enviar notificación Push a la app móvil de ntfy (gratuita / open source)
topic = "mi_canal_privado_de_alertas"
requests.post(
    f"https://ntfy.sh/{topic}",
    data="El proceso de respaldo ha finalizado correctamente.".encode('utf-8'),
    headers={
        "Title": "Alerta del Sistema",
        "Priority": "high",
        "Tags": "white_check_mark,server"
    }
)
```

### Envío de Email con SMTP Estándar (`smtplib`)
```python
import smtplib
from email.message import EmailMessage

msg = EmailMessage()
msg['Subject'] = 'Reporte Diario'
msg['From'] = 'mi_correo@gmail.com'
msg['To'] = 'destino@example.com'
msg.set_content('Adjunto el reporte del día.')

with smtplib.SMTP_SSL('smtp.gmail.com', 465) as server:
    server.login('mi_correo@gmail.com', 'app_password')
    server.send_message(msg)
```

---

## Cap 21: Gráficos e Imágenes (`matplotlib` y `Pillow`)

### Generación de Gráficos (NUEVO en 3ª Edición - `matplotlib`)
```python
import matplotlib.pyplot as plt

# Datos para gráfico
categorias = ['Ene', 'Feb', 'Mar', 'Abr']
ventas = [1200, 1900, 1500, 2100]

plt.figure(figsize=(8, 4))
plt.plot(categorias, ventas, marker='o', color='b', linestyle='--')
plt.title('Ventas Mensuales')
plt.xlabel('Mes')
plt.ylabel('Monto ($)')
plt.grid(True)

# Guardar en archivo de imagen
plt.savefig('grafico_ventas.png', dpi=300)
plt.close()
```

### Edición de Imágenes (`Pillow` / `PIL`)
```python
from PIL import Image, ImageDraw

im = Image.open('foto.jpg')
width, height = im.size

# Transformaciones
cropped = im.crop((50, 50, 300, 300))
resized = im.resize((150, 150))
rotated = im.rotate(90)

# Dibujar sobre la imagen
draw = ImageDraw.Draw(im)
draw.rectangle([10, 10, 100, 100], outline='red', width=2)

im.save('salida_modificada.png')
```

---

## Cap 22: Reconocimiento de Texto en Imágenes - OCR (NUEVO en 3ª Edición)

Extracción automática de texto en imágenes (capturas de pantalla, escaneos) usando Tesseract OCR (`pytesseract`).

```python
from PIL import Image
import pytesseract

# Nota: Requiere tener instalado el motor Tesseract en el sistema operativo (e.g. `sudo apt install tesseract-ocr`)
image_path = 'captura_con_texto.png'

# Extraer texto de imagen
text = pytesseract.image_to_string(Image.open(image_path), lang='eng+spa')
print("Texto extraído por OCR:")
print(text)
```

---

## Cap 23: Automatización de Teclado y Ratón (`pyautogui`)

```python
import pyautogui

# Medidas de Seguridad Vitales (Failsafe)
pyautogui.FAILSAFE = True  # Mover el ratón a (0,0) aborta el script
pyautogui.PAUSE = 0.5

# Control del Ratón
screen_w, screen_h = pyautogui.size()
pyautogui.moveTo(100, 200, duration=0.25)
pyautogui.click(button='left')
pyautogui.rightClick()
pyautogui.scroll(-200)

# Control del Teclado
pyautogui.write('Hello World!', interval=0.05)
pyautogui.press('enter')
pyautogui.hotkey('ctrl', 'c')

# Reconocimiento de Botones en Pantalla
loc = pyautogui.locateOnScreen('boton_aceptar.png', confidence=0.9)
if loc:
    pyautogui.click(pyautogui.center(loc))
```

---

## Cap 24: Motores de Voz y Reconocimiento de Habla (NUEVO en 3ª Edición)

Sintetización de texto a voz (Text-to-Speech) y transcripción de audio a texto (Speech Recognition).

### Text-to-Speech (`pyttsx3`)
```python
import pyttsx3

# Inicializar motor de voz offline
engine = pyttsx3.init()

# Ajustar velocidad y volumen
engine.setProperty('rate', 150)    # Palabras por minuto
engine.setProperty('volume', 0.9)  # 0.0 a 1.0

# Hablar texto
engine.say("Proceso completado. Todos los archivos han sido guardados.")
engine.runAndWait()
```

### Reconocimiento de Voz - Speech to Text (`speech_recognition`)
```python
import speech_recognition as sr

# Inicializar reconocedor
recognizer = sr.Recognizer()

# Capturar audio desde micrófono o archivo WAV
with sr.Microphone() as source:
    print("Habla ahora...")
    audio = recognizer.listen(source, timeout=5)

try:
    # Transcribir usando el motor gratuito de Google
    text = recognizer.recognize_google(audio, language='es-ES')
    print(f"Transcripción: {text}")
except sr.UnknownValueError:
    print("No se pudo entender el audio")
except sr.RequestError as e:
    print(f"Error del servicio de reconocimiento: {e}")
```
