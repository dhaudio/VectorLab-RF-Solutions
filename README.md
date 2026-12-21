<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="doc/logo-light.png">
    <img alt="RF Solutions" src="doc/logo-dark.png" width="260">
  </picture>
</p>

# VectorLab · RF Solutions

Herramienta de laboratorio RF para equipos de **micrófonos inalámbricos e IEM**.
Mide antenas, cables, filtros y distribuidores con un VNA económico y da el
veredicto **justo en las frecuencias que coordinaste en SoundBase**.

*RF lab tool for wireless mic / IEM crews: antennas, cables, filters and antenna
distribution, judged at your SoundBase-coordinated frequencies.*


## Qué hace / what it does

- **Antena:** ROE, LogMag, R/X y carta de Smith superpuestas, ancho de banda 2:1 y consejo de alargar o acortar.
- **Cable:** pérdida (S21 o S11 de un solo extremo), longitud, fallos (distancia a fallo) y factor de velocidad.
- **Filtro y distribución:** comprueba que todas tus frecuencias pasen; detecta paso banda, paso bajo, paso alto y banda eliminada.
- **SoundBase:** carga tus frecuencias coordinadas por la Live Report API, o usa el preajuste UHF 470–700 MHz.
- **Calibración guiada** OPEN/SHORT/LOAD/THRU, con calibraciones guardadas e importar/exportar.
- **Informe** imprimible y exportación Touchstone (.s1p/.s2p), CSV y PNG.

## Pantallas / screens

### Antena / antenna
![Antena — ROE, LogMag, R/X y Smith](doc/antena.png)

### Cable
![Cable — pérdida S21](doc/cable.png)

### Filtro y distribución / filter & distribution
![Filtro — banda de paso](doc/filtro.png)

## VNA compatibles / supported VNAs

| VNA | Conexión | Calibración |
| --- | --- | --- |
| **LiteVNA 64** | USB (protocolo V2) | En el programa |
| **NanoVNA V2 / V2.2 / V2 Plus / V2 Plus4** | USB (protocolo V2) | En el programa |
| **NanoVNA-H / NanoVNA-H4** (también firmware DiSlord o Breeze) | USB (consola de texto) | Del aparato o del programa |
| **SV4401A** | USB (consola de texto) | Del aparato |

Rango útil: cubre toda la banda UHF de micrófonos (470–700 MHz) y más.
Requiere un navegador con Web Serial (**Chrome** o **Edge**) o la versión de escritorio.

> Nota: probado con equipos simulados que hablan el mismo protocolo; aún sin verificar con hardware real.

## Abrir la aplicación / open the app

Descarga `index.html` y ábrelo en Chrome o Edge, o visita la página publicada
(GitHub Pages) si está activada.

---

© 2026 · RF Solutions. Todos los derechos reservados. Software propietario; consulta `LICENSE`.
El código de la aplicación está ofuscado a propósito.
