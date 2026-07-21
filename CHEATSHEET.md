# Executive Python Automation Cheat Sheet (3rd Edition - 24 Chapters)

Hoja de referencia rápida unificada de comandos, APIs y sintaxis para la **3ª Edición** de *Automate the Boring Stuff with Python* (Capítulos 1 al 24).

---

## 1. Basics, Flow Control & Data Structures (Cap. 1 - 8)

```python
# I/O & Types: print(), input(), len(), int(), str(), float()
# Flow Control: if/elif/else, while/break/continue, for i in range(start, stop, step)
# Functions: def fn(a, b=1, *args, **kwargs): return val
# Slicing: arr[start:stop:step] | arr[::-1] (Reverse)
# Comprehensions: [x**2 for x in range(10) if x % 2 == 0] | {k: v for k, v in zip(keys, vals)}
# Dicts: d.get(key, default) | d.setdefault(key, default) | pprint.pprint(d)
# Copy: import copy; deep = copy.deepcopy(nested_obj)
# Strings: s.strip(), s.split(','), ", ".join(list), f"{var:.2f}", r"raw\string"
# Clipboard: import pyperclip; pyperclip.copy("txt"); t = pyperclip.paste()
```

---

## 2. Regex, Files & CLI Programs (Cap. 9 - 12)

```python
# Regex (re)
import re
r = re.compile(r'(\d{3})-(\d{3}-\d{4})', re.VERBOSE | re.IGNORECASE)
m = r.search("415-555-1234"); matches = r.findall(txt); clean = r.sub(r'\1-***', txt)

# Files (pathlib.Path & shelve)
from pathlib import Path
p = Path.home() / 'docs' / 'f.txt'; p.write_text("txt"); txt = p.read_text(); p.exists()
import shelve; db = shelve.open('mydata'); db['key'] = obj; db.close()

# OS & Zip (shutil, send2trash, zipfile)
import shutil, send2trash, zipfile, os
shutil.copy(src, dst); shutil.copytree(src_d, dst_d); send2trash.send2trash(path)
with zipfile.ZipFile('a.zip', 'w') as z: z.write('f.txt')

# CLI Tools (argparse) - Cap 12
import argparse
parser = argparse.ArgumentParser(); parser.add_argument('file'); parser.add_argument('-v', '--verbose', action='store_true')
args = parser.parse_args()
```

---

## 3. Web Scraping, Excel, Google Sheets & SQLite (Cap. 13 - 16)

```python
# HTTP & Scraping (requests, bs4, selenium)
import requests; r = requests.get(url); r.raise_for_status()
from bs4 import BeautifulSoup; soup = BeautifulSoup(r.text, 'html.parser'); elems = soup.select('div.main p')
from selenium import webdriver; from selenium.webdriver.common.by import By
driver = webdriver.Chrome(); driver.get(url); driver.find_element(By.ID, 'user').send_keys('abc')

# Excel (openpyxl) & Google Sheets (ezsheets)
import openpyxl; wb = openpyxl.load_workbook('f.xlsx'); sheet = wb.active; v = sheet['A1'].value
import ezsheets; ss = ezsheets.Spreadsheet('SHEET_ID'); sheet = ss[0]; sheet['A1'] = 'val'

# SQLite Databases (sqlite3) - Cap 16
import sqlite3
with sqlite3.connect('db.sqlite') as conn:
    conn.execute('CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT)')
    conn.execute('INSERT INTO users (name) VALUES (?)', ('Alice',))
    users = conn.execute('SELECT * FROM users').fetchall()
```

---

## 4. PDF, Word, CSV, JSON & XML (Cap. 17 - 18)

```python
# PDF & Word (pypdf, python-docx)
from pypdf import PdfReader, PdfWriter
txt = PdfReader('f.pdf').pages[0].extract_text()
import docx; doc = docx.Document(); doc.add_heading('Title'); doc.add_paragraph('Txt'); doc.save('out.docx')

# CSV, JSON & XML (csv, json, xml.etree.ElementTree)
import csv, json
r = csv.DictReader(open('f.csv')); w = csv.DictWriter(open('out.csv', 'w'), fieldnames=['a']); w.writeheader()
data = json.loads(json_str); json_str = json.dumps(data, indent=2)

import xml.etree.ElementTree as ET # XML - Cap 18
root = ET.fromstring(xml_txt); title = root.find('book').find('title').text
```

---

## 5. Time, Push Notifications, Graphs, OCR, GUI & Speech (Cap. 19 - 24)

```python
# Time & Threads & Subprocess (Cap 19)
import time, datetime, threading, subprocess
time.sleep(1); now = datetime.datetime.now(); threading.Thread(target=fn).start()
subprocess.run(['ls', '-la'], capture_output=True, text=True)

# Push Notifications & Email (Cap 20)
import requests, smtplib
requests.post('https://ntfy.sh/my_topic', data='Alerta push'.encode('utf-8'))

# Graphs (matplotlib) & Images (Pillow) (Cap 21)
import matplotlib.pyplot as plt; plt.plot([1,2], [3,4]); plt.savefig('chart.png'); plt.close()
from PIL import Image; im = Image.open('f.jpg'); im.resize((100,100)).save('out.jpg')

# OCR - Text in Images (pytesseract) (Cap 22)
import pytesseract; txt = pytesseract.image_to_string(Image.open('ocr.png'))

# GUI Automation (pyautogui) (Cap 23)
import pyautogui; pyautogui.FAILSAFE = True
pyautogui.moveTo(100, 200); pyautogui.click(); pyautogui.write('hello'); pyautogui.hotkey('ctrl', 'c')

# Text-to-Speech & Speech Recognition (pyttsx3, speech_recognition) (Cap 24)
import pyttsx3; engine = pyttsx3.init(); engine.say("Hola"); engine.runAndWait()
import speech_recognition as sr; r = sr.Recognizer()
# text = r.recognize_google(audio, language='es-ES')
```
