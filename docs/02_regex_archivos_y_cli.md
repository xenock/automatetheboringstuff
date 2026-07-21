# 02. Regex, Manejo de Archivos y Programas CLI (Capítulos 9 al 12 - 3ª Edición)

Referencia de expresiones regulares, persistencia de archivos, administración de carpetas y creación de herramientas de línea de comandos.

---

## Cap 9: Expresiones Regulares (`re`)

```python
import re

# Compilación con Flags (IGNORECASE, VERBOSE, DOTALL)
phone_regex = re.compile(r'''
    (\d{3}|\(\d{3}\))?       # Código de área (opcional)
    (\s|-|\.)?               # Separador
    (\d{3})                  # Primeros 3 dígitos
    (\s|-|\.)                # Separador
    (\d{4})                  # Últimos 4 dígitos
''', re.VERBOSE | re.IGNORECASE)

# 1. search(): Primera coincidencia
match = phone_regex.search('Mi teléfono es (415)-555-4242')
if match:
    print(match.group(0))    # '(415)-555-4242'
    print(match.group(1))    # '(415)'

# 2. findall(): Lista de coincidencias/tuplas
all_matches = phone_regex.findall('Llama al 415-555-4242 o al 212-555-0000')

# 3. sub(): Reemplazo de texto con grupos
censored = phone_regex.sub(r'\1-***-****', 'Contacto: 415-555-4242')
```

---

## Cap 10: Lectura y Escritura de Archivos (`pathlib` y `shelve`)

### Uso de `pathlib.Path` (Estándar Moderno)
```python
from pathlib import Path

# Construcción de rutas multiplataforma con el operador /
data_dir = Path.home() / 'app_data' / 'logs'
data_dir.mkdir(parents=True, exist_ok=True) # Crear carpetas

file_path = data_dir / 'output.txt'

# Lectura / Escritura directa de cadenas
file_path.write_text('Línea 1\nLínea 2', encoding='utf-8')
content = file_path.read_text(encoding='utf-8')

# Atributos de ruta
print(file_path.name)     # 'output.txt'
print(file_path.stem)     # 'output'
print(file_path.suffix)   # '.txt'
print(file_path.exists()) # True
```

### Persistencia de Objetos con `shelve`
```python
import shelve

# Guardar estructuras complejas directamente en disco
with shelve.open('mydata') as db:
    db['config'] = {'theme': 'dark', 'font_size': 14}

# Cargar datos
with shelve.open('mydata') as db:
    config = db.get('config', {})
```

---

## Cap 11: Organización de Archivos (`shutil`, `send2trash`, `zipfile`)

```python
import shutil
import send2trash
import zipfile
import os
from pathlib import Path

# Copiar, mover y renombrar
shutil.copy('origen.txt', 'destino.txt')
shutil.copytree('carpeta_origen', 'backup_carpeta')
shutil.move('origen.txt', 'subcarpeta/origen.txt')

# Borrado seguro (Papelera de reciclaje)
send2trash.send2trash('archivo_obsoleto.txt')

# Recorrido de árboles de directorio (os.walk)
for folder_name, subfolders, filenames in os.walk(Path.cwd()):
    for filename in filenames:
        if filename.endswith('.log'):
            print(f"Log encontrado: {folder_name}/{filename}")

# Compresión y extracción ZIP
with zipfile.ZipFile('archive.zip', 'w', compression=zipfile.ZIP_DEFLATED) as zf:
    zf.write('documento.pdf')

with zipfile.ZipFile('archive.zip', 'r') as zf:
    zf.extractall('extraido/')
```

---

## Cap 12: Diseño y Despliegue de Programas CLI (NUEVO en 3ª Edición)

Construcción de scripts ejecutables de consola profesionales usando `argparse` y `sys.argv`.

### Shebang Executable en Linux/macOS
Añade al inicio de tu script Python (`tool.py`):
```python
#!/usr/bin/env python3
```
Dar permisos en terminal: `chmod +x tool.py`

### Parsing Avanzado de Argumentos de Consola (`argparse`)
```python
#!/usr/bin/env python3
import argparse
import sys

def main():
    parser = argparse.ArgumentParser(
        description="Herramienta CLI para automatización de archivos"
    )
    
    # Argumento posicional obligatorio
    parser.add_argument('filename', help="Archivo objetivo a procesar")
    
    # Argumento opcional con flag (v.g. -v / --verbose)
    parser.add_argument('-v', '--verbose', action='store_true', help="Activar salida detallada")
    
    # Argumento opcional con valor predeterminado e int conversion
    parser.add_argument('-c', '--count', type=int, default=1, help="Número de repeticiones")
    
    args = parser.parse_args()
    
    if args.verbose:
        print(f"Procesando {args.filename} {args.count} veces...")
        
    for _ in range(args.count):
        print(f"Ejecutando sobre {args.filename}")

if __name__ == '__main__':
    main()
```
