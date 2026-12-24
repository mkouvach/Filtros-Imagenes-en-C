# Procesador de Imágenes BMP en C

Aplicación de línea de comandos en **C** para procesar archivos de imagen en formato **BMP de 24 bits sin compresión**, aplicando filtros de color y transformaciones geométricas mediante manipulación directa de archivos binarios y matrices dinámicas de píxeles.

---

## ✨ Filtros y transformaciones disponibles

- **Transformaciones geométricas:**
  - Rotar 90° a la izquierda y 90° a la derecha
  - Espejado horizontal y espejado vertical
  - Recorte por porcentaje y reducción de tamaño (*achicar*)
  - Concatenación horizontal y vertical de dos imágenes
- **Filtros de color y efecto:**
  - Escala de grises y negativo
  - Aumento y reducción de contraste (por porcentaje)
  - Tonalidad roja, verde y azul (por porcentaje)
  - Filtro comodín de desenfoque (*Blur*)

---

## 🧠 Conceptos técnicos aplicados

- Lectura y escritura de **archivos binarios** (encabezado BMP, metadatos y cálculo de *padding* por fila).
- Gestión manual de **memoria dinámica** (`malloc` / `free`) con matrices 2D genéricas y clonado de matrices de píxeles RGB.
- Parseo y validación de múltiples argumentos desde línea de comandos (`argc` / `argv`).

---

## 🛠️ Tecnologías utilizadas

- **Lenguaje:** C (estándar, sin librerías externas de procesamiento de imágenes)
- **Compilador / IDE:** GCC / MinGW / Code::Blocks

---

## 🚀 Uso por consola

```bash
# Compilar con GCC
gcc main.c compartido.c funciones_grupo.c funciones_kouvach.c funciones_alvarezdasilva.c funciones_espinoza.c funciones_rodriguez.c -o bmpmanipuleitor

# Ejemplo de ejecución (ajustar flags según el parser)
./bmpmanipuleitor --escala-de-grises --rotar-derecha imagen.bmp
```

---

## 🖼️ Ejemplo de resultados

| Original | Filtro aplicado |
| --- | --- |
| *(agregar `docs/original.bmp`)* | *(agregar `docs/resultado.bmp`)* |

---

