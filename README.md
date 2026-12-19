# Evaluación Diagnóstica - Razonamiento Numérico (50 Preguntas)

Plataforma de evaluación interactiva, estandarizada, responsiva (PC y móvil) y segura diseñada para Bachillerato General Unificado (BGU) y nivel preuniversitario.

## 🚀 Despliegue en GitHub Pages

1. Crea un repositorio en GitHub.
2. Sube estos 4 archivos a la rama principal (`main` o `master`):
   - `index.html`
   - `index.css`
   - `index.js`
   - `README.md`
3. Ve a **Settings > Pages** en tu repositorio de GitHub.
4. En **Source**, selecciona la rama donde subiste los archivos y guarda.
5. GitHub Pages te entregará la URL pública del examen.

## 📋 Características Principales

- **50 Reactivos Estandarizados con Opciones Aleatorizadas**: Incluye el ejercicio 33 actualizado (porcentaje directo) y 10 reactivos nuevos de refuerzo.
- **Temporizador Estricto de 60 Minutos**: Persistente ante recargas o cierres accidentales mediante `localStorage`.
- **Retroalimentación Protegida por Contraseña**: Al terminar, el estudiante solo visualiza sus aciertos, nota sobre 10, porcentaje y reporte de infracciones. El solucionario paso a paso se desbloquea únicamente con la clave del docente (`CENES2026`).
- **Control de Intentos**: Permite 1 evaluación inicial y máximo 1 intento adicional (2 intentos en total).
- **Renderizado Matemático KaTeX**: Expresiones formateadas dinámicamente con `$ ... $` y `$$ ... $$`.
- **Modo Kiosko, Alerta Sonora y Anti-Fraude**:
  - Exige registro previo de datos y pantalla completa obligatoria.
  - Emite **3 pitidos suaves** (Web Audio API) tanto en PC como en celular ante cada intento de copia, cambio de pestaña o salida de pantalla completa.
  - Bloqueo de menú contextual (clic derecho), selección de texto y combinaciones de teclas (`F12`, `Ctrl+C`, `Ctrl+V`, `PrintScreen`, etc.).
  - Auto-envío al acumular 3 infracciones con registro detallado de hora y motivo.
  - Interfaz completamente adaptable para smartphones, tablets y computadoras.