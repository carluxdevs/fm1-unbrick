# Guía completa para revivir un M-VAVE FM-1 bloqueado (*hard-brick*)

Guía práctica, visual y paso a paso —pensada para **personas sin conocimientos técnicos**— para recuperar un sintetizador **M-VAVE FM-1** que se ha quedado con la **pantalla completamente en negro** y **no responde por USB**, utilizando una placa **RP2040-Zero** (o **Seeed Studio XIAO RP2040**) en **macOS** *(también válida para Windows y Linux)*.

> [!WARNING]
> **Uso bajo tu propia responsabilidad.** Esta guía documenta un proceso de recuperación real probado con éxito en un **M-VAVE FM-1 con el logotipo `M-VAVE` debajo de la pantalla** (lote reciente con chip de memoria flash `0xB36014`, 1 MiB) en **macOS**. No modifica el gestor de arranque base (`0x0000..0x3FFF`), realiza antes una copia de seguridad doble de tu memoria y verifica cada byte al escribir.

<p align="center">
  <img src="assets/fm1-modelo-logo.jpg" alt="M-VAVE FM-1 con el logotipo M-VAVE debajo de la pantalla" width="420" />
</p>

> **Sobre este modelo (logo `M-VAVE` debajo de la pantalla):** Las unidades recientes que llevan este logotipo frontal suelen montar el chip de memoria flash `0xB36014` en lugar del `0x856014` de los primeros lotes. Por eso es muy importante usar una versión actualizada de `MvaveFM1Unbricker` (que ya acepta ambos chips sin errores) y no intentar restaurar directamente V16 con el *Transporter*.

---

## Índice

