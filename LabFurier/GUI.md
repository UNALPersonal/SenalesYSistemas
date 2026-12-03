# Suite Interactiva de Análisis de Fourier, Epiciclos 2D y Procesamiento Espectral

Aplicación gráfica autocontenida desarrollada en **MATLAB (R2026a)** en un único archivo ejecutable (`.m`). Permite realizar análisis temporal y frecuencial de señales periódicas, importar y validar capturas experimentales de osciloscopio, sintetizar contornos geométricos 2D mediante epiciclos complejos y analizar señales de audio en el dominio de la frecuencia.

---

## Requisitos del Sistema

* **Software base:** MATLAB R2026a (compatible con versiones R2020b o superiores con soporte nativo para `uifigure` y `uigridlayout`).
* **Dependencias opcionales:**
  * *Image Processing Toolbox* (`imbinarize`, `bwmorph`, `bwboundaries`) para adelgazamiento morfológico automático de trazos en el módulo 2D. *(El código incorpora una alternativa matemática nativa por si este toolbox no está instalado).*
* **Hardware opcional:** Tarjeta de sonido y micrófono estándar para grabación y reproducción de audio en vivo.

---

## Arquitectura y Módulos de la Aplicación

La interfaz gráfica se organiza mediante un grupo de pestañas (`uitabgroup`) que encapsula tres entornos independientes sin utilizar variables globales:

### 1. Análisis Temporal y Espectral (1D)
* **Síntesis paramétrica de señales:** Generación interactiva de ondas **Senoidal**, **Tren de Pulsos** (con ciclo de trabajo $D$ configurable), **Onda Triangular** y **Onda Cuadrada** ($f_s = 100\text{ kHz}$), permitiendo ajustar en tiempo real la frecuencia fundamental ($f_0$), amplitud pico ($V_p$) y desplazamiento continuo ($\text{Offset DC}$).
* **Lector de datos experimentales (Rigol DHO812):** Importación directa de archivos `.csv` exportados desde osciloscopios digitales de la serie DHO800. Extrae automáticamente el tiempo inicial ($t_0$) y el intervalo de muestreo ($t_{\text{Inc}}$) desde la primera línea de cabecera para reconstruir la frecuencia de muestreo real ($f_s = 1 / t_{\text{Inc}}$) y el eje temporal exacto.
* **Análisis espectral (FFT):**
  * Selección de ventana espectral (**Rectangular** vs. **Hanning**) con corrección de ganancia coherente para conservar la amplitud real.
  * Conversión instantánea de escala vertical entre **Voltios Pico ($V_p$)** y **Decibelios ($\text{dBV}_{\text{rms}}$)**.
* **Navegador interactivo de armónicos ($k = 1 \dots 4$):** Modo de inspección paso a paso (`< Anterior` / `Siguiente >`) que resalta el armónico seleccionado sobre el espectro, muestra su frecuencia exacta y magnitud en ambos sistemas de unidades, y permite superponer en la gráfica temporal la **reconstrucción parcial de Fourier** acumulada hasta el armónico $k$.

### 2. Epiciclos de Fourier 2D (Síntesis de Contornos)
* **Vectorización de dibujos:** Procesa imágenes de trazo negro sobre fondo blanco (`.png`, `.jpg`, `.bmp`), extrae el contorno cerrado principal, centra las coordenadas en el origen del plano complejo $z[n] = x[n] + j\,y[n]$ y calcula su Transformada Discreta de Fourier compleja:
  $$c_k = \frac{1}{M} \sum_{n=0}^{M-1} z[n] \, e^{-j \frac{2\pi k n}{M}}$$
* **Control de resolución espectral ($N$):** Ordena los coeficientes complejos de mayor a menor magnitud ($\vert{}c_k\vert{}$) y permite ajustar mediante deslizador o campo numérico la cantidad $N$ de vectores rotatorios encadenados ($N \in [2, 200]$), calculando el porcentaje de energía espectral capturada según el Teorema de Parseval.
* **Renderizado optimizado:** Actualiza directamente las propiedades gráficas (`XData` / `YData`) mediante trazado matricial por lotes para lograr una animación fluida a alta tasa de cuadros.

### 3. Procesamiento Espectral de Audio
* **Fuentes de señal:** Grabación de voz en vivo desde micrófono (`3.0 s`), carga de archivos de audio (`.wav`, `.mp3`, `.m4a`) con conversión automática a canal monofónico, o síntesis de un acorde armónico de prueba.
* **Métodos de reconstrucción por Fourier:**
  * **Filtro Pasa-Bajos Ideal ($f_c$):** Permite variar la frecuencia de corte para observar y escuchar cómo el ancho de banda afecta la inteligibilidad y el contenido armónico.
  * **Compresión Top-$N$ Coeficientes ($\%$):** Conserva únicamente el porcentaje seleccionado de componentes espectrales de mayor energía antes de reconstruir la señal en el tiempo mediante `ifft`.
* **Métricas de Parseval:** Calcula en tiempo real el porcentaje de potencia total promedio conservada, el conteo de coeficientes activos y la frecuencia fundamental dominante ($f_0$).

---

## Instrucciones de Uso (Copiar y Ejecutar en MATLAB)

No se requiere descargar proyectos ni configurar rutas externas. Para ejecutar la aplicación:

1. **Copia el código fuente:** Dirígete a la sección **Código Fuente** más abajo y copia todo el contenido del bloque de código (`function Laboratorio_Fourier_UNAL() ... end`).
2. **Crea el archivo en MATLAB:**
   * Abre **MATLAB R2026a**.
   * En la pestaña **Home**, haz clic en **New Script** (o presiona `Ctrl + N`).
   * Pega el código completo en el editor.
3. **Guarda el script:**
   * Presiona `Ctrl + S` y guárdalo con el nombre exacto de la función principal:
     ```text
     Laboratorio_Fourier_UNAL.m
     ```
4. **Ejecuta la interfaz:**
   * Presiona el botón verde **Run** (o tecla `F5`) en el editor, o escribe `Laboratorio_Fourier_UNAL` en la ventana de comandos (*Command Window*) y presiona **Enter**.
   * Si MATLAB solicita cambiar de carpeta (*Change Folder*), selecciona **Change Folder** para iniciar la ventana gráfica.

---

## Código Fuente Completo

Copia todo el contenido del siguiente bloque y pégalo en un archivo llamado `Laboratorio_Fourier_UNAL.m`:

