# Manual: Dual boot con GRUB — openSUSE Leap 16 + Windows Server

Guía paso a paso, con la teoría de cada parte, para configurar un arranque dual con **GRUB2**, dejar **Windows como opción predeterminada** y como **primera entrada del menú**.

> Los comandos de este manual asumen arranque **UEFI** con disco **GPT** (lo normal en servidores y equipos actuales) y se ejecutan como `root` o con `sudo`.

---

## Índice

1. [Conceptos previos](#1-conceptos-previos)
2. [Preparar Windows](#2-preparar-windows)
3. [Instalar openSUSE Leap 16](#3-instalar-opensuse-leap-16)
4. [Cómo funciona la configuración de GRUB](#4-cómo-funciona-la-configuración-de-grub)
5. [Detectar Windows con os-prober](#5-detectar-windows-con-os-prober)
6. [Hacer que el menú se muestre](#6-hacer-que-el-menú-se-muestre)
7. [Poner Windows como entrada predeterminada](#7-poner-windows-como-entrada-predeterminada)
8. [Crear una entrada personalizada (nombre fijo)](#8-crear-una-entrada-personalizada-nombre-fijo)
9. [Poner Windows como primera opción del menú](#9-poner-windows-como-primera-opción-del-menú)
10. [Verificación final](#10-verificación-final)
11. [Solución de problemas](#11-solución-de-problemas)
12. [Referencia rápida](#12-referencia-rápida)

---

## 1. Conceptos previos

| Término | Qué es |
|---|---|
| **UEFI** | Firmware moderno que reemplaza a la BIOS clásica. Arranca programas `.efi` guardados en una partición especial. |
| **GPT** | Tabla de particiones moderna, requerida por UEFI para arrancar. |
| **ESP / partición EFI** | Partición pequeña (≈100–500 MB) formateada en **FAT32** donde viven los gestores de arranque. Windows y Linux **comparten** esta partición. |
| **GRUB2** | Gestor de arranque de Linux. Muestra el menú y lanza el sistema elegido. |
| **Windows Boot Manager** | Gestor de arranque de Windows, archivo `bootmgfw.efi` dentro de la ESP. |
| **os-prober** | Herramienta que busca otros sistemas operativos instalados para añadirlos al menú de GRUB. |
| **Chainloading** | Técnica por la que GRUB no arranca el sistema directamente, sino que **cede el control** a otro gestor de arranque (el de Windows). |

**Idea central:** GRUB es el primer programa que arranca; muestra un menú, y si eliges Windows, le entrega el control al gestor de Windows mediante *chainloading*.

---

## 2. Preparar Windows

**Recomendación:** instala **Windows primero** y Linux después. GRUB, al instalarse, detecta Windows; al revés, Windows suele sobrescribir el arranque y hay que repararlo.

### Pasos

1. **Deja espacio libre para Linux.** Desde *Administración de discos*, reduce el volumen C: y deja el espacio **sin asignar** (no crees una partición nueva).
2. **Desactiva el inicio rápido y la hibernación.** En una consola de administrador:

   ```cmd
   powercfg /h off
   ```

   *Por qué:* con inicio rápido, Windows no se apaga del todo y deja su sistema de archivos en estado "sucio"; si Linux toca esas particiones, puede haber corrupción.
3. **BitLocker:** si está activo, suspéndelo o desactívalo antes de modificar particiones o el arranque.

---

## 3. Instalar openSUSE Leap 16

1. Arranca el instalador (**Agama**) en el **mismo modo** que Windows (UEFI, no Legacy). Mezclar modos impide que ambos sistemas convivan.
2. En la sección de almacenamiento, usa el **espacio libre**. **No formatees** las particiones de Windows.
3. Utiliza la **partición EFI existente** (la que creó Windows) montada en `/boot/efi`, **sin formatearla**.
   *Por qué:* si la formateas, borras el gestor de arranque de Windows.
4. Gestor de arranque: **GRUB2**.
5. Termina la instalación y reinicia.

---

## 4. Cómo funciona la configuración de GRUB

Antes de modificar nada, conviene entender las tres piezas:

### 4.1 `/etc/default/grub`

Archivo de **variables generales**: entrada por defecto, tiempo de espera, parámetros del kernel, etc.

### 4.2 `/etc/grub.d/`

Carpeta de **scripts** que generan las entradas del menú. Se ejecutan **en orden numérico**, por lo que el número del nombre define el orden en pantalla.

| Script | Función |
|---|---|
| `00_header` | Configuración inicial (timeout, tema, variables base) |
| `10_linux` | Entradas de openSUSE y "Advanced options" |
| `30_os-prober` | Detecta otros sistemas (Windows) |
| `30_uefi-firmware` | "UEFI Firmware Settings" |
| `40_custom` | Archivo vacío para tus propias entradas |
| `41_snapshots-btrfs` | Arranque desde snapshots de solo lectura |

> Los nombres exactos pueden variar según la versión. Para verlos: `ls -l /etc/grub.d/`

**Reglas:**

- Los scripts deben ser **ejecutables** (`chmod +x`); si no, GRUB los ignora.
- Son scripts de shell: lo que imprimen termina en `grub.cfg`.

### 4.3 `/boot/grub2/grub.cfg`

Es el **archivo final** que GRUB lee al arrancar. **No se edita a mano:** se genera automáticamente y se sobrescribe en cada regeneración o actualización de kernel.

### 4.4 `grub2-mkconfig`

```bash
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

Es el comando que **construye `grub.cfg`**:

1. Lee `/etc/default/grub`.
2. Ejecuta en orden los scripts de `/etc/grub.d/`.
3. Detecta kernels en `/boot` y, si os-prober está activo, otros sistemas.
4. Escribe el resultado en `/boot/grub2/grub.cfg`.

| Parte | Significado |
|---|---|
| `sudo` | Permisos de administrador (escribe en `/boot`). |
| `grub2-mkconfig` | El generador (en otras distros: `grub-mkconfig`). |
| `-o` | *Output*: archivo de salida. Sin esta opción solo imprime en pantalla. |

**Regla de oro:** cada vez que cambies `/etc/default/grub` o algo en `/etc/grub.d/`, **ejecuta este comando**. Si no, el cambio no se aplica. Es seguro ejecutarlo varias veces.

```
/etc/default/grub  ─┐
                    ├─►  grub2-mkconfig  ─►  /boot/grub2/grub.cfg  ─►  GRUB lo lee al arrancar
/etc/grub.d/*      ─┘
```

---

## 5. Detectar Windows con os-prober

Las versiones recientes de GRUB **desactivan os-prober por defecto**, por lo que Windows puede no aparecer en el menú.

### Pasos

1. Instala la herramienta:

   ```bash
   sudo zypper install os-prober
   ```

2. Edita `/etc/default/grub`:

   ```bash
   sudo vim /etc/default/grub
   ```

   Agrega o cambia:

   ```
   GRUB_DISABLE_OS_PROBER=false
   ```

3. Regenera la configuración:

   ```bash
   sudo grub2-mkconfig -o /boot/grub2/grub.cfg
   ```

4. Comprueba que aparezca una línea como:

   ```
   Found Windows Boot Manager on /dev/sda2@/efi/Microsoft/Boot/bootmgfw.efi
   ```

### Mensajes que verás (son normales)

| Mensaje | Significado |
|---|---|
| `os-prober will be executed to detect other bootable partitions` | Solo informa que se buscarán otros sistemas. |
| `DM multipath kernel driver not loaded` | Aviso de las herramientas de detección; solo importa con almacenamiento multipath (SAN). Se puede ignorar. |
| `Adding boot menu entry for UEFI Firmware Settings` | Añade al menú un acceso a la configuración UEFI. |
| `Warning: ... GRUB_HIDDEN_TIMEOUT ... no longer supported` | Variable obsoleta en tu archivo (ver sección 6). |

---

## 6. Hacer que el menú se muestre

### Teoría

- **`GRUB_TIMEOUT`**: segundos que GRUB espera mostrando el menú antes de arrancar la entrada predeterminada.
  - `10` → espera 10 s.
  - `0` → arranca de inmediato, sin menú.
  - `-1` → espera indefinidamente.
- **`GRUB_TIMEOUT_STYLE`**: controla si el menú se ve.
  - `menu` → siempre visible.
  - `countdown` → oculto, pero con cuenta regresiva.
  - `hidden` → oculto; con una tecla aparece.
- **`GRUB_HIDDEN_TIMEOUT`** y **`GRUB_HIDDEN_TIMEOUT_QUIET`**: variables **obsoletas** del sistema antiguo para ocultar el menú. Ya no se soportan y pueden hacer que el menú no aparezca.

### Pasos

1. Abre `/etc/default/grub`.
2. **Comenta o borra** las variables obsoletas:

   ```
   #GRUB_HIDDEN_TIMEOUT=10
   #GRUB_HIDDEN_TIMEOUT_QUIET=true
   ```

3. Deja estas líneas:

   ```
   GRUB_TIMEOUT_STYLE=menu
   GRUB_TIMEOUT=10
   ```

4. Regenera:

   ```bash
   sudo grub2-mkconfig -o /boot/grub2/grub.cfg
   ```

> **Truco de emergencia:** si el menú no aparece, pulsa **Esc** repetidamente al arrancar (justo después del logo del fabricante) para forzarlo.

---

## 7. Poner Windows como entrada predeterminada

### 7.1 Ver el nombre exacto de las entradas

```bash
grep -E "^menuentry|^submenu" /boot/grub2/grub.cfg
```

**Qué hace el comando:**

- `grep -E` → busca texto con expresiones regulares extendidas.
- `^` → significa **"al inicio de la línea"** (el símbolo `$` sería "al final").
- `|` → significa **"o"**.
- Resultado: solo las líneas que **empiezan** con `menuentry` o `submenu`, es decir, las entradas reales del menú, sin ruido de comentarios o funciones internas.

Ejemplo de salida:

```
menuentry 'openSUSE Leap 16.0' --class opensuse ...
submenu 'Advanced options for openSUSE Leap 16.0' ...
menuentry 'Windows Boot Manager (on /dev/sda2)' --class windows ...
```

### 7.2 Configurar `GRUB_DEFAULT`

En `/etc/default/grub`, usa el **nombre exacto** (mayúsculas, espacios y paréntesis incluidos):

```
GRUB_DEFAULT="Windows Boot Manager (on /dev/sda2)"
```

> **Ventaja del nombre sobre el número:** el orden puede cambiar al actualizar el kernel; el nombre no.
> **Atención:** el disco puede ser `sda1`, `sda2`, etc. Copia lo que realmente muestra el `grep`.

### 7.3 Alternativa: recordar la última opción elegida

```
GRUB_DEFAULT=saved
GRUB_SAVEDEFAULT=true
```

### 7.4 Aplicar

```bash
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

> Si el nombre de `GRUB_DEFAULT` **no coincide** con ninguna entrada, GRUB arranca la **primera** (openSUSE). Ese es el síntoma típico de un nombre mal escrito.

---

## 8. Crear una entrada personalizada (nombre fijo)

Con os-prober, el nombre es automático (`Windows Boot Manager (on /dev/sda2)`) y no se puede cambiar de forma estable. Para ponerle el nombre que quieras, se crea una entrada propia.

> No edites `grub.cfg` directamente: los cambios se pierden al regenerarlo.

### 8.1 Obtener el UUID de la partición EFI

```bash
lsblk -f
```

Busca la partición `vfat` montada en `/boot/efi` y copia su UUID (formato `XXXX-XXXX`, por ejemplo `7691-760A`).

### 8.2 Agregar la entrada

```bash
sudo vim /etc/grub.d/40_custom
```

Añade **al final**, sin tocar las líneas existentes:

```
menuentry "Windows Server 2016" {
    insmod part_gpt
    insmod fat
    insmod chain
    search --no-floppy --fs-uuid --set=root 7691-760A
    chainloader /EFI/Microsoft/Boot/bootmgfw.efi
}
```

> Cambia `7691-760A` por **tu** UUID, y el nombre entre comillas por el de tu versión real de Windows (2016, 2019, etc.).

### 8.3 Explicación línea por línea

| Línea | Qué hace |
|---|---|
| `menuentry "..." { ... }` | Define una opción del menú. El texto entre comillas es lo que se ve en pantalla; lo que está entre llaves se ejecuta al elegirla. |
| `insmod part_gpt` | Carga el módulo para leer tablas de particiones **GPT**. |
| `insmod fat` | Carga el módulo para leer **FAT32**, el formato de la partición EFI. |
| `insmod chain` | Carga la función de **chainloading** (ceder el control a otro gestor). |
| `search --no-floppy --fs-uuid --set=root UUID` | Localiza la partición por su UUID y la guarda como `root`. `--no-floppy` evita buscar en disqueteras; `--fs-uuid` busca por UUID del sistema de archivos. El UUID es más fiable que `/dev/sda2`, que puede cambiar. |
| `chainloader /EFI/Microsoft/Boot/bootmgfw.efi` | Carga el **Windows Boot Manager** y le entrega el control. La ruta es relativa a la partición `root` encontrada antes. |

**Flujo completo:** eliges la entrada → GRUB carga los módulos → localiza la ESP por UUID → lanza `bootmgfw.efi` → Windows arranca por su cuenta.

### 8.4 Evitar entradas duplicadas

Si os-prober sigue activo, Windows aparecerá dos veces. Desactívalo en `/etc/default/grub`:

```
GRUB_DISABLE_OS_PROBER=true
```

> Con os-prober desactivado, GRUB **ya no detecta otros sistemas automáticamente**: solo verás las entradas que tú crees a mano.

### 8.5 Usarla como predeterminada

```
GRUB_DEFAULT="Windows Server 2016"
```

Y regenera:

```bash
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

---

## 9. Poner Windows como primera opción del menú

### Teoría

El orden del menú lo define el **número de los scripts** de `/etc/grub.d/`. `40_custom` va después de `10_linux` y `30_uefi-firmware`, por eso Windows queda en el cuarto lugar. Para que salga primero, su script debe tener un número **menor que 10**.

### Pasos

1. Copia el archivo con un número menor y hazlo ejecutable:

   ```bash
   sudo cp /etc/grub.d/40_custom /etc/grub.d/09_windows
   sudo chmod +x /etc/grub.d/09_windows
   ```

2. Borra el bloque `menuentry "..." { ... }` de **`40_custom`**, para que no salga duplicado. Deja solo las líneas iniciales (`#!/bin/sh`, `exec tail -n +3 $0` y los comentarios):

   ```bash
   sudo vim /etc/grub.d/40_custom
   ```

3. Regenera:

   ```bash
   sudo grub2-mkconfig -o /boot/grub2/grub.cfg
   ```

> Se usa `cp` en lugar de `mv` a propósito: `40_custom` pertenece al paquete de GRUB y una actualización podría recrearlo, duplicando la entrada.

> La línea `exec tail -n +3 $0` significa: "imprime tal cual todo lo que está debajo de la línea 3 de este mismo archivo". Así `40_custom` / `09_windows` pasan tu `menuentry` directamente a `grub.cfg`.

---

## 10. Verificación final

1. Revisa el orden y los nombres:

   ```bash
   grep -E "^menuentry|^submenu" /boot/grub2/grub.cfg
   ```

   Windows debe aparecer **primero**, y su nombre debe coincidir **exactamente** con `GRUB_DEFAULT`.

2. Revisa las variables clave:

   ```bash
   grep -E "^GRUB_(DEFAULT|TIMEOUT|TIMEOUT_STYLE|DISABLE_OS_PROBER)" /etc/default/grub
   ```

   Resultado esperado:

   ```
   GRUB_DEFAULT="Windows Server 2016"
   GRUB_TIMEOUT_STYLE=menu
   GRUB_TIMEOUT=10
   GRUB_DISABLE_OS_PROBER=true
   ```

3. Reinicia: deberías ver el menú con **Windows primero y preseleccionado**, y arrancándolo tras 10 segundos si no tocas nada.

---

## 11. Solución de problemas

| Síntoma | Causa probable | Solución |
|---|---|---|
| El menú no aparece y carga SUSE directo | `GRUB_HIDDEN_TIMEOUT` obsoleto, `GRUB_TIMEOUT=0`, o falta `GRUB_TIMEOUT_STYLE=menu` | Sección 6. Usa **Esc** al arrancar para forzar el menú. |
| Arranca SUSE aunque configuraste Windows por defecto | El nombre de `GRUB_DEFAULT` no coincide con ninguna entrada | Copia el nombre exacto con el `grep` de la sección 7.1. |
| Windows no aparece en el menú | os-prober desactivado o no instalado | Sección 5. |
| Windows aparece dos veces | os-prober activo + entrada personalizada | `GRUB_DISABLE_OS_PROBER=true` (sección 8.4) o quitar la entrada duplicada. |
| Un script de `/etc/grub.d/` no tiene efecto | Falta permiso de ejecución | `sudo chmod +x /etc/grub.d/NOMBRE` |
| Windows sobrescribió GRUB (tras instalar/reparar Windows) | Windows reemplaza la entrada de arranque UEFI | Arranca en modo rescate de Leap, monta el sistema y ejecuta `grub2-install` + `grub2-mkconfig`. Revisa el orden con `efibootmgr`. |
| La hora está desfasada entre sistemas | Linux usa hora UTC en el reloj de hardware; Windows usa hora local | `sudo timedatectl set-local-rtc 1` |
| La entrada dice "Windows Server 2019" pero el sistema es 2016 (o viceversa) | El texto del `menuentry` es solo una etiqueta | Cámbialo en `/etc/grub.d/09_windows`, actualiza `GRUB_DEFAULT` y regenera. |

### Alternativa: cambiar el orden desde el firmware UEFI

```bash
sudo efibootmgr                  # lista las entradas Boot####
sudo efibootmgr -o 0001,0000     # define el orden (usa tus números)
```

Así Windows arranca directo sin pasar por el menú de GRUB.

---

## 12. Referencia rápida

| Archivo / comando | Para qué sirve |
|---|---|
| `/etc/default/grub` | Variables generales de GRUB |
| `/etc/grub.d/` | Scripts que generan las entradas del menú |
| `/etc/grub.d/09_windows` | Entrada personalizada de Windows (primera del menú) |
| `/boot/grub2/grub.cfg` | Archivo final que lee GRUB (**no editar a mano**) |
| `grub2-mkconfig -o /boot/grub2/grub.cfg` | Regenera la configuración (ejecutar tras **cualquier** cambio) |
| `grep -E "^menuentry\|^submenu" /boot/grub2/grub.cfg` | Lista las entradas del menú y sus nombres exactos |
| `lsblk -f` | Muestra particiones, sistemas de archivos y UUID |
| `efibootmgr` | Consulta/modifica el orden de arranque UEFI |
| `chmod +x /etc/grub.d/ARCHIVO` | Hace ejecutable un script de GRUB |

### Configuración final de ejemplo

**`/etc/default/grub`** (fragmento):

```
GRUB_DEFAULT="Windows Server 2016"
GRUB_TIMEOUT_STYLE=menu
GRUB_TIMEOUT=10
GRUB_DISABLE_OS_PROBER=true
```

**`/etc/grub.d/09_windows`** (después de las líneas iniciales):

```
menuentry "Windows Server 2016" {
    insmod part_gpt
    insmod fat
    insmod chain
    search --no-floppy --fs-uuid --set=root 7691-760A
    chainloader /EFI/Microsoft/Boot/bootmgfw.efi
}
```

**Aplicar:**

```bash
sudo chmod +x /etc/grub.d/09_windows
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```
