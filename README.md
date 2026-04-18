# Proyectos-CODEX
Son proyectos que he ido realizando con la herramienta CODES de OPENAI

# Gacha Táctico (prototipo web)

Juego de combate por turnos con cartas por personaje y animación de impactos tipo **low FPS**.

## Cómo probarlo en Windows

### Opción 1 (recomendada): con Python
1. Abre **PowerShell** en la carpeta del proyecto.
2. Ejecuta:
   ```powershell
   py -m http.server 8000
   ```
   > Si `py` no funciona, prueba: `python -m http.server 8000`
3. Abre en tu navegador:
   - <http://localhost:8000/index.html>

### Opción 2: abrir el archivo directo
- Haz doble clic en `index.html`.
- Funciona para este prototipo, pero usar servidor local (Opción 1) evita problemas en proyectos web más grandes.

## Controles
- **🎲 Tirada Gacha**: recluta un héroe o mejora al personaje activo.
- **Cartas**: usa una carta del personaje activo durante tu turno.
- **Click en personaje aliado**: cambia el personaje activo.
- **Terminar turno**: pasa al turno enemigo.

## Requisitos
- Navegador moderno (Chrome, Edge, Firefox).
- Opcional: Python 3 para servidor local.