1. [¿Cuándo necesitas esta guía?](#1-cuándo-necesitas-esta-guía)
2. [¿Qué hace este método? (Explicado fácil)](#2-qué-hace-este-método-explicado-fácil)
3. [Materiales que necesitas](#3-materiales-que-necesitas)
4. [Programas y archivos que debes descargar](#4-programas-y-archivos-que-debes-descargar)
5. [Esquema general del montaje](#5-esquema-general-del-montaje)
6. [Cómo preparar y soldar los pines de la RP2040-Zero](#6-cómo-preparar-y-soldar-los-pines-de-la-rp2040-zero)
7. [Tutorial paso a paso](#7-tutorial-paso-a-paso)
8. [Cómo evitar que vuelva a bloquearse en el futuro](#8-cómo-evitar-que-vuelva-a-bloquearse-en-el-futuro)
9. [Solución de problemas comunes (lo que suele fallar)](#9-solución-de-problemas-comunes-lo-que-suele-fallar)
10. [Recomendaciones sobre firmwares (V14, V15, V16 y alternativos)](#10-recomendaciones-sobre-firmwares-v14-v15-v16-y-alternativos)
11. [Rutas alternativas y referencias](#11-rutas-alternativas-y-referencias)

---

## 1. ¿Cuándo necesitas esta guía?

> **Contexto real de este caso:** En mi unidad (el modelo reciente con el logotipo `M-VAVE` debajo de la pantalla), tras fallar una actualización de firmware, al encender el FM-1 **la pantalla se quedaba en negro produciendo algunos glitches visuales**, sin arrancar ni responder a ningún botón y quedando totalmente inutilizable.

Este tutorial es para ti si se cumplen **todas** estas condiciones tras una actualización fallida o interrumpida:

* Al encender el M-VAVE FM-1, **la pantalla se queda en negro** (o hace ligeros *glitches* / destellos sin llegar a mostrar el sistema).
* Al enchufarlo al ordenador con un cable USB-C normal, los programas de actualización (el oficial de M-VAVE u otros) dicen **"FM-1 not found"**.
* El ordenador **no detecta absolutamente nada** por USB (ni dispositivo MIDI ni una unidad llamada `WL82 UBOOT1.00`).
* Mantener pulsado `OCT-` al encender, o `OCT-` + `OCT+` + `HOME` durante 5 segundos, tampoco hace nada.

> [!NOTE]
> **¿Y si tu ordenador SÍ detecta un disco llamado `WL82 UBOOT1.00`?**
> En ese caso estás de suerte: tu FM-1 tiene un *soft-brick* y **no necesitas comprar ninguna placa ni soldar cables**. Puedes recuperarlo directamente por cable USB siguiendo el apartado inicial de [MvaveFM1Unbricker](https://github.com/Quixotic7/MvaveFM1Unbricker).

---

## 2. ¿Qué hace este método? (Explicado fácil)

Cuando una actualización de firmware se corta a medias, el sistema del FM-1 se queda "congelado" antes de poder encender la pantalla o el puerto USB normal.

Sin embargo, el chip interno del FM-1 (un *JieLi WL82 / AC791N*) tiene un **modo de rescate de fábrica imborrable** que solo despierta si recibe una señal eléctrica concreta justo en el instante en que enciendes el aparato.

La pequeña placa **RP2040-Zero** actúa como una "llave puente" entre tu ordenador y el FM-1:
1. Envía esa señal especial al FM-1 cuando lo enciendes para despertarlo.
2. Lee toda la memoria actual de tu FM-1 **dos veces** y guarda una copia de seguridad verificada en tu ordenador.
3. Reinstala el firmware oficial **V15** y comprueba byte a byte que ha quedado perfecto.

---

## 3. Materiales que necesitas

| Material | Para qué sirve | Notas importantes |
| :--- | :--- | :--- |
| **1 placa RP2040-Zero** *(o Seeed Studio XIAO RP2040 con pines pre-soldados)* | Hace de puente USB para despertar el chip del FM-1. | La guía original usa la *Seeed XIAO RP2040*, pero la **RP2040-Zero** funciona igual (cambiando la posición de los pines como se explica abajo). **No compres la RP2350**, no es compatible. |
| **Tira de pines macho (2.54 mm)** | Para conectar los cables Dupont a la placa. | A menudo viene incluida con la RP2040-Zero sin soldar. |
| **1 cable USB-C macho a 4 pines Dupont hembra** (*pigtail*) | Conecta el puerto USB-C del FM-1 a los pines de la placa. | Trae 4 cables sueltos: normalmente **verde, blanco, negro y rojo**. |
| **1 cable USB-C de DATOS** | Conecta la RP2040-Zero a tu ordenador. | ⚠️ **Tiene que transmitir datos.** Muchos cables de cargador son solo de corriente y no sirven. |
| **Soldador y estaño** *(o el truco del alambre bajo tu propio riesgo 😅)* | Para asegurar el contacto eléctrico entre los pines y la placa RP2040-Zero. | **Lo recomendable es soldar** (en cualquier tienda de electrónica te dan 3 puntos en un minuto). *Nota personal:* yo **no llegué a soldar**: usé un alambre plastificado apretando ambas tiras de pines para hacer tensión contra el cobre. Reconozco abiertamente que es una chapuza casera, ¡pero a mí me funcionó sin tener que soldar! (Ver fotos abajo). |
| **Cinta aislante** | Para tapar la punta del cable rojo. | Evita cortocircuitos accidentales. |

<p align="center">
  <img src="assets/rp2040-zero.jpg" alt="Placa RP2040-Zero" width="280" />
  &nbsp;&nbsp;&nbsp;
  <img src="assets/cable-usbc-dupont.jpg" alt="Cable USB-C a 4 pines Dupont (pigtail)" width="320" />
</p>

---

## 4. Programas y archivos que debes descargar

Antes de tocar ningún cable, descarga estos archivos en tu ordenador:

1. **Python 3 (versión 3.9 o superior):**
   * En Mac puedes comprobar si ya lo tienes abriendo la app **Terminal** y escribiendo `python3 --version`. Si te pide instalar herramientas o no aparece, descárgalo desde [python.org/downloads](https://www.python.org/downloads/).
2. **MvaveFM1Unbricker (la herramienta de rescate):**
   * Ve a [github.com/Quixotic7/MvaveFM1Unbricker](https://github.com/Quixotic7/MvaveFM1Unbricker).
   * Pulsa el botón verde **`Code`** → **`Download ZIP`**.
   * Descomprime el archivo ZIP dentro de tu carpeta **Descargas** (te quedará una carpeta llamada `MvaveFM1Unbricker-main`).
3. **Firmware oficial V15 del FM-1 (`FM-1v15.fwsc`):**
   * **Descarga directa desde este repositorio:** haz clic en **[assets/FM-1v15.fwsc](assets/FM-1v15.fwsc)** (y luego pulsa el icono de descarga *Download raw file* arriba a la derecha en GitHub).
   * *Alternativas:* también puedes conseguirlo en [Quixotic7/FM1Backups](https://github.com/Quixotic7/FM1Backups) o en la web oficial de M-VAVE ([m-vave.com/product?id=fm-1](https://www.m-vave.com/product?id=fm-1)) *(nota: M-VAVE a veces solo enlaza la última versión V16)*.
   * Copia el archivo `FM-1v15.fwsc` **dentro de la carpeta `MvaveFM1Unbricker-main`**.
   * ⚠️ **Usa la versión V15**, no la V16. El sistema de rescate comprueba automáticamente que el archivo es la V15 oficial mediante su firma digital (*sha256* de archivo `db1642b2…`, región firmware `6edf3c37…`). Una vez que el FM-1 reviva en V15, ya podrás actualizarlo normalmente al firmware que quieras.
   * *(Este binario pertenece a M-VAVE y se adjunta en `assets/` únicamente como respaldo para facilitar la recuperación).*

---

## 5. Esquema general del montaje

Así es como va conectado todo el sistema de extremo a extremo:

<p align="center">
  <img src="assets/esquema-general.png" alt="Esquema general del montaje" width="760" />
</p>

---

## 6. Cómo preparar y soldar los pines de la RP2040-Zero

Este es el punto donde más gente se atasca. **Presta mucha atención a la orientación de la placa y de los pines amarillos.**

### Diferencia entre XIAO RP2040 y RP2040-Zero
Los programas internos usan exactamente las mismas señales del chip (`GP0`, `GP1` y `GND`), pero están situadas en lugares distintos de la placa:

| Señal del FM-1 | Color habitual del cable | En **Seeed XIAO RP2040** | En **RP2040-Zero** |
| :--- | :--- | :--- | :--- |
| **D+** (`GP0`) | 🟢 **Verde** | `D6` (abajo a la izquierda) | **`0`** (**arriba** a la derecha, junto al USB-C) |
| **D-** (`GP1`) | ⚪ **Blanco** | `D7` (abajo a la derecha) | **`1`** (**arriba** a la derecha, debajo del `0`) |
| **GND** | ⚫ **Negro** | `GND` (arriba a la derecha) | **`GND`** (**arriba** a la izquierda, debajo de `5V`) |
| **VBUS (5V)** | 🔴 **Rojo** | **NO conectar** | **NO conectar** |

### Cómo colocar los pines amarillos y soldarlos (configuración probada)
1. Llama **Cara A** a la parte superior de la placa (donde están el conector **USB-C** y los botones **`BOOT`** y **`RESET`**) y **Cara B** a la parte trasera lisa.
2. Introduce las tiras de pines amarillos desde la **Cara A** hacia la **Cara B**, de forma que:
   * El **plástico amarillo** quede apoyado en la **Cara A** (lado del USB-C y botones).
   * Las **puntas largas** de los pines sobresalgan hacia abajo por la **Cara B**.
3. **Suelda con estaño** las puntas cortas en la **Cara A** uniéndolas firmemente al aro dorado de los agujeros **`0`**, **`1`** y **`GND`** *(si sueldas todos los pines de ambas tiras, mejor firmeza tendrás)*.
4. Da la vuelta a la placa y enchufa los cables Dupont en las **puntas largas de la Cara B** (recuerda que al mirar la placa por detrás, izquierda y derecha quedan invertidas en espejo, pero los agujeros son los mismos **`0`**, **`1`** y **`GND`**).

<p align="center">
  <img src="assets/rp2040-zero-pines-guia.png" alt="Guía de pines RP2040-Zero Cara A y Cara B" width="760" />
</p>

> [!IMPORTANT]
> **Nunca** dejes los pines metidos "a presión" sin más: quedan bailando dentro del agujero dorado y el ordenador no detectará el FM-1 (o dará fallos aleatorios como `false ACK`).
>
> **¿Y si no tienes soldador? El "método chapuza" del alambre que me salvó:**
> Si tienes soldador, **suelda** (es lo limpio y seguro). Pero reconozco con total sinceridad y algo de vergüenza técnica que **yo no soldé**: como no quería esperar a soldar, pasé un **alambre plastificado** rodeando las dos tiras de pines amarillas y apretándolo para crear tensión lateral, forzando así que los pines hicieran contacto firme contra el borde dorado de los agujeros. Es una chapuza de campeonato, lo sé... ¡pero me funcionó a la perfección para revivir el FM-1 sin tocar un soldador! Aquí puedes ver cómo quedó mi montaje real:

<p align="center">
  <img src="assets/rp2040-zero-sin-soldar-alambre.jpg" alt="Truco del alambre creando tensión en los pines amarillos sin soldar" width="260" />
  &nbsp;&nbsp;&nbsp;
  <img src="assets/rp2040-zero-cableado-final.jpg" alt="Montaje final con alambre en Cara A y cables Dupont en Cara B" width="320" />
</p>

---

## 7. Tutorial paso a paso

### Paso 0: Preparar los archivos y cargar el FM-1
1. **Carga el FM-1 al 100%** enchufándolo a un cargador USB normal de 5V (durante la recuperación el cable conectado al ordenador no carga el FM-1). Después, **apágalo y déjalo desenchufado**.
2. **Desconecta otros dispositivos USB** del ordenador (pendrives, discos externos, hubs) para evitar confusiones.
3. Abre la aplicación **Terminal** en tu Mac (puedes buscar "Terminal" en Spotlight con `Cmd + Espacio`).
4. Entra en la carpeta descargada y ejecuta el configurador inicial (requiere internet solo esta vez):
   ```bash
   cd ~/Downloads/MvaveFM1Unbricker-main
   python3 fm1_transporter_recover.py setup
   ```
   Esto descargará el cargador oficial de JieLi (`wl82loader.bin`), instalará la librería `pyserial` y fabricará el archivo definitivo **`transporter/fm1_transporter.uf2`**.

---

### Paso 1: Grabar el programa *Transporter* en la RP2040-Zero
*(Haz este paso con la placa **totalmente suelta**, sin los cables hacia el FM-1 conectados).*

1. Con la RP2040-Zero desenchufada del ordenador, **mantén pulsado su botón `BOOT`**.
2. **Sin soltar el botón `BOOT`**, enchufa el cable USB-C de datos al ordenador. Cuenta 1 segundo y **suelta `BOOT`**.
   * *(Nota: El botón **`BOOT`** sirve para que la placa arranque como si fuera un pendrive y deje copiar un programa nuevo. El botón **`RESET`** simplemente la reinicia).*
3. **Comprueba en la Terminal cómo se llama el disco en tu Mac:**
   En Windows y Linux suele llamarse `RPI-RP2`, pero **en macOS muchas veces aparece en el Finder como `NO NAME`**. Compruébalo ejecutando:
   ```bash
   ls "/Volumes/NO NAME"
   ```
   *(Si no sale nada ahí, prueba con `ls /Volumes/RPI-RP2`).* Debes ver dos archivos: `INDEX.HTM` e `INFO_UF2.TXT`.
4. **Copia el firmware dentro de la placa:**
   ⚠️ Asegúrate de copiar **`fm1_transporter.uf2`** (y **nunca** el archivo `fm1_transporter-a632d92-placeholder.uf2`, que es solo una plantilla vacía):
   * Si en tu Mac se llama **`NO NAME`**:
     ```bash
     cp ~/Downloads/MvaveFM1Unbricker-main/transporter/fm1_transporter.uf2 "/Volumes/NO NAME/"
     ```
   * Si en tu Mac se llama **`RPI-RP2`**:
     ```bash
     cp ~/Downloads/MvaveFM1Unbricker-main/transporter/fm1_transporter.uf2 "/Volumes/RPI-RP2/"
     ```
5. Al terminar de copiar, la placa se reiniciará sola en un par de segundos y el disco desaparecerá (es normal).
6. Si macOS muestra una ventana emergente preguntando: **`¿Quieres conectar «kurogedelic FM-1 Transporter» a este Mac?`**, pulsa **Permitir**.
7. **Desenchufa** la RP2040-Zero del ordenador.

---

### Paso 2: Conectar los 3 cables al FM-1 (con el FM-1 APAGADO)
Con el **FM-1 apagado** y la **RP2040-Zero desenchufada del ordenador**:

1. Conecta los cables del *pigtail* USB-C en las puntas largas de la **Cara B** de tu RP2040-Zero (comprobando por la Cara A qué número corresponde a cada pin):
   * Pin **`0`** ➔ cable **🟢 Verde** (D+)
   * Pin **`1`** ➔ cable **⚪ Blanco** (D-)
   * Pin **`GND`** ➔ cable **⚫ Negro** (GND)
   * Cable **🔴 Rojo** (VBUS / 5V) ➔ **NO lo conectes a ningún sitio** y tápale la punta con cinta aislante.
2. Enchufa el conector USB-C de ese cable en el puerto USB-C del **FM-1** *(el FM-1 sigue **APAGADO**)*.

---

### Paso 3: Conectar al Mac y arrancar el asistente
1. Enchufa el cable USB-C de datos desde la RP2040-Zero al **Mac** (si vuelve a preguntar *"¿Quieres conectar kurogedelic FM-1 Transporter?"*, pulsa **Permitir**).
2. **No enciendas el FM-1 todavía.** *(Es obligatorio abrir primero el programa en el ordenador; si enciendes el FM-1 antes, la comunicación se bloquea).*
3. En la **Terminal**, ejecuta el asistente:
   ```bash
   cd ~/Downloads/MvaveFM1Unbricker-main
   python3 fm1_transporter_recover.py wizard
   ```

---

### Paso 4: Seguir las instrucciones en pantalla
El asistente tiene 6 pasos numerados (`Step 0` a `Step 6`):

1. **Step 0 (Comprobaciones):** Verifica automáticamente `fm1_transporter.uf2`, `pyserial` y tu archivo oficial **V15**.
2. **Step 1 (Flashear la placa):** Como ya grabaste la placa en el Paso 1 (y en Mac se montó como `NO NAME`), cuando te diga:
   `Press Enter when the XIAO is plugged in (or type skip if it already runs the Transporter firmware) (q quits):`
   👉 Escribe **`skip`** y pulsa **Enter**.
3. **Step 2 (Cableado y encendido del FM-1):**
   * Primera pregunta: *`Press Enter when the wires are connected, the XIAO is plugged back in and the FM-1 is still OFF (q quits):`*
     👉 Con el FM-1 aún **APAGADO**, pulsa **Enter**.
   * Segunda pregunta: *`Now switch the FM-1 ON. Its screen stays dark: that is expected. Press Enter right after you have switched the FM-1 on (q quits):`*
     👉 **Enciende el FM-1 ahora** (la pantalla seguirá negra, es normal) y **justo después pulsa Enter**.
4. **Detección del chip:**
   Si todo está bien conectado, verás en pantalla:
   ```text
   Transporter: [...] UBOOT READY: enumerated and answered INQUIRY via the PIO host.
   Info        OK key=980F type=3 id=B36014
   ```
   *(El `id` será `856014` o `B36014` dependiendo del año de fabricación de tu FM-1; ambos son válidos).*
5. **Step 3 y 4 (Copia de seguridad automática):**
   El programa leerá toda la memoria de tu FM-1 **dos veces** (tarda alrededor de 1 minuto) y guardará una copia de seguridad en la carpeta `backups/`. **No toques los cables ni apagues nada mientras lee.**
6. **Step 5 (Confirmación para escribir V15):**
   Te mostrará un resumen y te pedirá confirmar que quieres restaurar el firmware **V15**.
   👉 Escribe **`WRITE`** (todo en mayúsculas) y pulsa **Enter**.

---

### Paso 5: Terminar y encender el FM-1 resucitado
Cuando termine la escritura y la verificación final (`Final full read EQUALS the expected image`), verás `Step 6 of 6: finish`:

1. **Apaga** el FM-1.
2. **Desconecta** los cables del FM-1 y del ordenador.
3. **Enciende** el FM-1 normalmente.
4. ¡Listo! La pantalla encenderá con el firmware oficial **V15** funcionando de nuevo.

---

## 8. Cómo evitar que vuelva a bloquearse en el futuro

La mayoría de bloqueos ocurren porque el FM-1 se apaga o pierde la conexión USB en mitad de una actualización (el FM-1 usa su batería interna durante las escrituras, aunque esté enchufado al ordenador):

* **Carga el FM-1 al 100%** antes de instalar cualquier firmware o actualización.
* Enchufa el FM-1 **directamente al ordenador** (evita adaptadores o hubs USB baratos) con un cable USB-C de datos fiable.
* **Evita que el ordenador se duerma** durante la actualización. En macOS puedes abrir una Terminal y ejecutar:
  ```bash
  caffeinate -dimsu
  ```
  *(mantiene el Mac despierto mientras esa ventana siga abierta).*

---

## 9. Solución de problemas comunes (lo que suele fallar)

### 1. En el Paso 1, mi Mac muestra `NO NAME` en lugar de `RPI-RP2` (o el asistente dice `no RPI-RP2 disk appeared within 15 s`)
* Es un comportamiento normal en algunas versiones de macOS con el bootloader del RP2040.
* Comprueba que dentro de `/Volumes/NO NAME` están `INDEX.HTM` e `INFO_UF2.TXT`, copia manualmente `fm1_transporter.uf2` ahí dentro y usa **`skip`** en el Step 1 del `wizard`.
* Si **no** aparece ni `NO NAME` ni `RPI-RP2` al mantener `BOOT` y enchufar: casi seguro estás usando un **cable USB-C solo de carga**. Cambia a un cable USB-C de datos.

### 2. El asistente se queda diciendo `the FM-1 has not answered the USB_KEY yet`
Es el problema más común y **casi siempre es físico** en los 3 cables entre la placa y el FM-1. Prueba esto en orden:
1. **¿Están soldados los pines?** Si los pusiste a presión sin estaño, no hacen contacto estable. Suelda los pines `0`, `1` y `GND` y enchufa los cables en la **Cara B** (puntas largas).
2. **Gira 180º el conector USB-C que entra en el FM-1:** muchos cables *pigtail* económicos solo conectan los pines de datos en una de las dos caras del conector USB-C. Apaga el FM-1, da la vuelta al USB-C del *pigtail*, y vuelve a encenderlo.
3. **Intercambia los cables verde y blanco entre `0` y `1`:** algunos *pigtails* vienen con los colores invertidos de fábrica. Apaga el FM-1, cámbialos (no daña nada) y vuelve a probar.
4. **Comprueba la batería del FM-1:** déjalo 20–30 minutos conectado a un cargador USB normal de 5V (sin la plaquita) antes de reintentar.
5. **Reinicia el envío de señal con `rekey`:** si el FM-1 ya estaba encendido antes de abrir el programa, cierra el asistente con `q`, ejecuta:
   ```bash
   python3 fm1_transporter_recover.py rekey
   ```
   y vuelve a lanzar el `wizard` (con el FM-1 apagado hasta que te lo pida).

### 3. Me salió `UBOOT READY` justo cuando el asistente dio error de tiempo (`Press Enter to try this step again`)
* **¡No desconectes ni toques nada!** Si ves `UBOOT READY: enumerated and answered INQUIRY via the PIO host` justo después de que apareciera el mensaje de reintentar, simplemente **pulsa `Enter`** sin apagar el FM-1: el asistente lo detectará al instante y pasará a la copia de seguridad.

### 4. Copié `fm1_transporter-a632d92-placeholder.uf2` por error
* Ese archivo no contiene el cargador de JieLi y no detectará el FM-1. Repite el Paso 0 (`setup`) y el Paso 1 copiando el archivo **`fm1_transporter.uf2`**.

### 5. Sale `ACK` seguido de `no D+ pull-up within 500 ms` o `Get Descriptor FAILED`
* Indica ruido eléctrico o falso contacto en las líneas `D+` / `D-` / `GND`. Acorta los cables todo lo posible, repasa las soldaduras en `0`, `1` y `GND` y asegúrate con un multímetro de que no hay cortocircuito entre pines adyacentes.

---

## 10. Recomendaciones sobre firmwares (V14, V15, V16 y alternativos)

Una vez que hayas resucitado tu FM-1 en **V15**, quizá te preguntes qué versión de sistema te conviene instalar o si merece la pena pasar a la **V16**. Puedes consultar las comparativas y experiencias de otros usuarios en el hilo oficial del foro: **[forum.m-vave.com/topic/89](https://forum.m-vave.com/topic/89)**.

### Resumen rápido de diferencias

| Firmware | Qué ofrece | Cuándo elegirlo |
| :--- | :--- | :--- |
| **Oficial V15** *(el de este rescate)* | Sintetizador FM estilo DX7 clásico (monotímbrico, hasta 12 voces, secuenciador de 16 pasos) y correcciones de luces/LEDs en el modelo negro. | **Siempre primero para recuperar el aparato.** Es estable, ligero y cabe en la zona segura del *Transporter*. |
| **FM1 Open V14** *(Open Source)* | Versión oficial abierta con 8 pistas (`NORMAL`, `PLAY`, `OFF`), 8 ranuras de *samples* (~19.55 s), librería DX7 de 128 voces, *Tap Tempo*, *Delay* sincronizado y editor web ([Workbench](https://open.m-vave.com/fm1-workbench)). | Si te gusta trastear con el editor web oficial abierto, usar *samples* + pistas independientes o modificar/compilar mejoras. |
| **Oficial V16** | Salto grande de funciones: **8 partes multitímbricas**, **20 voces de polifonía**, secuenciador de **64 pasos**, matriz de arreglos 8×8, efectos globales en estéreo y nuevo mapa MIDI CC (`CC70–93`). | Si quieres exprimir el FM-1 con el software oficial más completo (múltiples sonidos sonando a la vez y secuencias largas). |
| **Comunidad** *(Felucca / ChoralRoot / Melodee)* | Firmwares alternativos creados por la comunidad con flujos de trabajo y funciones propias. | Si buscas funciones concretas de esos proyectos y sabes hacer copias de seguridad antes de cambiar de sistema. |

---

### Qué tener en cuenta con la V16 y si es recomendable instalarla

Antes de dar el salto a la **V16 oficial** (anunciada y comentada en **[forum.m-vave.com/topic/23](https://forum.m-vave.com/topic/23)**), ten muy en cuenta estos puntos:

1. **Nunca la uses para el rescate con el *Transporter*:**
   La V16 oficial es más grande que la V15 (llega hasta `0xA8FFF` en lugar de `0x92FFF`) y trae **su propio gestor de arranque (*bootloader*) más grande**. La herramienta de rescate bloquea V16 en modo `restore` / *Transporter* para evitar dejar el aparato a medias. Primero revive siempre con **V15**, y solo después actualiza si quieres.
2. **Cambiar a V16 modifica el arranque y complica volver atrás:**
   En algunas unidades (especialmente en lotes nuevos como el del logo frontal con chip `0xB36014`), pasar a V16 o a ciertos firmwares hace más difícil volver a V15 desde herramientas web normales: para bajar de V16 a V15 o restaurar V16 directamente desde cero hace falta el modo USB `WL82 UBOOT1.00` (usando `full-restore` en `fm1_unbrick.py`) o la utilidad oficial correspondiente.
3. **Cambios de compatibilidad:**
   * Los proyectos, muestras (*samples*) y ajustes **no son intercambiables** entre firmwares distintos (V15, Open V14, Felucca, V16). Exporta siempre tus copias antes de cambiar.
   * La V16 cambia los controles **MIDI CC** de los efectos (pasa a usar `CC70–93` en vez de `CC0–23`), por lo que editores o plantillas antiguas pueden dejar de coincidir.

#### Entonces, ¿es recomendable instalar V16?
* **SÍ es recomendable** si ya has recuperado el FM-1 en V15, quieres usar el FM-1 como sintetizador multitímbrico de **8 partes y 20 voces** con secuenciador de **64 pasos**, y vas a actualizar siguiendo todas las precauciones (**batería al 100%**, cable directo sin hubs, Mac con `caffeinate -dimsu` y leyendo antes los avisos de **[forum.m-vave.com/topic/23](https://forum.m-vave.com/topic/23)**).
* **NO la instales todavía (quédate en V15 o Open V14)** si acabas de resucitar el equipo y quieres estabilidad inmediata sin volver a tocar el *bootloader*, si usas firmwares alternativos de la comunidad (*Felucca* / *ChoralRoot*), o si dependes de editores web pensados para V14/V15.

---

## 11. Rutas alternativas y referencias

Si después de verificar cables, soldadura y carga tu placa siguiera sin conectar, también existen otras rutas documentadas en el proyecto original:

* **Con otro M-VAVE FM-1 que funcione:** [m-unbricker](https://jvitkauskas.github.io/m-unbricker/) (rescate directo usando un cable USB-C a USB-C entre ambos equipos).
* **Con un M5Stack Cardputer:** [cardputer-synth-rescue](https://github.com/jvitkauskas/cardputer-synth-rescue).

### Agradecimientos y créditos originales

**Muchas gracias a todos los autores y mantenedores de los repositorios originales** (`Quixotic7`, `kurogedelic` / Leo Kuroshita, `kagaimiq`, `jvitkauskas`, `u/acrawf1`, `u/International-Soup24` y la comunidad de `r/MVaveFM1`). Gracias a su trabajo, sus herramientas y sus guías detalladas pude recuperar mi unidad cuando parecía totalmente muerta. Este repositorio es simplemente una traducción y adaptación práctica en español de su increíble trabajo:

* **[Quixotic7/MvaveFM1Unbricker](https://github.com/Quixotic7/MvaveFM1Unbricker)** y su guía original **[TRANSPORTER-GUIDE.md](https://github.com/Quixotic7/MvaveFM1Unbricker/blob/main/TRANSPORTER-GUIDE.md)** (scripts `fm1_transporter_recover.py` y `fm1_unbrick.py`).
* **[kurogedelic/FM-1-transporter](https://github.com/kurogedelic/FM-1-transporter)** (Leo Kuroshita / Hügelton Instruments) — firmware *FM-1 Transporter* para RP2040.
* **[kagaimiq/jl-uboot-tool](https://github.com/kagaimiq/jl-uboot-tool)** — cargador USB `wl82loader.bin` para chips JieLi WL82 / AC791N.
* **[Quixotic7/FM1Backups](https://github.com/Quixotic7/FM1Backups)** — copias de seguridad oficiales de referencia (V15, V16).
* **[Guía ilustrada en inglés de MvaveFM1Unbricker](https://quixotic7.github.io/MvaveFM1Unbricker/)**.
* **[Foro M-VAVE: Comparativa / recomendaciones de firmwares (topic/89)](https://forum.m-vave.com/topic/89)**.
* **[Foro M-VAVE: Información y notas sobre V16 (topic/23)](https://forum.m-vave.com/topic/23)**.
