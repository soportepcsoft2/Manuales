# Manual básico de DiskPart

DiskPart es la herramienta de línea de comandos de Windows para administrar discos, particiones y volúmenes. Es más potente que el administrador de discos gráfico, pero **no pide confirmación** en muchas operaciones, así que conviene ir con cuidado.

---

## 1. Cómo abrir DiskPart

1. Abre **CMD** o **PowerShell** como administrador.
2. Escribe:

```
diskpart
```

El prompt cambiará a `DISKPART>`. Para salir, escribe `exit`.

> **Desde el instalador de Windows:** en la pantalla de instalación presiona `Shift + F10` para abrir una consola y ejecuta `diskpart`. Es la forma de trabajar con el disco donde está instalado el Windows actual.

---

## 2. Regla de oro: listar, seleccionar, actuar

DiskPart funciona siempre con **objeto seleccionado**. Los comandos se aplican al disco, partición o volumen que tengas seleccionado en ese momento.

1. **Lista** los objetos (`list disk`).
2. **Selecciona** uno (`select disk 1`).
3. **Ejecuta** el comando (`clean`, `create partition primary`, etc.).

Un asterisco (`*`) en la lista indica cuál está seleccionado.

> **Antes de cualquier comando destructivo, verifica el número del disco** con `list disk` y compara el tamaño con el que esperas.

---

## 3. Comandos de listado

| Comando | Qué hace |
|---|---|
| `list disk` | Muestra todos los discos físicos con número, tamaño y estilo de partición (GPT) |
| `list partition` | Muestra las particiones del disco seleccionado |
| `list volume` | Muestra todos los volúmenes con letra, sistema de archivos y tamaño |
| `detail disk` | Detalles del disco seleccionado (modelo, volúmenes que contiene) |
| `detail partition` | Detalles de la partición seleccionada |
| `detail volume` | Detalles del volumen seleccionado |

En `list disk`, la columna **Gpt** con un `*` indica que el disco usa GPT; si está vacía, usa MBR.

---

## 4. Comandos de selección

| Comando | Qué hace |
|---|---|
| `select disk N` | Selecciona el disco número N |
| `select partition N` | Selecciona la partición número N del disco seleccionado |
| `select volume N` | Selecciona el volumen número N (también se puede usar la letra: `select volume D`) |

---

## 5. Limpiar un disco

| Comando | Qué hace |
|---|---|
| `clean` | Borra la tabla de particiones del disco seleccionado. **Elimina todo el contenido accesible** del disco |
| `clean all` | Igual que `clean`, pero además escribe ceros en todo el disco (borrado seguro; tarda mucho) |

```
list disk
select disk 1
clean
```

---

## 6. Convertir el estilo de partición

Solo funciona en discos **vacíos** (después de `clean`).

| Comando | Qué hace |
|---|---|
| `convert gpt` | Convierte a GPT (para equipos con UEFI y discos de más de 2 TB) |
| `convert mbr` | Convierte a MBR (para equipos antiguos con BIOS legacy) |

---

## 7. Crear particiones

| Comando | Qué hace |
|---|---|
| `create partition primary` | Crea una partición primaria usando todo el espacio libre |
| `create partition primary size=N` | Crea una primaria de N megabytes (ej. `size=102400` son 100 GB) |
| `create partition extended` | Crea una partición extendida (solo MBR) |
| `create partition logical` | Crea una unidad lógica dentro de la extendida (solo MBR) |
| `create partition efi` | Crea una partición EFI (solo GPT) |
| `create partition msr` | Crea una partición reservada de Microsoft (solo GPT) |

> El tamaño en `size=` siempre se expresa en **MB**.

---

## 8. Formatear

```
format fs=ntfs quick
```

