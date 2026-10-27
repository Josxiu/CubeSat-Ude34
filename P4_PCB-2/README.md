# CubeSat UD34 — Práctica 4: PCB-2 (OBC / ADCS / COM)

Diseño de Productos Electrónicos, Universidad de Antioquia, 2026-2.

- **Integrantes:** Juan José Vásquez Urrutia y Jorge Andrés Urrea Franco.
- **Tarjeta:** PCB-2 OBC/ADCS/COM: computadora de a bordo (STM32U575VIT6, FRAM y NOR), ADCS (IMU, magnetómetro RM3100, 3 puentes H para los magnetorquers, 6 sensores de sol y 4 NTC), transceptor CAN y huella del radio UHF AX100.
- **Versión:** esquemático rev. 1.0, etiqueta `P4-v1.0`.
- **Herramienta:** Altium Designer 26.9.1.

## Cómo abrir el proyecto

1. Abrir `altium/CubeSat_PCB_2/CubeSat_PCB_2.PrjPcb` con *File » Open Project*. La hoja principal es `CubeSat_PCB_2_TOP.SchDoc`.
2. Los componentes del Workspace van embebidos en los `.SchDoc`, así que el esquemático abre sin conectarse a Altium 365. Las librerías propias y las descargadas están en `altium/CubeSat_PCB_2/Librerias/`, en formato editable, y el proyecto las encuentra por ruta relativa.
3. Variantes: *[No Variations]* es la tarjeta de ingeniería, con todo montado; *Vuelo* deja sin montar la terminación CAN, el LED de prueba y el 0 Ω que apaga el watchdog.

Todavía no hay PCB: el enrutamiento es la siguiente práctica.

## Carpetas

| Carpeta | Qué hay |
|---|---|
| `altium/CubeSat_PCB_2/` | Proyecto nativo: `.PrjPcb`, 11 `.SchDoc` (hoja principal y 10 hojas), arneses, variantes, `OutJob` y `Librerias/` |
| `hojas_de_datos/` | Hojas de datos de los componentes (`componentes/`), notas de aplicación y diseños de referencia (`referencias/`) y alternativas comparadas (`alternativas/`). `INDICE.md` da el fabricante, la referencia exacta, la revisión, el enlace y la fecha de cada una |
| `calculos/` | `CubeSat_PCB_2_restricciones.xlsx`: matriz de 41 restricciones, cálculos con fórmulas, consumo, directivas, capacidades del fabricante y pendientes. `CubeSat_PCB_2_costos.xlsx`: cotización, costo para 10, 100 y 1000 tarjetas y gráfica |
| `documentacion/` | `validacion/`: mensajes del ERC (0 errores, 74 avisos justificados en el informe). `fabricante/`: páginas de capacidades e impedancia de JLCPCB, impresas con la fecha y la URL |
| `entrega/` | Informe técnico en PDF, esquemáticos en PDF y `BOM/`: BOM exportadas de Altium (ingeniería y vuelo) y la versión unificada con fabricante y referencia en una sola columna |

## Historial

- `P4-v1.0`: esquemático completo y validado, matriz de restricciones, directivas *Parameter Set*, BOM y costos.
