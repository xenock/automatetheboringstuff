# 04. PDF, Word, CSV, JSON y XML (Capítulos 17 y 18 - 3ª Edición)

Referencia para lectura, procesamiento y generación de documentos PDF, Microsoft Word, CSV, JSON y documentos XML.

---

## Cap 17: Documentos PDF y Word (`pypdf`, `python-docx`)

### Procesamiento de PDFs (`pypdf`)
```python
from pypdf import PdfReader, PdfWriter

# Lectura y extracción de texto
reader = PdfReader('documento.pdf')
print(f"Total de páginas: {len(reader.pages)}")

first_page_text = reader.pages[0].extract_text()

# Creación, unión (Merge) y encriptación
writer = PdfWriter()
writer.add_page(reader.pages[0])  # Copiar primera página

# Proteger con contraseña
writer.encrypt('supersecretpassword')

with open('protegido.pdf', 'wb') as f:
    writer.write(f)
```

### Documentos Microsoft Word (`python-docx`)
```python
import docx

# Leer documento existente
doc = docx.Document('contrato.docx')
for p in doc.paragraphs:
    if p.text:
        print(p.text)

# Crear y formatear nuevo documento
new_doc = docx.Document()
new_doc.add_heading('Informe Ejecutivo', 0)

# Párrafos y Runs (Estilos de texto)
p = new_doc.add_paragraph('Este informe contiene datos ')
p.add_run('confidenciales').bold = True
p.add_run(' y requiere aprobación.').italic = True

# Añadir tablas
table = new_doc.add_table(rows=2, cols=2)
table.cell(0, 0).text = 'Métrica'
table.cell(0, 1).text = 'Valor'
table.cell(1, 0).text = 'Usuarios'
table.cell(1, 1).text = '1,500'

new_doc.save('informe.docx')
```

---

## Cap 18: CSV, JSON y Archivos XML (`csv`, `json`, `xml.etree.ElementTree`)

### Archivos CSV (Standard Library)
```python
import csv

# DictReader / DictWriter (Recomendado por legibilidad y mapeo directo a dicts)
with open('usuarios.csv', mode='r', encoding='utf-8') as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(f"Nombre: {row['Nombre']}, Email: {row['Email']}")

with open('salida.csv', mode='w', newline='', encoding='utf-8') as f:
    fieldnames = ['Nombre', 'Edad', 'Rol']
    writer = csv.DictWriter(f, fieldnames=fieldnames)
    writer.writeheader()
    writer.writerow({'Nombre': 'Alice', 'Edad': 28, 'Rol': 'Admin'})
```

### Serialización JSON (Standard Library)
```python
import json

# String JSON -> Dict de Python
data = json.loads('{"id": 1, "active": true, "tags": ["python", "dev"]}')

# Dict de Python -> String JSON
json_string = json.dumps(data, indent=2, sort_keys=True)
```

### Documentos XML (NUEVO en 3ª Edición - `xml.etree.ElementTree`)
Procesamiento nativo de estructuras jerárquicas XML.

```python
import xml.etree.ElementTree as ET

xml_data = '''<?xml version="1.0"?>
<catalog>
   <book id="bk101">
      <author>Gambardella, Matthew</author>
      <title>XML Developer's Guide</title>
      <price>44.95</price>
   </book>
   <book id="bk102">
      <author>Ralls, Kim</author>
      <title>Midnight Rain</title>
      <price>5.95</price>
   </book>
</catalog>
'''

# 1. Parsear desde String o Archivo (ET.parse('datos.xml'))
root = ET.fromstring(xml_data)

# Tag raíz y atributos
print(f"Tag raíz: {root.tag}")

# 2. Buscar elementos (find / findall)
for book in root.findall('book'):
    book_id = book.get('id')  # Atributos del nodo
    title = book.find('title').text
    price = float(book.find('price').text)
    print(f"[{book_id}] {title} - ${price}")

# 3. Crear y Modificar Estructuras XML
new_root = ET.Element('config')
server_node = ET.SubElement(new_root, 'server', port="8080")
server_node.text = "localhost"

# Convertir a String o guardar en archivo
tree = ET.ElementTree(new_root)
tree.write('config.xml', encoding='utf-8', xml_declaration=True)
```