```matlab
% =========================================================================
% [function Laboratorio_Fourier_UNAL()
% LABORATORIO_FOURIER_UNAL Suite interactiva de Análisis Espectral, Epiciclos 2D y Audio.
%   Desarrollado para Señales y Sistemas I - Universidad Nacional de Colombia (2026-2).
%   Compatible con MATLAB R2026a usando uifigure y componentes modernos.

    %% 1. INICIALIZACIÓN DEL ESTADO DE LA APLICACIÓN (STRUCT COMPARTIDO)
    app = struct();
    
    % --- Estado Pestaña 1 (Señales 1D y FFT) ---
    app.fs_sim = 100e3;               % Frecuencia de muestreo simulación (100 kHz)
    app.t = [];                       % Vector de tiempo actual [s]
    app.x = [];                       % Señal temporal actual [V]
    app.fs_actual = app.fs_sim;       % Frecuencia de muestreo activa [Hz]
    app.f0_estimada = 1000;           % Frecuencia fundamental [Hz]
    app.es_csv = false;               % Bandera de fuente de datos CSV
    app.csv_cargado = false;          % Bandera de éxito en lectura CSV
    app.csv_nombre = '';              % Nombre del archivo CSV cargado
    
    app.ver_armonicos = false;
    app.k_actual = 1;                 % Índice de armónico seleccionado (1 a 4)
    app.freqs_pos = [];               % Eje de frecuencia unilateral [Hz]
    app.mag_vp = [];                  % Espectro unilateral en Voltios pico [V]
    app.mag_dbv = [];                 % Espectro unilateral en dBV_rms [dBV]
    app.X_complex_pos = [];           % Coeficientes complejos unilaterales
    
    % --- Estado Pestaña 2 (Epiciclos de Fourier 2D) ---
    app.z_orig = [];                  % Contorno original complejo centrado z[n] = x + jy
    app.ck_sorted = [];               % Coeficientes complejos c_k ordenados por |c_k|
    app.freqs_2d = [];                % Frecuencias enteras asociadas k
    app.N_puntos_2d = 0;              % Longitud total del contorno M
    app.N_epiciclos = 30;             % Cantidad de vectores rotatorios activos (N)
    app.paso_anim = 0;                % Índice temporal actual de la animación
    app.animando = false;             % Estado de reproducción del timer
    app.trazo_x = [];                 % Buffer X dibujado por la punta
    app.trazo_y = [];                 % Buffer Y dibujado por la punta
    app.idx_trazo = 0;                % Puntero del buffer
    app.timer_anim = [];              % Objeto timer de MATLAB

    % --- Estado Pestaña 3 (Procesamiento Espectral de Audio) ---
    app.audio_orig = [];              % Señal de audio original (mono, normalizada)
    app.audio_rec  = [];              % Señal de audio reconstruida tras FFT/IFFT
    app.fs_audio   = 44100;           % Frecuencia de muestreo del audio [Hz]
    app.audio_nombre = 'Acorde Do Mayor (Sintetizado)';
    app.player_audio = [];            % Objeto audioplayer activo

    %% 2. CONSTRUCCIÓN DE LA INTERFAZ GRÁFICA (UIFIGURE + UITABGROUP)
    app.fig = uifigure('Name', 'Laboratorio de Fourier y Análisis Espectral - UNAL (2026-2)', ...
        'Position', [60, 50, 1320, 780], ...
        'Color', [0.96, 0.97, 0.98], ...
        'CloseRequestFcn', @alCerrarVentana);

    gridRoot = uigridlayout(app.fig, [1, 1]);
    gridRoot.Padding = [8, 8, 8, 8];

    app.tabGroup = uitabgroup(gridRoot);
    app.tab1 = uitab(app.tabGroup, 'Title', '1. Análisis Temporal y Espectral (1D)');
    app.tab2 = uitab(app.tabGroup, 'Title', '2. Epiciclos de Fourier 2D (Dibujos)');
    app.tab3 = uitab(app.tabGroup, 'Title', '3. Procesamiento Espectral de Audio');

    %% ====================================================================
    %  3. CONSTRUCCIÓN PESTAÑA 1: ANÁLISIS TEMPORAL Y ESPECTRAL (1D)
    %  ====================================================================
    gridTab1 = uigridlayout(app.tab1, [1, 2]);
    gridTab1.ColumnWidth = {340, '1x'};
    gridTab1.Padding = [10, 10, 10, 10];
    gridTab1.ColumnSpacing = 12;

    panelCtrl1 = uipanel(gridTab1, 'Title', 'Configuración y Control Espectral', ...
        'FontWeight', 'bold', 'BackgroundColor', [1, 1, 1]);
    gridCtrl1 = uigridlayout(panelCtrl1, [17, 2]);
    gridCtrl1.RowHeight = {24, 28, 28, ...
                           22, 26, 26, 26, 26, ...
                           22, 26, 26, 26, ...
                           22, 30, 30, 26, '1x'};
    gridCtrl1.ColumnWidth = {'1.15x', '1x'};
    gridCtrl1.RowSpacing = 5;
    gridCtrl1.Padding = [10, 8, 10, 8];

    lblFuente = uilabel(gridCtrl1, 'Text', 'FUENTE DE SEÑAL', 'FontWeight', 'bold', 'FontColor', [0.1, 0.3, 0.6]);
    lblFuente.Layout.Row = 1; lblFuente.Layout.Column = [1, 2];

    uilabel(gridCtrl1, 'Text', 'Tipo de señal:');
    app.ddSenal = uidropdown(gridCtrl1, ...
        'Items', {'Senoidal', 'Tren de Pulsos', 'Onda Triangular', 'Onda Cuadrada', 'Archivo CSV (Rigol DHO812)'}, ...
        'Value', 'Tren de Pulsos', ...
        'ValueChangedFcn', @alCambiarTipoSenal);

    app.btnCargarCSV = uibutton(gridCtrl1, 'Text', 'Cargar CSV (Rigol DHO812)...', ...
        'Enable', 'off', 'BackgroundColor', [0.90, 0.94, 0.98], ...
        'ButtonPushedFcn', @alCargarCSV);
    app.btnCargarCSV.Layout.Row = 3; app.btnCargarCSV.Layout.Column = [1, 2];

    lblParam = uilabel(gridCtrl1, 'Text', 'PARÁMETROS DE SEÑAL', 'FontWeight', 'bold', 'FontColor', [0.1, 0.3, 0.6]);
    lblParam.Layout.Row = 4; lblParam.Layout.Column = [1, 2];

    uilabel(gridCtrl1, 'Text', 'Frecuencia f0 [Hz]:');
    app.efF0 = uieditfield(gridCtrl1, 'numeric', 'Value', 1000, 'Limits', [10, 25000], ...
        'ValueChangedFcn', @(~,~) actualizarAnalisis1D());

    uilabel(gridCtrl1, 'Text', 'Amplitud Pico Vp [V]:');
    app.efVp = uieditfield(gridCtrl1, 'numeric', 'Value', 2.0, 'Limits', [0.01, 50], ...
        'ValueChangedFcn', @(~,~) actualizarAnalisis1D());

    uilabel(gridCtrl1, 'Text', 'Offset DC [V]:');
    app.efDC = uieditfield(gridCtrl1, 'numeric', 'Value', 0.0, 'Limits', [-50, 50], ...
        'ValueChangedFcn', @(~,~) actualizarAnalisis1D());

    uilabel(gridCtrl1, 'Text', 'Ciclo Trabajo D [%] / Periodos:');
    subGridCiclo = uigridlayout(gridCtrl1, [1, 2]);
    subGridCiclo.Padding = [0, 0, 0, 0]; subGridCiclo.ColumnSpacing = 4;
    app.efDuty = uieditfield(subGridCiclo, 'numeric', 'Value', 50, 'Limits', [1, 99], ...
        'Tooltip', 'Ciclo de trabajo D (%) para Tren de Pulsos', ...
        'ValueChangedFcn', @(~,~) actualizarAnalisis1D());
    app.efPeriodos = uieditfield(subGridCiclo, 'numeric', 'Value', 5, 'Limits', [1, 50], 'RoundFractionalValues', 'on', ...
        'Tooltip', 'Número de periodos a graficar', ...
        'ValueChangedFcn', @(~,~) actualizarAnalisis1D());

    lblSpec = uilabel(gridCtrl1, 'Text', 'CONFIGURACIÓN ESPECTRAL (FFT)', 'FontWeight', 'bold', 'FontColor', [0.1, 0.3, 0.6]);
    lblSpec.Layout.Row = 9; lblSpec.Layout.Column = [1, 2];

    uilabel(gridCtrl1, 'Text', 'Ventana espectral:');
    app.ddVentana = uidropdown(gridCtrl1, 'Items', {'Rectangular', 'Hanning'}, 'Value', 'Rectangular', ...
        'ValueChangedFcn', @(~,~) actualizarAnalisis1D());

    uilabel(gridCtrl1, 'Text', 'Unidad vertical:');
    app.ddUnidad = uidropdown(gridCtrl1, 'Items', {'Voltios Pico (Vp)', 'Decibelios (dBV rms)'}, 'Value', 'Voltios Pico (Vp)', ...
        'ValueChangedFcn', @(~,~) actualizarAnalisis1D());

    uilabel(gridCtrl1, 'Text', 'Frecuencia máx. [kHz]:');
    app.efFmax = uieditfield(gridCtrl1, 'numeric', 'Value', 12, 'Limits', [1, 500], ...
        'ValueChangedFcn', @(~,~) actualizarAnalisis1D());

    lblArm = uilabel(gridCtrl1, 'Text', 'INSPECCIÓN DE ARMÓNICOS (k = 1..4)', 'FontWeight', 'bold', 'FontColor', [0.1, 0.3, 0.6]);
    lblArm.Layout.Row = 13; lblArm.Layout.Column = [1, 2];

    app.btnVerArm = uibutton(gridCtrl1, 'state', 'Text', 'Ver Armónicos: OFF', ...
        'Value', false, 'FontWeight', 'bold', ...
        'ValueChangedFcn', @alAlternarVerArmonicos);
    app.btnVerArm.Layout.Row = 14; app.btnVerArm.Layout.Column = [1, 2];

    subGridNav = uigridlayout(gridCtrl1, [1, 3]);
    subGridNav.Layout.Row = 15; subGridNav.Layout.Column = [1, 2];
    subGridNav.Padding = [0, 0, 0, 0]; subGridNav.ColumnSpacing = 5;
    subGridNav.ColumnWidth = {'1x', '1.2x', '1x'};

    app.btnPrevArm = uibutton(subGridNav, 'Text', '< Anterior', 'Enable', 'off', ...
        'ButtonPushedFcn', @(~,~) navegarArmonico(-1));
    app.lblArmIdx = uilabel(subGridNav, 'Text', 'Armónico k = 1 / 4', ...
        'HorizontalAlignment', 'center', 'FontWeight', 'bold');
    app.btnNextArm = uibutton(subGridNav, 'Text', 'Siguiente >', 'Enable', 'off', ...
        'ButtonPushedFcn', @(~,~) navegarArmonico(1));

    app.cbReconstruir = uicheckbox(gridCtrl1, 'Text', 'Superponer reconstrucción parcial (hasta k)', ...
        'Value', false, 'Enable', 'off', ...
        'ValueChangedFcn', @(~,~) actualizarAnalisis1D());
    app.cbReconstruir.Layout.Row = 16; app.cbReconstruir.Layout.Column = [1, 2];

    panelTarjeta = uipanel(gridCtrl1, 'Title', 'Lectura del Armónico Seleccionado', ...
        'BackgroundColor', [0.95, 0.97, 1.0]);
    panelTarjeta.Layout.Row = 17; panelTarjeta.Layout.Column = [1, 2];
    gridTarjeta = uigridlayout(panelTarjeta, [3, 1]);
    gridTarjeta.RowSpacing = 2; gridTarjeta.Padding = [8, 4, 8, 4];

    app.lblReadFreq = uilabel(gridTarjeta, 'Text', 'Frecuencia fk: -- kHz', 'FontWeight', 'bold');
    app.lblReadVp   = uilabel(gridTarjeta, 'Text', 'Magnitud Pico: -- Vp');
    app.lblReadDBV  = uilabel(gridTarjeta, 'Text', 'Magnitud RMS:  -- dBV');

    panelGraf1 = uipanel(gridTab1, 'BorderType', 'none', 'BackgroundColor', [1, 1, 1]);
    gridGraf1 = uigridlayout(panelGraf1, [2, 1]);
    gridGraf1.RowHeight = {'1x', '1x'};
    gridGraf1.Padding = [8, 8, 8, 8];
    gridGraf1.RowSpacing = 10;

    app.axTiempo = uiaxes(gridGraf1);
    title(app.axTiempo, 'Dominio del Tiempo x(t)');
    xlabel(app.axTiempo, 'Tiempo [ms]');
    ylabel(app.axTiempo, 'Amplitud [V]');
    grid(app.axTiempo, 'on');

    app.axFrec = uiaxes(gridGraf1);
    title(app.axFrec, 'Espectro Unilateral de Magnitud (FFT)');
    xlabel(app.axFrec, 'Frecuencia [kHz]');
    ylabel(app.axFrec, 'Magnitud Pico [V]');
    grid(app.axFrec, 'on');

    %% ====================================================================
    %  4. CONSTRUCCIÓN PESTAÑA 2: EPICICLOS DE FOURIER 2D (DIBUJOS)
    %  ====================================================================
    gridTab2 = uigridlayout(app.tab2, [1, 2]);
    gridTab2.ColumnWidth = {340, '1x'};
    gridTab2.Padding = [10, 10, 10, 10];
    gridTab2.ColumnSpacing = 12;

    panelCtrl2 = uipanel(gridTab2, 'Title', 'Síntesis Compleja por Epiciclos 2D', ...
        'FontWeight', 'bold', 'BackgroundColor', [1, 1, 1]);
    gridCtrl2 = uigridlayout(panelCtrl2, [12, 2]);
    gridCtrl2.RowHeight = {24, 30, 30, ...
                           24, 28, 36, ...
                           24, 30, 30, 26, ...
                           24, '1x'};
    gridCtrl2.ColumnWidth = {'1x', '1x'};
    gridCtrl2.RowSpacing = 6;
    gridCtrl2.Padding = [10, 8, 10, 8];

    lblImg = uilabel(gridCtrl2, 'Text', 'ENTRADA DE CONTORNO (TRAZO NEGRO)', 'FontWeight', 'bold', 'FontColor', [0.1, 0.3, 0.6]);
    lblImg.Layout.Row = 1; lblImg.Layout.Column = [1, 2];

    app.btnCargarImg = uibutton(gridCtrl2, 'Text', 'Cargar Imagen (PNG/JPG)...', ...
        'BackgroundColor', [0.90, 0.94, 0.98], 'FontWeight', 'bold', ...
        'ButtonPushedFcn', @alCargarImagen2D);
    app.btnCargarImg.Layout.Row = 2; app.btnCargarImg.Layout.Column = [1, 2];

    app.btnFiguraEjemplo = uibutton(gridCtrl2, 'Text', 'Cargar Figura de Ejemplo', ...
        'ButtonPushedFcn', @(~,~) cargarFiguraEjemplo2D());
    app.btnFiguraEjemplo.Layout.Row = 3; app.btnFiguraEjemplo.Layout.Column = [1, 2];

    lblN = uilabel(gridCtrl2, 'Text', 'NÚMERO DE COMPLEJOS / EPICICLOS (N)', 'FontWeight', 'bold', 'FontColor', [0.1, 0.3, 0.6]);
    lblN.Layout.Row = 4; lblN.Layout.Column = [1, 2];

    uilabel(gridCtrl2, 'Text', 'Cantidad de vectores N:');
    app.efN2D = uieditfield(gridCtrl2, 'numeric', 'Value', 30, 'Limits', [2, 200], 'RoundFractionalValues', 'on', ...
        'ValueChangedFcn', @(src,~) alCambiarN2D(src.Value));

    app.sldN2D = uislider(gridCtrl2, 'Limits', [2, 200], 'Value', 30, ...
        'MajorTicks', [2, 50, 100, 150, 200], ...
        'ValueChangedFcn', @(src,~) alCambiarN2D(round(src.Value)));
    app.sldN2D.Layout.Row = 6; app.sldN2D.Layout.Column = [1, 2];

    lblAnim = uilabel(gridCtrl2, 'Text', 'CONTROL DE ROTACIÓN', 'FontWeight', 'bold', 'FontColor', [0.1, 0.3, 0.6]);
    lblAnim.Layout.Row = 7; lblAnim.Layout.Column = [1, 2];

    app.btnAnimar2D = uibutton(gridCtrl2, 'Text', 'Iniciar / Pausar Animación', ...
        'BackgroundColor', [0.88, 0.96, 0.89], 'FontWeight', 'bold', ...
        'ButtonPushedFcn', @alAlternarAnimacion2D);
    app.btnAnimar2D.Layout.Row = 8; app.btnAnimar2D.Layout.Column = [1, 2];

    app.btnReiniciar2D = uibutton(gridCtrl2, 'Text', 'Reiniciar Trazo', ...
        'ButtonPushedFcn', @(~,~) reiniciarAnimacion2D());
    app.btnReiniciar2D.Layout.Row = 9; app.btnReiniciar2D.Layout.Column = [1, 2];

    uilabel(gridCtrl2, 'Text', 'Velocidad animación:');
    app.sldVel2D = uislider(gridCtrl2, 'Limits', [1, 10], 'Value', 5, 'MajorTicks', []);

    lblInfo2D = uilabel(gridCtrl2, 'Text', 'MÉTRICAS DE RECONSTRUCCIÓN', 'FontWeight', 'bold', 'FontColor', [0.1, 0.3, 0.6]);
    lblInfo2D.Layout.Row = 11; lblInfo2D.Layout.Column = [1, 2];

    panelInfo2D = uipanel(gridCtrl2, 'BackgroundColor', [0.95, 0.97, 1.0]);
    panelInfo2D.Layout.Row = 12; panelInfo2D.Layout.Column = [1, 2];
    gridInfo2D = uigridlayout(panelInfo2D, [3, 1]);
    gridInfo2D.Padding = [8, 6, 8, 6];

    app.lblPuntos2D  = uilabel(gridInfo2D, 'Text', 'Puntos del contorno (M): --');
    app.lblEnergia2D = uilabel(gridInfo2D, 'Text', 'Energía espectral capturada: -- %', 'FontWeight', 'bold');
    app.lblTip2D     = uilabel(gridInfo2D, 'Text', 'Tip: Dibuje un contorno cerrado negro sobre fondo blanco en Paint.', ...
        'WordWrap', 'on', 'FontSize', 11, 'FontColor', [0.3, 0.3, 0.3]);

    panelGraf2 = uipanel(gridTab2, 'BorderType', 'none', 'BackgroundColor', [1, 1, 1]);
    gridGraf2 = uigridlayout(panelGraf2, [1, 1]);
    gridGraf2.Padding = [10, 10, 10, 10];

    app.axEpiciclos = uiaxes(gridGraf2);
    title(app.axEpiciclos, 'Plano Complejo z(t) = x(t) + j·y(t) | Epiciclos de Fourier');
    xlabel(app.axEpiciclos, 'Parte Real Re{z}');
    ylabel(app.axEpiciclos, 'Parte Imaginaria Im{z}');
    grid(app.axEpiciclos, 'on');
    axis(app.axEpiciclos, 'equal');

    hold(app.axEpiciclos, 'on');
    app.hContornoOrig = plot(app.axEpiciclos, NaN, NaN, 'Color', [0.82, 0.82, 0.82], 'LineWidth', 1.2);
    app.hCirculos     = plot(app.axEpiciclos, NaN, NaN, 'Color', [0.25, 0.58, 0.88, 0.40], 'LineWidth', 0.8);
    app.hVectores     = plot(app.axEpiciclos, NaN, NaN, '-o', 'Color', [0.10, 0.45, 0.80], 'MarkerSize', 2.5, 'LineWidth', 1.0);
    app.hTrazo        = plot(app.axEpiciclos, NaN, NaN, 'Color', [0.88, 0.12, 0.12], 'LineWidth', 2.0);
    app.hPunta        = plot(app.axEpiciclos, NaN, NaN, 'ro', 'MarkerFaceColor', 'r', 'MarkerSize', 5);
    hold(app.axEpiciclos, 'off');

    theta_circ = linspace(0, 2*pi, 32);
    app.circ_unit_nan = [exp(1j * theta_circ), NaN];

    app.timer_anim = timer('ExecutionMode', 'fixedSpacing', ...
        'Period', 0.025, ...
        'TimerFcn', @(~,~) pasoAnimacion2D());

    %% ====================================================================
    %  5. CONSTRUCCIÓN PESTAÑA 3: PROCESAMIENTO ESPECTRAL DE AUDIO
    %  ====================================================================
    gridTab3 = uigridlayout(app.tab3, [1, 2]);
    gridTab3.ColumnWidth = {340, '1x'};
    gridTab3.Padding = [10, 10, 10, 10];
    gridTab3.ColumnSpacing = 12;

    panelCtrl3 = uipanel(gridTab3, 'Title', 'Síntesis y Filtrado Espectral de Audio', ...
        'FontWeight', 'bold', 'BackgroundColor', [1, 1, 1]);
    gridCtrl3 = uigridlayout(panelCtrl3, [14, 2]);
    gridCtrl3.RowHeight = {24, 30, 30, 30, ...   % Entrada de audio
                           24, 28, 28, 36, ...   % Modo de reconstrucción y slider
                           24, 32, 32, 28, ...   % Reproducción
                           24, '1x'};            % Métricas Parseval
    gridCtrl3.ColumnWidth = {'1x', '1x'};
    gridCtrl3.RowSpacing = 5;
    gridCtrl3.Padding = [10, 8, 10, 8];

    % 5.1 Captura / Carga de Audio
    lblAudIn = uilabel(gridCtrl3, 'Text', 'FUENTE DE AUDIO', 'FontWeight', 'bold', 'FontColor', [0.1, 0.3, 0.6]);
    lblAudIn.Layout.Row = 1; lblAudIn.Layout.Column = [1, 2];

    app.btnGrabarAudio = uibutton(gridCtrl3, 'Text', 'Grabar Voz en Vivo (3 seg)...', ...
        'BackgroundColor', [1.0, 0.90, 0.90], 'FontWeight', 'bold', ...
        'ButtonPushedFcn', @alGrabarVoz3D);
    app.btnGrabarAudio.Layout.Row = 2; app.btnGrabarAudio.Layout.Column = [1, 2];

    app.btnCargarAudio = uibutton(gridCtrl3, 'Text', 'Cargar Archivo (WAV/MP3/M4A)...', ...
        'BackgroundColor', [0.90, 0.94, 0.98], ...
        'ButtonPushedFcn', @alCargarArchivoAudio);
    app.btnCargarAudio.Layout.Row = 3; app.btnCargarAudio.Layout.Column = [1, 2];

    app.btnAudioEjemplo = uibutton(gridCtrl3, 'Text', 'Generar Acorde Armónico de Prueba', ...
        'ButtonPushedFcn', @(~,~) generarAcordePruebaAudio());
    app.btnAudioEjemplo.Layout.Row = 4; app.btnAudioEjemplo.Layout.Column = [1, 2];

    % 5.2 Modo de Reconstrucción Espectral (Filtro Pasa-Bajos vs Top-N Coeficientes)
    lblAudMode = uilabel(gridCtrl3, 'Text', 'RECONSTRUCCIÓN POR FOURIER', 'FontWeight', 'bold', 'FontColor', [0.1, 0.3, 0.6]);
    lblAudMode.Layout.Row = 5; lblAudMode.Layout.Column = [1, 2];

    uilabel(gridCtrl3, 'Text', 'Método espectral:');
    app.ddModoAudio = uidropdown(gridCtrl3, ...
        'Items', {'Filtro Pasa-Bajos (Ancho de Banda fc)', 'Compresión Top-N Coeficientes (%)'}, ...
        'Value', 'Filtro Pasa-Bajos (Ancho de Banda fc)', ...
        'ValueChangedFcn', @alCambiarModoAudio);

    app.lblParamAudio = uilabel(gridCtrl3, 'Text', 'Frecuencia de corte fc [Hz]:');
    app.efParamAudio  = uieditfield(gridCtrl3, 'numeric', 'Value', 1500, 'Limits', [50, 20000], ...
        'ValueChangedFcn', @(src,~) alCambiarParamAudio(src.Value));

    app.sldParamAudio = uislider(gridCtrl3, 'Limits', [100, 10000], 'Value', 1500, ...
        'ValueChangedFcn', @(src,~) alCambiarParamAudio(src.Value));
    app.sldParamAudio.Layout.Row = 8; app.sldParamAudio.Layout.Column = [1, 2];

    % 5.3 Controles de Reproducción Auditiva
    lblPlay = uilabel(gridCtrl3, 'Text', 'COMPARACIÓN AUDITIVA', 'FontWeight', 'bold', 'FontColor', [0.1, 0.3, 0.6]);
    lblPlay.Layout.Row = 9; lblPlay.Layout.Column = [1, 2];

    app.btnPlayOrig = uibutton(gridCtrl3, 'Text', 'Reproducir Original', ...
        'BackgroundColor', [0.92, 0.95, 0.98], ...
        'ButtonPushedFcn', @(~,~) reproducirAudio(true));
    app.btnPlayOrig.Layout.Row = 10; app.btnPlayOrig.Layout.Column = [1, 2];

    app.btnPlayRec = uibutton(gridCtrl3, 'Text', 'Reproducir Reconstruido (Fourier)', ...
        'BackgroundColor', [0.88, 0.96, 0.89], 'FontWeight', 'bold', ...
        'ButtonPushedFcn', @(~,~) reproducirAudio(false));
    app.btnPlayRec.Layout.Row = 11; app.btnPlayRec.Layout.Column = [1, 2];

    app.btnStopAudio = uibutton(gridCtrl3, 'Text', 'Detener Audio', ...
        'ButtonPushedFcn', @(~,~) detenerAudio());
    app.btnStopAudio.Layout.Row = 12; app.btnStopAudio.Layout.Column = [1, 2];

    % 5.4 Métricas de Parseval y Coeficientes (Listas para el Informe)
    lblMetAud = uilabel(gridCtrl3, 'Text', 'MÉTRICAS DE PARSEVAL (INFORME)', 'FontWeight', 'bold', 'FontColor', [0.1, 0.3, 0.6]);
    lblMetAud.Layout.Row = 13; lblMetAud.Layout.Column = [1, 2];

    panelInfo3 = uipanel(gridCtrl3, 'BackgroundColor', [0.95, 0.97, 1.0]);
    panelInfo3.Layout.Row = 14; panelInfo3.Layout.Column = [1, 2];
    gridInfo3 = uigridlayout(panelInfo3, [3, 1]);
    gridInfo3.RowSpacing = 2; gridInfo3.Padding = [8, 4, 8, 4];

    app.lblPotenciaAudio = uilabel(gridInfo3, 'Text', 'Potencia Conservada: -- %', 'FontWeight', 'bold', 'FontColor', [0.05, 0.45, 0.15]);
    app.lblCoefsAudio    = uilabel(gridInfo3, 'Text', 'Coeficientes Activos: -- / --');
    app.lblF0Audio       = uilabel(gridInfo3, 'Text', 'Frecuencia Fundamental f0: -- Hz');

    % --- Área de Gráficas Derecha (Pestaña 3) ---
    panelGraf3 = uipanel(gridTab3, 'BorderType', 'none', 'BackgroundColor', [1, 1, 1]);
    gridGraf3 = uigridlayout(panelGraf3, [2, 1]);
    gridGraf3.RowHeight = {'1x', '1x'};
    gridGraf3.Padding = [8, 8, 8, 8];
    gridGraf3.RowSpacing = 10;

    app.axAudioTiempo = uiaxes(gridGraf3);
    title(app.axAudioTiempo, 'Forma de Onda Temporal: Original vs. Reconstruida');
    xlabel(app.axAudioTiempo, 'Tiempo [s]');
    ylabel(app.axAudioTiempo, 'Amplitud Normalizada');
    grid(app.axAudioTiempo, 'on');

    app.axAudioFrec = uiaxes(gridGraf3);
    title(app.axAudioFrec, 'Espectro de Magnitud del Audio (FFT Unilateral)');
    xlabel(app.axAudioFrec, 'Frecuencia [kHz]');
    ylabel(app.axAudioFrec, 'Magnitud [dB]');
    grid(app.axAudioFrec, 'on');

    %% 6. EJECUCIÓN INICIAL POR DEFECTO DE LAS 3 PESTAÑAS
    actualizarAnalisis1D();
    cargarFiguraEjemplo2D();
    generarAcordePruebaAudio();

    %% ====================================================================
    %  FUNCIONES DE LÓGICA Y PROCESAMIENTO - PESTAÑA 1 (1D)
    %  ====================================================================

    function alCambiarTipoSenal(~, ~)
        tipo = app.ddSenal.Value;
        app.es_csv = strcmp(tipo, 'Archivo CSV (Rigol DHO812)');
        
        if app.es_csv
            app.btnCargarCSV.Enable = 'on';
            app.efF0.Enable = 'off';
            app.efVp.Enable = 'off';
            app.efDC.Enable = 'off';
            app.efDuty.Enable = 'off';
            app.efPeriodos.Enable = 'off';
            if ~app.csv_cargado
                alCargarCSV();
            else
                actualizarAnalisis1D();
            end
        else
            app.btnCargarCSV.Enable = 'off';
            app.efF0.Enable = 'on';
            app.efVp.Enable = 'on';
            app.efDC.Enable = 'on';
            app.efPeriodos.Enable = 'on';
            if strcmp(tipo, 'Tren de Pulsos')
                app.efDuty.Enable = 'on';
            else
                app.efDuty.Enable = 'off';
            end
            actualizarAnalisis1D();
        end
    end

    function alCargarCSV(~, ~)
        [file, path] = uigetfile('*.csv', 'Seleccione archivo CSV exportado del Rigol DHO812');
        if isequal(file, 0), return; end
        rutaCompleta = fullfile(path, file);
        try
            fid = fopen(rutaCompleta, 'r');
            primeraLinea = fgetl(fid);
            fclose(fid);

            tok_t0   = regexp(primeraLinea, 't0\s*=\s*([+-]?\d*\.?\d+(?:[eE][+-]?\d+)?)', 'tokens', 'once');
            tok_tInc = regexp(primeraLinea, 'tInc\s*=\s*([+-]?\d*\.?\d+(?:[eE][+-]?\d+)?)', 'tokens', 'once');

            if ~isempty(tok_t0) && ~isempty(tok_tInc)
                t0_csv   = str2double(tok_t0{1});
                tInc_csv = str2double(tok_tInc{1});
            else
                t0_csv = 0;
                tInc_csv = 1 / app.fs_sim;
            end

            datos = readmatrix(rutaCompleta, 'NumHeaderLines', 1);
            v_csv = datos(:, 1);
            v_csv = v_csv(~isnan(v_csv));

            N_csv = length(v_csv);
            app.t = (t0_csv + (0:N_csv-1)' * tInc_csv);
            app.x = v_csv;
            app.fs_actual = 1 / tInc_csv;
            app.csv_cargado = true;
            app.csv_nombre = file;

            v_ac = app.x - mean(app.x);
            N_fft = length(v_ac);
            Y_tmp = abs(fft(v_ac));
            mitad_tmp = floor(N_fft/2);
            [~, idx_max] = max(Y_tmp(2:mitad_tmp));
            f_dom = idx_max * (app.fs_actual / N_fft);
            if f_dom > 0
                app.f0_estimada = f_dom;
            else
                app.f0_estimada = 1000;
            end

            actualizarAnalisis1D();
        catch ME
            uialert(app.fig, ['Error al leer el archivo CSV: ', ME.message], 'Error de Lectura');
        end
    end

    function actualizarAnalisis1D()
        tipo = app.ddSenal.Value;

        if strcmp(tipo, 'Archivo CSV (Rigol DHO812)')
            if ~app.csv_cargado, return; end
            t = app.t;
            x = app.x;
            fs = app.fs_actual;
            f0 = app.f0_estimada;
            tituloTiempo = sprintf('Señal Experimental CSV (%s) | fs = %.2f kHz', app.csv_nombre, fs/1e3);
        else
            f0 = app.efF0.Value;
            Vp = app.efVp.Value;
            Vdc = app.efDC.Value;
            D = app.efDuty.Value / 100;
            nPer = app.efPeriodos.Value;

            fs = app.fs_sim;
            T0 = 1 / f0;
            t = (0 : 1/fs : nPer*T0 - 1/fs)';
            fase_norm = mod(t, T0) / T0;

            switch tipo
                case 'Senoidal'
                    x = Vdc + Vp * sin(2 * pi * f0 * t);
                case 'Tren de Pulsos'
                    x = Vdc + Vp * (2 * double(fase_norm < D) - 1);
                case 'Onda Triangular'
                    x = Vdc + Vp * (1 - 4 * abs(round(fase_norm - 0.25) - (fase_norm - 0.25)));
                case 'Onda Cuadrada'
                    x = Vdc + Vp * (2 * double(fase_norm < 0.5) - 1);
            end

            app.t = t;
            app.x = x;
            app.fs_actual = fs;
            app.f0_estimada = f0;
            tituloTiempo = sprintf('%s | f0 = %.1f Hz | Vp = %.2f V | DC = %.2f V', tipo, f0, Vp, Vdc);
        end

        N = length(x);
        ventanaStr = app.ddVentana.Value;

        if strcmp(ventanaStr, 'Hanning')
            w = 0.5 * (1 - cos(2 * pi * (0:N-1)' / (N - 1)));
            factor_coh = 2.0;
        else
            w = ones(N, 1);
            factor_coh = 1.0;
        end

        x_win = x .* w;
        X_fft = fft(x_win);

        mitad = floor(N / 2);
        app.freqs_pos = (0 : mitad - 1)' * (fs / N);

        app.X_complex_pos = (2 / N) * factor_coh * X_fft(1:mitad);
        app.X_complex_pos(1) = app.X_complex_pos(1) / 2;

        app.mag_vp = abs(app.X_complex_pos);

        mag_rms = app.mag_vp / sqrt(2);
        mag_rms(1) = app.mag_vp(1);
        app.mag_dbv = 20 * log10(max(mag_rms, 1e-12));

        cla(app.axTiempo);
        hold(app.axTiempo, 'on');
        plot(app.axTiempo, t * 1000, x, 'Color', [0.05, 0.35, 0.70], 'LineWidth', 1.4, 'DisplayName', 'Señal Original');

        if app.ver_armonicos && app.cbReconstruir.Value
            x_rec = reconstruirHastaK(t, app.k_actual);
            plot(app.axTiempo, t * 1000, x_rec, '--', 'Color', [0.85, 0.15, 0.15], 'LineWidth', 1.6, ...
                'DisplayName', sprintf('Reconstrucción (DC + k=1..%d)', app.k_actual));
            legend(app.axTiempo, 'Location', 'northeast');
        else
            legend(app.axTiempo, 'off');
        end
        hold(app.axTiempo, 'off');
        title(app.axTiempo, tituloTiempo);
        xlim(app.axTiempo, [t(1)*1000, t(end)*1000]);

        cla(app.axFrec);
        hold(app.axFrec, 'on');
        unidadStr = app.ddUnidad.Value;
        fmax_hz = app.efFmax.Value * 1000;

        if strcmp(unidadStr, 'Voltios Pico (Vp)')
            y_spec = app.mag_vp;
            stem(app.axFrec, app.freqs_pos / 1000, y_spec, 'filled', ...
                'Color', [0.10, 0.45, 0.75], 'MarkerSize', 4, 'LineWidth', 1.1);
            ylabel(app.axFrec, 'Magnitud Pico A_k [V]');
            ylim(app.axFrec, [0, max(y_spec(app.freqs_pos <= fmax_hz)) * 1.18 + 0.1]);
        else
            y_spec = app.mag_dbv;
            plot(app.axFrec, app.freqs_pos / 1000, y_spec, ...
                'Color', [0.10, 0.45, 0.75], 'LineWidth', 1.2);
            ylabel(app.axFrec, 'Magnitud [dBV_{rms}]');
            ylim(app.axFrec, [-100, max(y_spec(app.freqs_pos <= fmax_hz)) + 12]);
        end

        xlim(app.axFrec, [0, app.efFmax.Value]);
        title(app.axFrec, sprintf('Espectro Unilateral (FFT - Ventana %s)', ventanaStr));

        if app.ver_armonicos
            fk_obj = app.k_actual * f0;
            tol = 0.05 * f0;
            idx_rango = find(abs(app.freqs_pos - fk_obj) <= tol);
            if isempty(idx_rango)
                [~, idx_pico] = min(abs(app.freqs_pos - fk_obj));
            else
                [~, rel_max] = max(app.mag_vp(idx_rango));
                idx_pico = idx_rango(rel_max);
            end

            f_med = app.freqs_pos(idx_pico);
            vp_med = app.mag_vp(idx_pico);
            dbv_med = app.mag_dbv(idx_pico);
            y_val_graf = y_spec(idx_pico);

            xline(app.axFrec, f_med / 1000, '--r', 'LineWidth', 1.2);
            plot(app.axFrec, f_med / 1000, y_val_graf, 'ro', 'MarkerSize', 9, ...
                'MarkerFaceColor', [0.90, 0.15, 0.15], 'LineWidth', 1.5);

            app.lblReadFreq.Text = sprintf('Frecuencia fk (k=%d): %.3f kHz', app.k_actual, f_med / 1000);
            app.lblReadVp.Text   = sprintf('Magnitud Pico: %.4f Vp', vp_med);
            app.lblReadDBV.Text  = sprintf('Magnitud RMS:  %.2f dBV', dbv_med);
        else
            app.lblReadFreq.Text = 'Frecuencia fk: -- kHz';
            app.lblReadVp.Text   = 'Magnitud Pico: -- Vp';
            app.lblReadDBV.Text  = 'Magnitud RMS:  -- dBV';
        end
        hold(app.axFrec, 'off');
    end

    function x_rec = reconstruirHastaK(t, k_max)
        x_rec = real(app.X_complex_pos(1)) * ones(size(t));
        f0 = app.f0_estimada;
        tol = 0.05 * f0;

        for k = 1:k_max
            fk = k * f0;
            idx_rango = find(abs(app.freqs_pos - fk) <= tol);
            if isempty(idx_rango)
                [~, idx_p] = min(abs(app.freqs_pos - fk));
            else
                [~, rel_m] = max(app.mag_vp(idx_rango));
                idx_p = idx_rango(rel_m);
            end
            Ck = app.X_complex_pos(idx_p);
            x_rec = x_rec + abs(Ck) * cos(2 * pi * app.freqs_pos(idx_p) * t + angle(Ck));
        end
    end

    function alAlternarVerArmonicos(~, ~)
        app.ver_armonicos = app.btnVerArm.Value;
        if app.ver_armonicos
            app.btnVerArm.Text = 'Ver Armónicos: ON';
            app.btnVerArm.BackgroundColor = [0.85, 0.93, 1.0];
            app.btnPrevArm.Enable = 'on';
            app.btnNextArm.Enable = 'on';
            app.cbReconstruir.Enable = 'on';
        else
            app.btnVerArm.Text = 'Ver Armónicos: OFF';
            app.btnVerArm.BackgroundColor = [0.96, 0.96, 0.96];
            app.btnPrevArm.Enable = 'off';
            app.btnNextArm.Enable = 'off';
            app.cbReconstruir.Enable = 'off';
        end
        actualizarAnalisis1D();
    end

    function navegarArmonico(delta)
        nuevo_k = app.k_actual + delta;
        if nuevo_k < 1
            nuevo_k = 4;
        elseif nuevo_k > 4
            nuevo_k = 1;
        end
        app.k_actual = nuevo_k;
        app.lblArmIdx.Text = sprintf('Armónico k = %d / 4', app.k_actual);
        actualizarAnalisis1D();
    end

    %% ====================================================================
    %  FUNCIONES DE LÓGICA Y PROCESAMIENTO - PESTAÑA 2 (EPICICLOS 2D)
    %  ====================================================================

    function alCargarImagen2D(~, ~)
        [file, path] = uigetfile({'*.png;*.jpg;*.jpeg;*.bmp', 'Imágenes (PNG, JPG, BMP)'}, ...
            'Seleccione dibujo de trazo negro sobre fondo blanco');
        if isequal(file, 0), return; end

        detenerTimer2D();
        try
            img = imread(fullfile(path, file));
            if size(img, 3) == 3
                imgGray = rgb2gray(img);
            else
                imgGray = img;
            end

            maxDim = max(size(imgGray));
            if maxDim > 600
                imgGray = imresize(imgGray, 600 / maxDim);
            end

            if exist('imbinarize', 'file') == 2
                bw = ~imbinarize(imgGray);
            else
                umbral = double(min(imgGray(:)) + max(imgGray(:))) / 2;
                bw = imgGray < umbral;
            end

            if exist('bwmorph', 'file') == 2
                bw = bwmorph(bw, 'thin', Inf);
            end

            if exist('bwboundaries', 'file') == 2
                B = bwboundaries(bw, 'noholes');
                if isempty(B)
                    uialert(app.fig, 'No se detectó ningún trazo oscuro en la imagen.', 'Imagen Vacía');
                    return;
                end
                longitudes = cellfun(@length, B);
                [~, idxMax] = max(longitudes);
                contorno = B{idxMax};
                y_raw = contorno(:, 1);
                x_raw = contorno(:, 2);
            else
                [y_raw, x_raw] = find(bw);
                cx = mean(x_raw); cy = mean(y_raw);
                ang = atan2(y_raw - cy, x_raw - cx);
                [~, ord] = sort(ang);
                x_raw = x_raw(ord);
                y_raw = y_raw(ord);
            end

            maxPts = 450;
            if length(x_raw) > maxPts
                idxSub = round(linspace(1, length(x_raw), maxPts));
                x_raw = x_raw(idxSub);
                y_raw = y_raw(idxSub);
            end

            x_cent = x_raw - mean(x_raw);
            y_cent = -(y_raw - mean(y_raw));
            escala = max(max(abs(x_cent)), max(abs(y_cent)));
            if escala > 0
                x_cent = x_cent / escala;
                y_cent = y_cent / escala;
            end

            z = x_cent(:) + 1j * y_cent(:);
            procesarContornoComplejo2D(z);

        catch ME
            uialert(app.fig, ['Error al procesar la imagen: ', ME.message], 'Error de Imagen');
        end
    end

    function cargarFiguraEjemplo2D()
        detenerTimer2D();
        M = 400;
        t_param = linspace(0, 2*pi, M + 1)';
        t_param(end) = [];
        r = 1 + 0.35 * cos(5 * t_param) + 0.15 * sin(3 * t_param);
        x = r .* cos(t_param);
        y = r .* sin(t_param);
        z = (x - mean(x)) + 1j * (y - mean(y));
        procesarContornoComplejo2D(z);
    end

    function procesarContornoComplejo2D(z)
        app.z_orig = z;
        M = length(z);
        app.N_puntos_2d = M;

        Ck = fft(z) / M;
        freqs = (0:M-1)';
        freqs(freqs >= M/2) = freqs(freqs >= M/2) - M;

        [~, idxSort] = sort(abs(Ck), 'descend');
        app.ck_sorted = Ck(idxSort);
        app.freqs_2d  = freqs(idxSort);

        maxN = min(200, M);
        app.sldN2D.Limits = [2, maxN];
        app.efN2D.Limits  = [2, maxN];
        if app.N_epiciclos > maxN
            app.N_epiciclos = maxN;
            app.sldN2D.Value = maxN;
            app.efN2D.Value  = maxN;
        end

        z_cerrado = [app.z_orig; app.z_orig(1)];
        set(app.hContornoOrig, 'XData', real(z_cerrado), 'YData', imag(z_cerrado));

        limMax = max(max(abs(real(app.z_orig))), max(abs(imag(app.z_orig)))) * 1.35;
        if limMax == 0, limMax = 1.5; end
        xlim(app.axEpiciclos, [-limMax, limMax]);
        ylim(app.axEpiciclos, [-limMax, limMax]);

        app.lblPuntos2D.Text = sprintf('Puntos del contorno (M): %d', M);
        actualizarMetricasEnergia2D();
        reiniciarAnimacion2D();
    end

    function alCambiarN2D(nuevoN)
        app.N_epiciclos = round(nuevoN);
        app.sldN2D.Value = app.N_epiciclos;
        app.efN2D.Value  = app.N_epiciclos;
        actualizarMetricasEnergia2D();
        title(app.axEpiciclos, sprintf('Epiciclos de Fourier 2D | N = %d vectores rotatorios', app.N_epiciclos));

        if ~app.animando
            dibujarFrameEpiciclos2D(app.paso_anim);
        end
    end

    function actualizarMetricasEnergia2D()
        if isempty(app.ck_sorted), return; end
        energiaTotal = sum(abs(app.ck_sorted).^2);
        N_act = min(app.N_epiciclos, length(app.ck_sorted));
        energiaN = sum(abs(app.ck_sorted(1:N_act)).^2);
        app.lblEnergia2D.Text = sprintf('Energía espectral capturada: %.2f %%', 100 * (energiaN / energiaTotal));
    end

    function alAlternarAnimacion2D(~, ~)
        if isempty(app.z_orig), return; end
        if app.animando
            detenerTimer2D();
        else
            app.animando = true;
            app.btnAnimar2D.Text = 'Pausar Animación';
            app.btnAnimar2D.BackgroundColor = [1.0, 0.92, 0.85];
            start(app.timer_anim);
        end
    end

    function detenerTimer2D()
        app.animando = false;
        if isfield(app, 'btnAnimar2D') && isvalid(app.btnAnimar2D)
            app.btnAnimar2D.Text = 'Iniciar / Pausar Animación';
            app.btnAnimar2D.BackgroundColor = [0.88, 0.96, 0.89];
        end
        if isfield(app, 'timer_anim') && ~isempty(app.timer_anim) && isvalid(app.timer_anim) && strcmp(app.timer_anim.Running, 'on')
            stop(app.timer_anim);
        end
    end

    function reiniciarAnimacion2D()
        app.paso_anim = 0;
        app.trazo_x = nan(1, app.N_puntos_2d + 1);
        app.trazo_y = nan(1, app.N_puntos_2d + 1);
        app.idx_trazo = 0;
        title(app.axEpiciclos, sprintf('Epiciclos de Fourier 2D | N = %d vectores rotatorios', app.N_epiciclos));
        dibujarFrameEpiciclos2D(0);
    end

    function pasoAnimacion2D()
        if isempty(app.z_orig) || ~isvalid(app.fig)
            detenerTimer2D();
            return;
        end
        M = app.N_puntos_2d;
        vel = round(app.sldVel2D.Value);
        app.paso_anim = app.paso_anim + vel;
        if app.paso_anim >= M
            app.paso_anim = 0;
            app.trazo_x(:) = NaN;
            app.trazo_y(:) = NaN;
            app.idx_trazo = 0;
        end
        dibujarFrameEpiciclos2D(app.paso_anim);
    end

    function dibujarFrameEpiciclos2D(n_idx)
        if isempty(app.z_orig) || ~isvalid(app.axEpiciclos), return; end

        M = app.N_puntos_2d;
        N_act = min(app.N_epiciclos, M);

        c_sub = app.ck_sorted(1:N_act);
        f_sub = app.freqs_2d(1:N_act);
        vectores = c_sub .* exp(1j * 2 * pi * f_sub * n_idx / M);

        centros = [0 + 0j; cumsum(vectores)];
        puntaFinal = centros(end);

        app.idx_trazo = app.idx_trazo + 1;
        if app.idx_trazo <= length(app.trazo_x)
            app.trazo_x(app.idx_trazo) = real(puntaFinal);
            app.trazo_y(app.idx_trazo) = imag(puntaFinal);
        end

        radios = abs(vectores);
        visibles = radios > 0.008;
        if any(visibles)
            malla_circ = centros([visibles; false]) + radios(visibles) * app.circ_unit_nan;
            vec_circ = malla_circ.';
            vec_circ = vec_circ(:);
            set(app.hCirculos, 'XData', real(vec_circ), 'YData', imag(vec_circ));
        else
            set(app.hCirculos, 'XData', NaN, 'YData', NaN);
        end

        set(app.hVectores, 'XData', real(centros), 'YData', imag(centros));
        set(app.hTrazo,    'XData', app.trazo_x(1:app.idx_trazo), 'YData', app.trazo_y(1:app.idx_trazo));
        set(app.hPunta,    'XData', real(puntaFinal), 'YData', imag(puntaFinal));
        drawnow limitrate;
    end

    %% ====================================================================
    %  FUNCIONES DE LÓGICA Y PROCESAMIENTO - PESTAÑA 3 (AUDIO)
    %  ====================================================================

    function generarAcordePruebaAudio()
        detenerAudio();
        fs = 44100;
        dur = 2.5;
        t_aud = (0 : 1/fs : dur - 1/fs)';
        % Acorde Do Mayor (C4=261.63 Hz, E4=329.63 Hz, G4=392.00 Hz) con armónicos y envolvente
        env = sin(pi * t_aud / dur).^0.5;
        y = 0.45 * sin(2*pi*261.63*t_aud) + 0.25 * sin(2*pi*523.25*t_aud) + ...
            0.35 * sin(2*pi*329.63*t_aud) + 0.15 * sin(2*pi*659.26*t_aud) + ...
            0.35 * sin(2*pi*392.00*t_aud) + 0.12 * sin(2*pi*1176.0*t_aud);
        y = (y .* env);
        y = y / max(abs(y));

        app.audio_orig = y;
        app.fs_audio = fs;
        app.audio_nombre = 'Acorde Do Mayor (C4-E4-G4 + Armónicos)';
        actualizarConfigRangoAudio();
        procesarAudioFourier();
    end

    function alGrabarVoz3D(~, ~)
        detenerAudio();
        try
            fs = 44100;
            recObj = audiorecorder(fs, 16, 1);
            app.btnGrabarAudio.Text = 'GRABANDO... (Hable ahora 3s)';
            app.btnGrabarAudio.BackgroundColor = [0.95, 0.35, 0.35];
            drawnow;

            recordblocking(recObj, 3.0);

            app.btnGrabarAudio.Text = 'Grabar Voz en Vivo (3 seg)...';
            app.btnGrabarAudio.BackgroundColor = [1.0, 0.90, 0.90];

            y = getaudiodata(recObj);
            if max(abs(y)) > 0
                y = y / max(abs(y));
            end
            app.audio_orig = y;
            app.fs_audio = fs;
            app.audio_nombre = 'Grabación de Voz en Vivo (3.0 s)';
            actualizarConfigRangoAudio();
            procesarAudioFourier();
        catch ME
            app.btnGrabarAudio.Text = 'Grabar Voz en Vivo (3 seg)...';
            app.btnGrabarAudio.BackgroundColor = [1.0, 0.90, 0.90];
            uialert(app.fig, ['No se pudo acceder al micrófono: ', ME.message], 'Error de Grabación');
        end
    end

    function alCargarArchivoAudio(~, ~)
        detenerAudio();
        [file, path] = uigetfile({'*.wav;*.mp3;*.m4a;*.flac;*.ogg', 'Archivos de Audio (WAV, MP3, M4A)'}, ...
            'Seleccione un archivo de audio');
        if isequal(file, 0), return; end

        try
            [y, fs] = audioread(fullfile(path, file));
            % Convertir a mono si es estéreo
            if size(y, 2) > 1
                y = mean(y, 2);
            end
            % Limitar a máximo 8 segundos para mantener respuesta instantánea
            maxMuestras = 8 * fs;
            if length(y) > maxMuestras
                y = y(1:maxMuestras);
            end
            if max(abs(y)) > 0
                y = y / max(abs(y));
            end

            app.audio_orig = y;
            app.fs_audio = fs;
            app.audio_nombre = file;
            actualizarConfigRangoAudio();
            procesarAudioFourier();
        catch ME
            uialert(app.fig, ['Error al cargar el audio: ', ME.message], 'Error de Audio');
        end
    end

    function actualizarConfigRangoAudio()
        modo = app.ddModoAudio.Value;
        nyquist = floor(app.fs_audio / 2) - 10;
        if strcmp(modo, 'Filtro Pasa-Bajos (Ancho de Banda fc)')
            app.lblParamAudio.Text = 'Frecuencia de corte fc [Hz]:';
            limMax = min(12000, nyquist);
            app.sldParamAudio.Limits = [100, limMax];
            app.efParamAudio.Limits  = [50, nyquist];
            valDef = min(1500, limMax);
            app.sldParamAudio.Value = valDef;
            app.efParamAudio.Value  = valDef;
        else
            app.lblParamAudio.Text = 'Coeficientes Top-N [%]:';
            app.sldParamAudio.Limits = [0.2, 50];
            app.efParamAudio.Limits  = [0.1, 100];
            app.sldParamAudio.Value = 5;
            app.efParamAudio.Value  = 5;
        end
    end

    function alCambiarModoAudio(~, ~)
        actualizarConfigRangoAudio();
        procesarAudioFourier();
    end

    function alCambiarParamAudio(val)
        app.sldParamAudio.Value = max(app.sldParamAudio.Limits(1), min(app.sldParamAudio.Limits(2), val));
        app.efParamAudio.Value  = val;
        procesarAudioFourier();
    end

    function procesarAudioFourier()
        if isempty(app.audio_orig), return; end

        y = app.audio_orig;
        fs = app.fs_audio;
        N = length(y);

        % 1. Transformada Rápida de Fourier completa
        Y = fft(y);
        freqs_full = (0:N-1)' * (fs / N);
        % Frecuencias reales bilaterales [0 .. fs/2]
        f_bilateral = freqs_full;
        f_bilateral(f_bilateral > fs/2) = fs - f_bilateral(f_bilateral > fs/2);

        modo = app.ddModoAudio.Value;
        param = app.efParamAudio.Value;

        if strcmp(modo, 'Filtro Pasa-Bajos (Ancho de Banda fc)')
            % Máscara pasa-bajos ideal en frecuencia
            mascara = f_bilateral <= param;
            Y_filt = Y .* mascara;
            subtitulo = sprintf('Filtro Pasa-Bajos Ideal | fc = %.0f Hz', param);
        else
            % Compresión Top-N%: conservar solo el porcentaje más energético de coeficientes
            mitad = floor(N/2) + 1;
            mags_pos = abs(Y(1:mitad));
            k_keep = max(1, round((param / 100) * mitad));
            [~, idx_ord] = sort(mags_pos, 'descend');
            mascara_pos = false(mitad, 1);
            mascara_pos(idx_ord(1:k_keep)) = true;

            % Reconstruir simetría hermítica para IFFT real
            mascara = false(N, 1);
            mascara(1:mitad) = mascara_pos;
            if mod(N, 2) == 0
                mascara(mitad+1:end) = flipud(mascara_pos(2:end-1));
            else
                mascara(mitad+1:end) = flipud(mascara_pos(2:end));
            end
            Y_filt = Y .* mascara;
            subtitulo = sprintf('Compresión Top-N | Conservando %.1f%% de coeficientes', param);
        end

        % 2. Reconstrucción temporal mediante IFFT
        y_rec = real(ifft(Y_filt));
        app.audio_rec = y_rec;

        % 3. Métricas de Parseval (Potencia Conservada) y Fundamental f0
        pot_orig = sum(abs(Y).^2);
        pot_filt = sum(abs(Y_filt).^2);
        pct_potencia = 100 * (pot_filt / max(pot_orig, eps));

        mitad = floor(N/2);
        f_pos = (0:mitad-1)' * (fs / N);
        mag_orig_pos = (2/N) * abs(Y(1:mitad));
        mag_filt_pos = (2/N) * abs(Y_filt(1:mitad));

        % Estimar f0 dominante por encima de 60 Hz
        idx_voz = find(f_pos >= 60 & f_pos <= 2000);
        [~, idx_f0] = max(mag_orig_pos(idx_voz));
        f0_aud = f_pos(idx_voz(idx_f0));

        coefs_activos = sum(mascara(1:mitad));
        app.lblPotenciaAudio.Text = sprintf('Potencia Conservada: %.2f %%', pct_potencia);
        app.lblCoefsAudio.Text    = sprintf('Coeficientes Activos: %d / %d', coefs_activos, mitad);
        app.lblF0Audio.Text       = sprintf('Frecuencia Fundamental f0: %.1f Hz', f0_aud);

        % 4. Graficación Temporal (Submuestreo visual si es muy largo para fluidez)
        t_aud = (0:N-1)' / fs;
        paso_vis = max(1, floor(N / 8000));
        idx_v = 1:paso_vis:N;

        cla(app.axAudioTiempo);
        hold(app.axAudioTiempo, 'on');
        plot(app.axAudioTiempo, t_aud(idx_v), y(idx_v), 'Color', [0.75, 0.78, 0.82], 'LineWidth', 1.1, 'DisplayName', 'Audio Original');
        plot(app.axAudioTiempo, t_aud(idx_v), y_rec(idx_v), 'Color', [0.10, 0.45, 0.80], 'LineWidth', 1.1, 'DisplayName', 'Reconstruido (Fourier)');
        hold(app.axAudioTiempo, 'off');
        xlim(app.axAudioTiempo, [0, t_aud(end)]);
        ylim(app.axAudioTiempo, [-1.1, 1.1]);
        title(app.axAudioTiempo, sprintf('%s | %s', app.audio_nombre, subtitulo));
        legend(app.axAudioTiempo, 'Location', 'northeast');

        % 5. Graficación Espectral (0 a 10 kHz en dB)
        fmax_vis = min(10000, fs/2);
        idx_f_vis = find(f_pos <= fmax_vis);
        paso_f = max(1, floor(length(idx_f_vis) / 4000));
        idx_fv = idx_f_vis(1:paso_f:end);

        db_orig = 20 * log10(max(mag_orig_pos(idx_fv), 1e-7));
        db_filt = 20 * log10(max(mag_filt_pos(idx_fv), 1e-7));

        cla(app.axAudioFrec);
        hold(app.axAudioFrec, 'on');
        plot(app.axAudioFrec, f_pos(idx_fv)/1000, db_orig, 'Color', [0.78, 0.80, 0.84], 'LineWidth', 1.0, 'DisplayName', 'Espectro Original');
        plot(app.axAudioFrec, f_pos(idx_fv)/1000, db_filt, 'Color', [0.85, 0.18, 0.18], 'LineWidth', 1.1, 'DisplayName', 'Espectro Conservado');
        if strcmp(modo, 'Filtro Pasa-Bajos (Ancho de Banda fc)')
            xline(app.axAudioFrec, param/1000, '--k', 'LineWidth', 1.3, 'DisplayName', 'Corte fc');
        end
        hold(app.axAudioFrec, 'off');
        xlim(app.axAudioFrec, [0, fmax_vis/1000]);
        ylim(app.axAudioFrec, [-110, max(db_orig) + 8]);
        title(app.axAudioFrec, 'Contenido Espectral Conservado vs. Eliminado');
        legend(app.axAudioFrec, 'Location', 'northeast');
    end

    function reproducirAudio(esOriginal)
        detenerAudio();
        if isempty(app.audio_orig), return; end
        if esOriginal
            senial = app.audio_orig;
        else
            senial = app.audio_rec;
            if max(abs(senial)) > 1
                senial = senial / max(abs(senial));
            end
        end
        app.player_audio = audioplayer(senial, app.fs_audio);
        play(app.player_audio);
    end

    function detenerAudio()
        if isfield(app, 'player_audio') && ~isempty(app.player_audio) && isvalid(app.player_audio)
            stop(app.player_audio);
        end
    end

    %% ====================================================================
    %  CIERRE SEGURO DE LA APLICACIÓN
    %  ====================================================================
    function alCerrarVentana(~, ~)
        try
            detenerAudio();
            if isfield(app, 'timer_anim') && ~isempty(app.timer_anim) && isvalid(app.timer_anim)
                stop(app.timer_anim);
                delete(app.timer_anim);
            end
        catch
        end
        if isfield(app, 'fig') && isvalid(app.fig)
            delete(app.fig);
        end
    end

end]
% =========================================================================
```

