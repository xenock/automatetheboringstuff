# 01. Fundamentos de Python (Capítulos 1 al 8 - 3ª Edición)

Referencia rápida sintáctica de los conceptos fundamentales de Python basados en la **3ª Edición** de *Automate the Boring Stuff with Python*.

---

## Cap 1: Conceptos Básicos de Python

### Operadores Matemáticos y Tipos Básicos
```python
# Tipos primarios: int, float, str, bool
print(2 + 3 * 6)        # 20 (Precedencia estándar)
print(23 // 7)          # 3  (División entera / Floor division)
print(23 % 7)           # 2  (Módulo / Resto)
print(2 ** 5)           # 32 (Exponenciación)

# Concatenación y replicación de cadenas
"Alice" + "Bob"         # 'AliceBob'
"Alice" * 3             # 'AliceAliceAlice'

# I/O Básico y Conversiones de Tipo
name = input("Tu nombre: ")
age = int(input("Tu edad: "))  # Conversión str -> int
print(f"Hola {name}, tienes {age} años. Longitud: {len(name)}")
```

---

## Cap 2: Control de Flujo e `if-else`

### Operadores de Comparación y Booleanos
`==`, `!=`, `<`, `>`, `<=`, `>=` | Operadores: `and`, `or`, `not`

```python
# Evaluación en cortocircuito
if name == 'Alice' and age > 18:
    print('Acceso concedido')
elif name == 'Bob' or not (age < 12):
    print('Acceso secundario')
else:
    print('Acceso denegado')
```

---

## Cap 3: Bucles (`while`, `for`, `range`)

```python
# Bucle while con break / continue
while True:
    name = input('Introduce "secret": ')
    if name == 'secret':
        break
    elif name == 'skip':
        continue
    print('Intento fallido')

# Bucle for y rango: range(start, stop, step)
for i in range(0, 10, 2):  # 0, 2, 4, 6, 8
    print(i)

# Sumatorio idiomático
total = sum(range(101))    # Suma de 0 a 100 (5050)
```

---

## Cap 4: Funciones

```python
# Definición de función con argumentos nombrados y valores por defecto
def greet(name, greeting='Hola', end_char='!'):
    """Retorna un saludo formateado."""
    if not name:
        return None  # Retorno explícito de None
    return f"{greeting}, {name}{end_char}"

print(greet('Carlos', end_char='.')) # Keyword arguments

# Modificación de ámbito global
global_var = 100

def modify_global():
    global global_var
    global_var = 200
```

---

## Cap 5: Depuración (Debugging, Exceptions & Logging)

### Excepciones y Assertions
```python
# Excepciones personalizadas y captura
try:
    result = 10 / 0
except ZeroDivisionError as e:
    print(f"Error detectado: {e}")

# Assertions (Sanity Checks)
pod_color = 'red'
assert pod_color in ['red', 'green'], 'El color debe ser rojo o verde'
```

### Módulo de Logging (Reemplazo profesional de `print`)
```python
import logging

logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(levelname)s - %(message)s'
)

logging.debug('Inicio del programa')
logging.info('Procesando datos...')
logging.warning('Uso elevado de memoria')
logging.error('No se pudo conectar a la BD')
logging.critical('Sistema colapsado')

# Desactivar logs en producción (hasta nivel CRITICAL)
logging.disable(logging.CRITICAL)
```

---

## Cap 6: Listas y Tuplas

### Slicing, Métodos y Referencias
```python
spam = ['cat', 'bat', 'rat', 'elephant']

# Indexing & Slicing
print(spam[-1])         # 'elephant'
print(spam[1:3])        # ['bat', 'rat']

# Métodos mutadores de listas
spam.append('dog')      # Agrega al final
spam.insert(1, 'chicken') # Inserta en índice 1
spam.remove('bat')      # Elimina primera aparición
spam.sort(reverse=True) # Ordena in-place
spam.reverse()          # Invierte in-place

# Tuplas (inmutables)
my_tuple = (1, 2, 3)

# Copias de listas (shallow vs deep)
import copy
original = [[1, 2], [3, 4]]
deep_copy = copy.deepcopy(original)
```

---

## Cap 7: Diccionarios y Estructuras de Datos

```python
user = {'name': 'Alice', 'age': 30, 'role': 'admin'}

# Métodos keys(), values(), items()
for k, v in user.items():
    print(f"{k}: {v}")

# get() con valor por defecto y setdefault()
age = user.get('age', 0)
user.setdefault('theme', 'dark')  # Asigna 'dark' si no existe la clave 'theme'

# Pretty Printing (pprint)
import pprint
pprint.pprint(user, indent=2)
formatted_str = pprint.pformat(user)
```

---

## Cap 8: Cadenas y Edición de Texto

```python
# Raw Strings & Escape Characters
path = r'C:\Users\News\test.txt'

# Métodos de String
s = "  Hello World  "
s.upper()                 # "  HELLO WORLD  "
s.strip()                 # "Hello World"
", ".join(['a', 'b'])     # "a, b"
"a,b,c".split(',')        # ['a', 'b', 'c']
"123".rjust(5, '0')       # "00123"
"Hello".startswith("He")  # True

# Portapapeles del sistema (pyperclip)
import pyperclip
pyperclip.copy('Texto copiado')
text = pyperclip.paste()
```
