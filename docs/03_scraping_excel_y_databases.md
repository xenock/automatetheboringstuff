# 03. Web Scraping, Excel, Google Sheets y SQLite (Capítulos 13 al 16 - 3ª Edición)

Referencia para recolección de datos web, manipulación de hojas de cálculo y persistencia relacional con bases de datos SQLite.

---

## Cap 13: Web Scraping (`requests`, `bs4`, `selenium`)

### Peticiones HTTP y Descargas (`requests`)
```python
import requests

res = requests.get('https://automatetheboringstuff.com/files/rj.txt')
res.raise_for_status() # Lanza HTTPError si status != 200

# Descarga eficiente por bloques para archivos pesados
with open('RomeoAndJuliet.txt', 'wb') as f:
    for chunk in res.iter_content(100000):
        f.write(chunk)
```

### Parsing HTML con CSS Selectors (`bs4`)
```python
from bs4 import BeautifulSoup
import requests

res = requests.get('https://example.com')
soup = BeautifulSoup(res.text, 'html.parser')

# Selección CSS
elements = soup.select('div.article p.author')
first_link = soup.select_one('a.external-link')

# Extracción de contenido y atributos
text = first_link.getText()
url = first_link['href']
```

### Automatización y Browsing Dinámico (`selenium`)
```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys

driver = webdriver.Chrome()
driver.get('https://example.com/login')

# Localización de elementos e interacción
user_input = driver.find_element(By.CSS_SELECTOR, '#username')
user_input.send_keys('mi_usuario')

pass_input = driver.find_element(By.NAME, 'password')
pass_input.send_keys('mi_clave' + Keys.ENTER)

driver.quit()
```

---

## Cap 14: Hojas de Cálculo Excel (`openpyxl`)

```python
import openpyxl

# Cargar y modificar Workbook existente
wb = openpyxl.load_workbook('ventas.xlsx')
sheet = wb.active

# Acceso y modificación de celdas
cell_val = sheet['A1'].value
sheet['B2'] = 1500.50
sheet['B3'] = "=SUM(B1:B2)"  # Asignación de fórmula

# Iterar sobre filas con valores puros
for row in sheet.iter_rows(min_row=1, max_row=10, values_only=True):
    print(row)

# Guardar cambios
wb.save('ventas_actualizado.xlsx')
```

---

## Cap 15: Google Sheets (`ezsheets`)

```python
import ezsheets

# Requiere credenciales de la API de Google (credentials.json)
ss = ezsheets.Spreadsheet('ID_DEL_SPREADSHEET')
sheet = ss[0]  # Primera pestaña

sheet['A1'] = 'Producto'
sheet['B1'] = 'Precio'

# Operaciones por filas y columnas completas
sheet.updateRow(2, ['Laptop', 1200])
all_rows = sheet.getRows()

# Exportación directa
ss.downloadAsExcel('hoja_backup.xlsx')
```

---

## Cap 16: Bases de Datos SQLite (NUEVO en 3ª Edición)

Uso del módulo nativo `sqlite3` de la Standard Library para almacenar y consultar datos estructurados mediante SQL.

```python
import sqlite3

# Conexión a archivo de base de datos (o ':memory:' para BD temporal en RAM)
conn = sqlite3.connect('app_database.db')
cursor = conn.cursor()

# 1. Crear Tabla
cursor.execute('''
    CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL,
        email TEXT UNIQUE NOT NULL,
        created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    )
''')

# 2. Inserción con Parámetros Seguros (Previene SQL Injection)
user_data = ('Alice', 'alice@example.com')
cursor.execute('INSERT INTO users (name, email) VALUES (?, ?)', user_data)

# Inserción masiva de tuplas (executemany)
users_list = [
    ('Bob', 'bob@example.com'),
    ('Charlie', 'charlie@example.com')
]
cursor.executemany('INSERT INTO users (name, email) VALUES (?, ?)', users_list)

# Confirmar transacción
conn.commit()

# 3. Consulta de Datos (SELECT)
cursor.execute('SELECT id, name, email FROM users WHERE name = ?', ('Alice',))
user = cursor.fetchone()  # Devuelve una sola tupla o None
print(f"Usuario encontrado: {user}")

cursor.execute('SELECT * FROM users')
all_users = cursor.fetchall()  # Devuelve lista de tuplas

# 4. Context Manager (Cierre y rollback automático en caso de excepción)
with sqlite3.connect('app_database.db') as db_conn:
    db_conn.execute('DELETE FROM users WHERE id = ?', (1,))
    # Commit automático al salir del bloque with
```
