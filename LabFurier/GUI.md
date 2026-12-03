# Suite Interactiva de Análisis de Fourier, Epiciclos 2D y Procesamiento Espectral

Aplicación gráfica autocontenida desarrollada en **MATLAB (R2026a)** para el análisis temporal y frecuencial de señales periódicas, validación de datos experimentales de osciloscopio, síntesis geométrica mediante epiciclos complejos y filtrado espectral de audio.

---

## Requisitos del Sistema

* **Entorno principal:** MATLAB R2026a (compatible con versiones R2020b o superiores con soporte nativo para `uifigure` y `uigridlayout`).
* **Dependencias opcionales:**
  * *Image Processing Toolbox* (`imbinarize`, `bwmorph`, `bwboundaries`) para adelgazamiento morfológico automático de trazos en el módulo 2D. *(El código incluye un respaldo matemático nativo en caso de no disponer de este toolbox).*
* **Hardware opcional:** Tarjeta de sonido y micrófono estándar para captura y reproducción de audio en tiempo real.

---

## Arquitectura y Módulos de la Aplicación

La interfaz está organizada mediante un contenedor de pestañas (`uitabgroup`) dividido en tres entornos independientes que comparten un registro de estado encapsulado sin variables globales:

### 1. Análisis Temporal y Espectral (1D)
* **Generación de señales sintetizadas:** Síntesis paramétrica de ondas **Senoidal**, **Tren de Pulsos** (con ciclo de trabajo $D$ variable), **Onda Triangular** y **Onda Cuadrada** ($f_s = 100\text{ kHz}$), con control dinámico de frecuencia fundamental ($f_0$), amplitud pico ($V_p$) y desplazamiento continuo ($\text{Offset DC}$).
* **Importación de datos experimentales (Rigol DHO812):** Lector especializado para archivos `.csv` exportados desde osciloscopios digitales de la serie DHO800. Extrae automáticamente el tiempo inicial ($t_0$) y el intervalo de muestreo ($t_{\text{Inc}}$) desde la cabecera mediante expresiones regulares para reconstruir la frecuencia de muestreo real ($f_s = 1 / t_{\text{Inc}}$) y el vector temporal exacto.
* **Configuración espectral (FFT):**
  * Selección de ventana espectral (**Rectangular** vs. **Hanning**) con compensación de ganancia coherente para preservar la amplitud real.
  * Alternancia de escala vertical entre **Voltios Pico ($V_p$)** y **Decibelios ($\text{dBV}_{\text{rms}}$)**.
* **Navegador interactivo de armónicos ($k = 1 \dots 4$):** Modo de inspección paso a paso (`< Anterior` / `Siguiente >`) que resalta el armónico seleccionado sobre el espectro, despliega su frecuencia exacta y magnitud en ambos sistemas de unidades, y permite superponer en el dominio del tiempo la **reconstrucción parcial de Fourier** acumulada hasta el armónico $k$.

### 2. Epiciclos de Fourier 2D (Síntesis de Contornos)
* **Vectorización de dibujos:** Procesa imágenes de trazo negro sobre fondo blanco (`.png`, `.jpg`, `.bmp`), extrae el contorno cerrado principal, centra las coordenadas en el origen del plano complejo $z[n] = x[n] + j\,y[n]$ y calcula su Transformada Discreta de Fourier compleja:
  $$c_k = \frac{1}{M} \sum_{n=0}^{M-1} z[n] \, e^{-j \frac{2\pi k n}{M}}$$
* **Control de resolución espectral ($N$):** Ordena los coeficientes complejos de mayor a menor magnitud ($|c_k|$) y permite parametrizar en tiempo real el número $N$ de vectores rotatorios encadenados ($N \in [2, 200]$), calculando el porcentaje de energía espectral capturada según el Teorema de Parseval.
* **Renderizado de alto rendimiento:** Utiliza actualización directa de propiedades gráficas (`XData` / `YData`) y trazado matricial por lotes para animar de forma fluida los círculos rotatorios y la trayectoria reconstruida.

### 3. Procesamiento Espectral de Audio
* **Fuentes de señal:** Captura de voz en vivo mediante micrófono (`3.0 s`), importación de archivos de audio estándar (`.wav`, `.mp3`, `.m4a`) con conversión automática a canal monofónico, o generación de un acorde armónico sintetizado de referencia.
* **Modos de reconstrucción por Fourier:**
  * **Filtro Pasa-Bajos Ideal ($f_c$):** Permite variar la frecuencia de corte para evaluar auditiva y visualmente la pérdida de componentes de alta frecuencia y el ancho de banda necesario para la inteligibilidad.
  * **Compresión Top-$N$ Coeficientes ($\%$):** Conserva únicamente el porcentaje seleccionado de componentes espectrales de mayor energía antes de aplicar la transformada inversa (`ifft`).
* **Métricas de Parseval:** Calcula en tiempo real el porcentaje de potencia total promedio conservada, el conteo de coeficientes activos y la frecuencia fundamental dominante ($f_0$).

---

## Instalación y Ejecución

1. Clona o descarga este repositorio en tu equipo local:
   ```bash
   git clone [https://github.com/](https://github.com/)<usuario>/<nombre-repositorio>.git
   ```
2. Abre **MATLAB R2026a** y establece la carpeta `src/` como directorio de trabajo actual (*Current Folder*).
3. Ejecuta la aplicación desde la ventana de comandos (*Command Window*):
   ```matlab
   Laboratorio_Fourier
   ```
4. Utiliza las pestañas superiores para navegar entre el análisis de señales 1D, la simulación de epiciclos 2D y el procesamiento espectral de audio.

---

## Código Fuente Principal

> **Nota de implementación:** El código fuente completo se encuentra en `src/Laboratorio_Fourier.m`. Si deseas mantener el script embebido directamente en la documentación, insértalo en el bloque inferior.





## Declaración de Uso de Inteligencia Artificial


unilateral, factor de ganancia coherente para ventanas, conversión a $\text{dBV}_{\text{rms}}$ y teorema de Parseval), depuración del entorno en MATLAB R2026a y contraste de los resultados numéricos frente a las mediciones experimentales obtenidas en el laboratorio. -->
