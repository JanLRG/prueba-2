# Guía de instalación y ejecución desde cero

## Requisitos

- **Python 3.9 o superior** (el código usa anotaciones como `list[dict]`).
- **Tkinter** (incluido en Python).
- No requiere instalar librerías externas: usa solo `sqlite3`, `decimal`, `tkinter` y otros módulos estándar.

Verifica tu versión:

```bash
python --version
```

## 1. Instalar Python

- **Windows / macOS:** descarga el instalador desde https://www.python.org/downloads/. En Windows marca **"Add Python to PATH"** y deja activada la opción **tcl/tk and IDLE**.
- **Linux (Debian/Ubuntu):**
  ```bash
  sudo apt install python3 python3-tk
  ```

Comprueba que Tkinter funcione:

```bash
python -m tkinter
```

Debe abrirse una ventana de prueba.

## 2. Obtener el proyecto

```bash
git clone <URL-DEL-REPOSITORIO>
cd <carpeta-del-repositorio>
```

(También puedes descargar el ZIP desde GitHub y descomprimirlo.)

## 3. Ejecutar

```bash
python banco.py
```

En Linux/macOS puede ser `python3 banco.py`.

## 4. Base de datos

No hay que crearla manualmente. Al primer arranque se genera `banco.db` junto a `banco.py` con las tablas `cuentas` y `movimientos`. Los datos se conservan entre ejecuciones.

**Reiniciar con datos limpios:** cierra la aplicación y elimina el archivo `banco.db`.

## Problemas frecuentes

| Problema | Solución |
|---|---|
| `ModuleNotFoundError: No module named 'tkinter'` | Instala `python3-tk` (Linux) o reinstala Python con tcl/tk (Windows/macOS). |
| `TypeError: 'type' object is not subscriptable` | Tu Python es anterior a 3.9. Actualiza. |
| Mensaje "La base de datos existente usa un esquema anterior" | Elimina `banco.db` y vuelve a ejecutar. |
