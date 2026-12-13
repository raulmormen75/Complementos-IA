# Investigación profesional · Adaptación 0.1.2

Paquete individual para Antigravity, basado en Investigación profesional 1.0.14 de ChatGPT (13 de diciembre de 2026). Incluye las cinco habilidades: [Investigación profesional](skills/investigacion-profesional/SKILL.md), [Investigación profunda](skills/investigacion-profunda/SKILL.md), [Redacción de investigación](skills/redaccion-de-investigacion/SKILL.md), [Contrastar evidencia](skills/contrastar-evidencia/SKILL.md) y [Gráficos](skills/graficar-analizar/SKILL.md). No requiere instalar los otros complementos del repositorio. La ruta histórica se conserva para no romper instalaciones previas.

## Instalar únicamente este complemento

En una terminal con Git y Antigravity CLI disponibles, ejecuta:

```sh
git clone https://github.com/raulmormen75/Complementos-IA.git
cd Complementos-IA
agy plugin validate ./adaptaciones/investigacion-profunda
agy plugin install ./adaptaciones/investigacion-profunda
agy plugin list
```

Si ya tienes el repositorio, usa `git pull` antes de validar e instalar. No ejecutes el instalador general de los tres complementos si solo necesitas Investigación profesional. El manifiesto de Gemini CLI puede generar una advertencia de archivo ajeno a Antigravity; revisa los resultados de validación y no instales si hay errores. Las instrucciones de instalación se cotejaron con la [documentación oficial de Antigravity](https://antigravity.google/docs/build-plugins/).

En Gemini CLI, la alternativa es `gemini extensions install ./adaptaciones/investigacion-profunda`. En Gemini Apps, importa las habilidades aceptadas por separado; sus capacidades de ejecución y coordinación pueden ser distintas.

## Dependencias opcionales para gráficos

La investigación y redacción no requieren instalar dependencias adicionales. Para la ruta gráfica básica, usa Node.js o el respaldo Python 3.11+ incluido. Para SQL avanzado, Excel y exportaciones especializadas, con Node.js 24.10+ instala el runtime local fuera del paquete; no se requieren cuentas externas ni créditos de terceros. El archivo [runtime/package.json](runtime/package.json) conserva las versiones fijadas del runtime gráfico.

Linux/macOS (desde la raíz del repositorio):

```sh
runtime="$HOME/.gemini/antigravity/plugin_data/investigacion-profunda/runtime"
mkdir -p "$runtime"
cp adaptaciones/investigacion-profunda/runtime/package.json "$runtime/"
npm install --prefix "$runtime"
```

Windows PowerShell:

```powershell
$runtime = Join-Path $HOME '.gemini\antigravity\plugin_data\investigacion-profunda\runtime'
New-Item -ItemType Directory -Force $runtime | Out-Null
Copy-Item adaptaciones/investigacion-profunda/runtime/package.json $runtime
npm.cmd install --prefix $runtime
```

Pasa esa ruta como `--runtime` a los scripts que lo admitan, según su ayuda. Los motores y paquetes son opcionales; comprueba su disponibilidad y sus licencias. No actives facturación. Si no hay búsqueda web, render, subagentes o acceso a fuentes, declara la limitación y no presentes resultados inexistentes como verificados.

## Verificación y límites

- Se cotejaron 63 archivos de texto del origen; 61 coincidieron exactamente en el respaldo y dos manifiestos omiten el correo personal. Las cinco habilidades se adaptaron conservando su contenido y añadiendo compatibilidad con el entorno. El paquete incluye los motores previamente respaldados y los scripts Python de contingencia.
- Faltan tres imágenes originales de marca, no necesarias para el procedimiento documental. Dos recursos grandes del respaldo histórico se conservan sin cotejo byte a byte con la versión actual. Consulta el [estado del respaldo](../../investigacion-profunda/RESPALDO.md).
- La revisión de esta versión es estática; aún no se ha ejecutado `agy plugin validate` ni una investigación de prueba en Antigravity. Las [pruebas anteriores](../PRUEBAS.md) corresponden a una revisión previa y no prueban esta versión.
- Las pautas de estilo y bibliografía proceden del autor; pueden ajustarse a las preferencias del nuevo usuario. Se conservan los avisos y licencias de terceros; el repositorio contiene una propuesta de licencia, no una concesión automática de licencia MIT.