---

## Declaración de Uso de Inteligencia Artificial

<!-- ======================================================================
     [En cumplimiento con las buenas prácticas de integridad académica de la Universidad Nacional de Colombia, se declara que durante el desarrollo del componente complementario de simulación interactiva en MATLAB R2026a (Laboratorio_Fourier_UNAL.m) se empleó el modelo de inteligencia artificial generativa Gemini (Google) como herramienta de asistencia en ingeniería de software y visualización.El alcance de la asistencia y la supervisión humana se distribuyeron de la siguiente manera:Diseño y especificación funcional (Autoría del estudiante): Definición de los requerimientos pedagógicos de la interfaz, selección de señales de prueba, diseño del navegador interactivo de los primeros cuatro armónicos ($k = 1\dots4$), especificación de lectura para archivos .csv exportados del osciloscopio Rigol DHO812 y concepción de los módulos demostrativos de epiciclos complejos 2D y filtrado espectral de audio.Implementación de código y optimización (Asistencia de IA): Estructuración de la arquitectura gráfica moderna mediante uifigure y uitabgroup, vectorización del renderizado de epiciclos y sintaxis de manejo de eventos (callbacks y timer).Verificación y validación experimental (Autoría del estudiante): Revisión de las formulaciones matemáticas (normalización de espectro unilateral, factor de ganancia coherente para ventanas, conversión a $\text{dBV}_{\text{rms}}$ y teorema de Parseval), depuración del entorno en MATLAB R2026a y contraste de los resultados numéricos frente a las mediciones experimentales obtenidas en el laboratorio.]
     ====================================================================== -->
