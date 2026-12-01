# CubeSat UD34 — Práctica 5: enrutamiento de la PCB-2 (OBC / ADCS / COM)

Diseño de Productos Electrónicos, Universidad de Antioquia, 2026-2.

- **Integrantes:** Juan José Vásquez Urrutia y Jorge Andrés Urrea Franco.
- **Tarjeta:** PCB-2 OBC/ADCS/COM, 95.89 × 90.17 mm, 4 capas (pila JLC04161H-7628 de JLCPCB, 1.6 mm).
- **Versión evaluable:** etiqueta `P5-v1.1`. La versión asistida, que es la de fabricación, es `PCB_manual.PcbDoc`.
- **Herramienta:** Altium Designer 26.9.

## Cómo abrir el proyecto

Abrir `altium/P5_V01_Vasquez_Urrea CubeSat_PCB_2/P5_V01_Vasquez_Urrea CubeSat_PCB_2.PrjPcb` con *File » Open Project*. El proyecto tiene dos PCB con la misma ubicación de componentes:

| Documento | Versión | DRC |
|---|---|---|
| `PCB_manual.PcbDoc` | Asistida, enrutada a mano. Es la que se fabrica y se cotiza | 2 violaciones, justificadas en el informe |
| `PCB_automático2.PcbDoc` | Automática, resultado de Situs sin correcciones | 234 violaciones, 238 de 271 conexiones |

Las librerías propias y descargadas están en `Librerias/` y el proyecto las encuentra por ruta relativa.

## Carpetas

| Carpeta | Qué hay |
|---|---|
| `altium/` | Proyecto nativo: esquemáticos, las dos PCB, el plano de Draftsman (`PCB2_Draftsman.PCBDwf`), `PCB.PcbLib`, `Librerias/`, `OutJob`, `BOM/` y el documento CAM de la revisión de los Gerber |
| `fabricacion/` | Salidas de la versión asistida: `Gerber/`, `NC Drill/`, `BOM/` (variantes de ingeniería y de vuelo) y el plano de Draftsman en PDF (cotas, pila, tabla de taladros y vista de ensamble) |
| `verificacion/` | Reportes del DRC de las dos versiones |
| `costos/` | `P5_comparacion_y_cotizaciones.xlsx` (comparación entre versiones, cotización de fabricación para 5, 10, 100 y 1000 tarjetas y costo por tarjeta) y capturas de las cotizaciones de JLCPCB del 30/11/2026 |
| `informe/` | Informe de la práctica en PDF |

## Excepciones del DRC de la versión asistida

- Dos islas de cobre de 0.144 mm² en el plano GND (L2), entre las filas del conector J3.
- R10 fuera de la regla `Clr_ANALOG`: el resistor une VBAT_MTQ con su red de medida.
- `CAN_H` ≤ 200 mm (antes 100 mm) y `MEM_BUS` ≤ 55 mm (antes 50 mm). La segunda es una desviación de la restricción de la P4.
- Anillo mínimo de 0.149 mm por el redondeo entre mil y milímetros de las huellas Gecko.

La justificación de cada una está en la sección 7 del informe.

## Historial

- `P5-v1.0`: PCB asistida y automática, salidas de fabricación, DRC, cotización e informe.
- `P5-v1.1`: se añade el plano de Draftsman (documento editable y PDF) y se actualiza el informe.
