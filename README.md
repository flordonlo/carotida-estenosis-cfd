# Simulación CFD del flujo sanguíneo en una carótida con estenosis

Análisis numérico del flujo en una arteria carótida común con una estenosis del 50 % en diámetro (75 % en área), para cuantificar las alteraciones hemodinámicas asociadas al riesgo de ACV isquémico.

Trabajo de **Biomecánica Computacional y Mecánica de los Fluidos** · Ingeniería Biomédica · Universidad Austral · 2026 · Docente: Wilber Rosales

![Campo de velocidad en la estenosis](resultados/3_Velocidad_Fina_Zoom.png)

## Modelo

- **Geometría:** modelada en Fusion 360 como sólido de revolución (130 mm de largo, 7 mm de diámetro, 3,5 mm en la garganta). Archivos en `geometria/`.
- **Simulación:** ANSYS Fluent. Sangre como fluido newtoniano incompresible (ρ = 1050 kg/m³, μ = 0,0035 Pa·s), pared rígida, flujo estacionario y velocidad de entrada de 0,30 m/s.
- **Régimen:** número de Reynolds de 630 a la entrada y 1260 en la garganta (laminar).
- **Modelo k–ω SST** elegido frente al laminar y al no viscoso: convergencia estable y estela de recirculación coherente sin alargar el dominio.

## Verificación

Estudio de independencia de malla con tres niveles (gruesa, media y fina). Entre la malla media y la fina, la presión cambia 0,59 % y la velocidad pico 0,2 %. Se usó la malla fina (y⁺ ≈ 1) para medir mejor el esfuerzo de corte en la pared.

![Sensibilidad de malla: velocidad en el eje](malla/sensibilidad_malla_velocidad.png)

## Resultados

| Variable | Valor |
| --- | --- |
| Velocidad máxima del chorro | 1,25 m/s (4,2 veces la de entrada) |
| Caída de presión transestenótica | 773,79 Pa (5,80 mmHg) |
| Aumento de resistencia frente al vaso sano | 5,95 veces |
| Esfuerzo de corte parietal en la garganta | 34,4 Pa (fisiológico: 1–7 Pa) |
| Fin del chorro | unos 48 mm aguas abajo de la garganta |

El alto esfuerzo de corte favorece la activación plaquetaria en la garganta, y la recirculación aguas abajo favorece la agregación y la formación de trombos.

![Presión y velocidad a lo largo del eje](resultados/presion_y_velocidad_eje.png)

![Recirculación aguas abajo de la estenosis](resultados/3_Recirculacion_Fina_Zoom.png)

## Archivos

- `Presentacion_CFD_Carotida.pdf`: presentación con la metodología, los resultados y la discusión clínica.
- `Graficos_velocidad.pdf`: perfiles de velocidad y presión en el eje y sensibilidad de malla.
- `geometria/`: geometría en STEP (abre en cualquier programa CAD) y en Fusion 360 (.f3d).
- `malla/`: imágenes de las tres mallas y datos exportados de CFD-Post para cada una (presión y velocidad en el eje).
- `modelos_fisicos/`: presión en el eje con los modelos k–ω SST, laminar y no viscoso.
- `resultados/`: campos de presión, velocidad y recirculación con la malla fina.

## Equipo

Brenda Bonaventura · Florencia Lucía Donlo · Olivia Forrester · Franco Ambrosini
