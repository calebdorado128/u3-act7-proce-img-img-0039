# UIII Act7 Procesamiento de imagenes mediante filtros Sobel en el dominio de la frecuencia VA
## Caleb Dorado NC = 0039

# Conceptos basicos:
## ¿Qué es el procesamiento en el dominio espacial?
### Es trabajar directamente con los píxeles de una imagen. Por ejemplo, recorrer la imagen y aplicar una matriz (kernel) sobre cada píxel y sus vecinos para detectar bordes.

## ¿Qué es el dominio de la frecuencia?
### Es una representación matemática de la imagen que nos permite observar qué "frecuencias" de cambio de intensidad contiene:
* Frecuencias bajas: Representan cambios suaves, sombras y regiones uniformes (el centro del espectro).
* Frecuencias altas: Representan cambios rápidos, detalles finos, ruido y bordes (los bordes exteriores del espectro).

## ¿Qué es el filtro Sobel?
### Es un operador que detecta cambios de intensidad. Utiliza dos matrices (kernels) de 3x3:

### Sobel X (Detecta bordes verticales, midiendo cambios en dirección horizontal): $$ G_x = \begin{bmatrix} -1 & 0 & 1 \ -2 & 0 & 2 \ -1 & 0 & 1 \end{bmatrix} $$

### Sobel Y (Detecta bordes horizontales, midiendo cambios en dirección vertical): $$ G_y = \begin{bmatrix} -1 & -2 & -1 \ 0 & 0 & 0 \ 1 & 2 & 1 \end{bmatrix} $$

## ¿Qué es la magnitud del gradiente?
### Es el resultado de combinar las respuestas de Sobel X y Sobel Y para obtener la intensidad total del borde, sin importar su orientación: $$ G = \sqrt{G_x^2 + G_y^2} $$

## Ejemplo 1: Cargar la imagen y visualizar su espectro
![alt text](image-1.png)
### En terminal:
![alt text](image.png)

## Ejemplo 2: Aplicar el filtro Sobel X en el dominio de la frecuencia
![alt text](image-2.png)
### En la terminal:
![alt text](image-3.png)

## Ejemplo 3: Aplicar el filtro Sobel Y en el dominio de la frecuencia
![alt text](image-4.png)
### En la terminal:
![alt text](image-5.png)

## Ejemplo 4: Calcular la magnitud del gradiente y comparar
![alt text](image-6.png)
### Terminal:
![alt text](image-7.png)

# HECHO POR CALEB DORADO NC = 0039