| Parámetro | Significado |
|---|---|
| `fs=ntfs` | Sistema de archivos NTFS (el habitual en Windows) |
| `fs=fat32` | FAT32 (compatible con todo, pero archivos de máximo 4 GB y particiones de hasta 32 GB desde Windows) |
| `fs=exfat` | exFAT (bueno para memorias USB y discos externos grandes) |
| `quick` | Formato rápido. Sin este parámetro hace formato completo y tarda mucho más |
| `label="Datos"` | Asigna un nombre al volumen |

Ejemplo completo: `format fs=ntfs quick label="Datos"`

---

## 9. Asignar y quitar letras de unidad

| Comando | Qué hace |
|---|---|
| `assign` | Asigna la siguiente letra libre al volumen/partición seleccionado |
| `assign letter=E` | Asigna una letra específica |
| `remove letter=E` | Quita la letra (el volumen queda oculto, pero los datos siguen ahí) |

---

## 10. Eliminar particiones y volúmenes

| Comando | Qué hace |
|---|---|
| `delete partition` | Elimina la partición seleccionada |
| `delete partition override` | Elimina la partición aunque sea de **sistema, de arranque (EFI) o de recuperación** |
| `delete volume` | Elimina el volumen seleccionado |

> `override` es una protección: DiskPart se niega a borrar particiones de sistema sin él.
>
> Si quieres que un script no se detenga ante un error, existe el parámetro `noerr`, y va **después**: `delete partition override noerr`. Escribirlos pegados como un solo parámetro (`noerr override`) da el error *"El parámetro no es correcto"*.

---

## 11. Extender y reducir

| Comando | Qué hace |
|---|---|
| `extend` | Extiende el volumen seleccionado usando el espacio libre contiguo |
| `extend size=N` | Lo extiende N megabytes |
| `shrink desired=N` | Reduce el volumen N megabytes (libera espacio al final) |
| `shrink querymax` | Muestra cuánto se puede reducir como máximo |

> Para `extend`, el espacio libre debe estar **justo a continuación** de la partición. Solo funciona en NTFS y en particiones sin formato.

---

## 12. Atributos y otras utilidades

| Comando | Qué hace |
|---|---|
| `active` | Marca la partición como activa (para arrancar en MBR) |
| `attributes disk` | Muestra los atributos del disco (solo lectura, etc.) |
| `attributes disk clear readonly` | Quita el atributo de solo lectura del disco |
| `attributes volume clear readonly` | Quita el solo lectura del volumen |
| `online disk` | Pone en línea un disco que aparece como "Sin conexión" |
| `offline disk` | Pone el disco sin conexión |
| `rescan` | Vuelve a detectar discos y volúmenes |
| `help` | Lista todos los comandos. `help <comando>` da detalle de uno |
| `exit` | Sale de DiskPart |

---

## 13. Recetas completas

### Dejar un disco limpio y listo para usar (GPT)

```
list disk
select disk 1
clean
convert gpt
create partition primary
format fs=ntfs quick label="Datos"
assign
exit
```

### Formatear una memoria USB que no deja formatear

```
list disk
select disk 2
clean
create partition primary
format fs=fat32 quick
assign
exit
```

### Quitar el solo lectura de un disco

```
list disk
select disk 1
attributes disk clear readonly
exit
```

### Eliminar una partición específica

```
list disk
select disk 1
list partition
select partition 2
delete partition
exit
```

### Reactivar un disco "Sin conexión"

```
list disk
select disk 1
online disk
exit
```

---

## 14. Ejecutar comandos desde un script

Puedes guardar los comandos en un archivo de texto (por ejemplo `script.txt`) y ejecutarlo con:

```
diskpart /s script.txt
```

---

## 15. Precauciones

- **Verifica siempre el número de disco** con `list disk` justo antes de usar `clean`, `delete` o `format`. Los números pueden cambiar al conectar o desconectar dispositivos.
- `clean` y `format` **no piden confirmación**.
- No ejecutes `clean` sobre el disco donde está corriendo tu Windows actual.
- Si dudas del disco, revisa también `detail disk` y `list volume` para confirmar qué contiene.
- Haz copia de seguridad de lo importante antes de tocar particiones.
