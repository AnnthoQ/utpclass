# utpclass

Réplica de la pantalla **Cursos › Progreso** de UTP+class: un carrusel con los cursos del ciclo y, para cada uno, sus evaluaciones, pesos, notas y promedio ponderado.

## Cómo verlo

Abre `index.html` en el navegador. No necesita instalación ni servidor.

Para publicarlo con GitHub Pages: **Settings › Pages › Deploy from a branch › `main` / root**.

## Qué hace

- Desliza las tarjetas a los lados (con el dedo o arrastrando con el mouse), o toca la tarjeta de al lado, para cambiar de curso.
- Pestañas **Progreso** (notas y promedio ponderado) e **Información** (código, modalidad, docente y período).
- Calcula el promedio con los pesos de cada evaluación y las reglas de reemplazo del sílabo (en Cálculo, el parcial reemplaza a la PC1 y el final a la PC2 cuando son mayores).
- Aprueba con promedio redondeado de 12 o más.

## Editar cursos o notas

Los datos están en el arreglo `COURSES` al inicio del `<script>` en `index.html`. Cada evaluación es `[código, nombre, porcentaje, nota]`; deja la nota como `''` si aún no se publica.

## Instalar en el celular

La página es una app instalable: abre a pantalla completa, sin la barra del navegador, y funciona sin internet.

- **Android (Chrome):** abre el enlace de GitHub Pages › menú ⋮ › **Instalar app** (o **Agregar a pantalla principal**).
- **iPhone (Safari):** abre el enlace › botón Compartir › **Agregar a inicio**.

Cuando cambies archivos, sube el número de `CACHE` en `sw.js` (por ejemplo `mis-notas-v2`) para que los teléfonos descarguen la versión nueva.

Los íconos están en `icons/`. Para cambiarlos, reemplaza esos PNG manteniendo nombres y tamaños.
