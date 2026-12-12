# Manual de Procedimiento y Referencia Técnica
**Certificación Física y Pruebas de Rendimiento de Transceptores Ópticos 10GBASE-LR (SFP+) en Windows Server**

| Atributo | Detalle |
| :--- | :--- |
| **Módulos Evaluados** | Fortinet FN-TRAN-SFP+LR (10 Gbps, 1310 nm, SMF, LC Dúplex, 10 km) |
| **Tarjeta de Prueba** | Broadcom BCM957414A4142CC (Dual-Port SFP28/SFP+) |
| **Sistema Operativo** | Windows Server (PowerShell como Administrador) |
| **Herramientas** | `iPerf3` (Win64) + Cmdlets nativos de red |

---

## 1. Requisitos Previos y Reglas de Compatibilidad

Antes de iniciar cualquier prueba de laboratorio, verifique los siguientes criterios físicos y de compatibilidad para evitar falsos negativos:

* **Velocidad del puerto anfitrión:** Un módulo **SFP+ (10 Gbps)** requiere un puerto físico SFP+ (10G) o SFP28 (25G/10G). No funciona en puertos SFP de 1 Gbps (como el switch Aruba J9772A), ya que la interfaz física de 1G no soporta el reloj de 10G.
* **Bloqueos por fabricante (Vendor Lock):** Switches como HPE/Aruba o Cisco pueden bloquear transceptores de otras marcas (Fortinet). Tarjetas Broadcom Retail (`SUBSYS_14E4`) permiten probar módulos sin restricción de fabricante.
* **Tipo de fibra y polaridad (TX/RX):** Para módulos **10GBASE-LR (1310 nm)** utilice siempre **fibra monomodo (SMF, cubierta amarilla)** con conectores LC dúplex cruzados (el puerto de transmisión **TX** de un módulo debe ir al de recepción **RX** del otro).
* **Seguridad ocular:** Nunca mire directamente dentro del conector óptico ni del extremo de la fibra mientras el equipo esté encendido; la radiación láser de 1310 nm es invisible y puede causar daño ocular.

---

## 2. Procedimiento Paso a Paso y Explicación de Comandos

### Paso 1: Verificar enlace físico y velocidad negociada
Inserte los dos transceptores en los puertos 1 y 2 de la tarjeta Broadcom, conecte el *patch cord* de fibra monomodo entre ambos y abra **PowerShell como Administrador**:

```powershell
Get-NetAdapter -Name "Slot1 4 Puerto *" | Select-Object Name, InterfaceDescription, Status, LinkSpeed
```

> **¿Para qué sirve este comando?**  
> Consulta el estado operativo de la capa física (Capa 1). Confirma que el sistema operativo reconoce los módulos ópticos, que el láser de ambos extremos está sincronizado (`Status: Up`) y que negociaron correctamente a `LinkSpeed: 10 Gbps`.

---

### Paso 2: Identificar si la tarjeta es Retail o OEM (Opcional)
Si necesita verificar el fabricante del firmware de la tarjeta de red instalada:

```powershell
Get-PnpDevice -PresentOnly | Where-Object { $_.FriendlyName -like "*Broadcom*" } | Select-Object FriendlyName, InstanceId
```

> **¿Para qué sirve este comando?**  
> Muestra el identificador PCI (`SUBSYS_XXXXXXXX`). Los últimos 4 dígitos indican el fabricante real: `14E4` = Broadcom Retail (genérica), `1028` = Dell, `1590` o `103C` = HPE.

---

### Paso 3: Descargar y descomprimir iPerf3 desde PowerShell
Descargue la herramienta oficial de medición de ancho de banda directamente en `C:\iperf3`:

```powershell
New-Item -ItemType Directory -Force -Path C:\iperf3 | Out-Null
$release = Invoke-RestMethod -Uri "https://api.github.com/repos/ar51an/iperf3-win-builds/releases/latest"
$asset = $release.assets | Where-Object { $_.name -like "*win64.zip" } | Select-Object -First 1
Invoke-WebRequest -Uri $asset.browser_download_url -OutFile "C:\iperf3\iperf3.zip"
Expand-Archive -Path "C:\iperf3\iperf3.zip" -DestinationPath "C:\iperf3" -Force
```

> **¿Para qué sirve este bloque?**  
> Crea la carpeta de trabajo, consulta la última versión estable de `iperf3` para Windows 64-bit, descarga el paquete comprimido y lo extrae listo para ejecutarse sin instalación.

---

### Paso 4: Asignar direcciones IP temporales en la misma subred
Configure una dirección IP estática en cada puerto para permitir la comunicación punto a punto:

```powershell
New-NetIPAddress -InterfaceAlias "Slot1 4 Puerto 1" -IPAddress 10.10.10.1 -PrefixLength 24
New-NetIPAddress -InterfaceAlias "Slot1 4 Puerto 2" -IPAddress 10.10.10.2 -PrefixLength 24
```

> **¿Para qué sirve este comando?**  
> Asigna direcciones IPv4 en la red `10.10.10.0/24` a ambas interfaces físicas sin puerta de enlace, permitiendo que el Puerto 1 (`.1`) y el Puerto 2 (`.2`) se comuniquen directamente.

---

### Paso 5: Ejecutar la prueba de estrés de tráfico a 10 Gbps
Abra **dos ventanas de PowerShell como Administrador**, ubíquese en la carpeta de iPerf3 (`cd C:\iperf3\iperf*`) y ejecute:

```powershell
# En Ventana 1 (Modo Servidor - escucha en Puerto 2):
.\iperf3.exe -s -B 10.10.10.2

# En Ventana 2 (Modo Cliente - transmite desde Puerto 1 hacia Puerto 2):
.\iperf3.exe -c 10.10.10.2 -B 10.10.10.1 -P 4 -t 30
```

> **¿Para qué sirve cada parámetro?**  
> * `-s` / `-c`: Define el rol de Servidor (receptor) y Cliente (emisor).  
> * `-B <IP>`: Fuerza a iPerf3 a vincularse exclusivamente a la tarjeta física indicada.  
> * `-P 4`: Abre 4 flujos TCP paralelos simultáneos para saturar completamente el enlace de 10 Gbps.  
> * `-t 30`: Ejecuta la prueba de esfuerzo continuo durante 30 segundos.

---

### Paso 6: Auditar contadores de hardware y descartar tráfico interno
Inmediatamente después de terminar iPerf3, verifique los contadores físicos de las tarjetas:

```powershell
Get-NetAdapterStatistics -Name "Slot1 4 Puerto *" | Select-Object Name, SentBytes, ReceivedBytes, ReceivedPacketErrors, OutboundPacketErrors
```

> **¿Para qué sirve este comando?**  
> Es la prueba definitiva de integridad física. Confirma que los ~36.9 GB realmente salieron por el láser del Puerto 1 (`SentBytes`) y entraron por el fotodiodo del Puerto 2 (`ReceivedBytes`), y valida que existan **0 errores** (`ReceivedPacketErrors: 0`) en la fibra óptica.

---

### Paso 7: Limpieza de configuración al finalizar
Elimine las direcciones IP temporales para dejar el servidor en su estado original:

```powershell
Remove-NetIPAddress -IPAddress 10.10.10.1 -Confirm:$false
Remove-NetIPAddress -IPAddress 10.10.10.2 -Confirm:$false
```

> **¿Para qué sirve este comando?**  
> Borra las direcciones IPv4 asignadas durante la prueba sin pedir confirmación interactiva, evitando conflictos de red futuros.

---

## 3. Interpretación de Resultados y Valores de Referencia

Utilice esta tabla para evaluar si futuros transceptores pasan o fallan la certificación:

| Indicador | Valor Esperado (10G) | Significado Técnico |
| :--- | :--- | :--- |
| **LinkSpeed** | `10 Gbps` (`Up`) | Sincronización física correcta entre ambos módulos SFP+ y la tarjeta. |
| **Bitrate [SUM]** | **9.40 – 9.50 Gbits/sec** | Máximo teórico útil sobre TCP/IP (94.9 % de eficiencia tras descontar cabeceras Ethernet, IP y TCP de tramas de 1500 bytes). |
| **Flujos individuales (-P 4)** | ~2.37 Gbits/sec c/u | Reparto equitativo del ancho de banda total entre los 4 hilos paralelos. |
| **SentBytes / ReceivedBytes** | Incremento ~36.9 GB (en 30s) | Demuestra que los datos viajaron por la fibra óptica real y no por memoria RAM interna del sistema operativo. |
| **PacketErrors (RX / TX)** | **0** | Señal óptica limpia sin atenuación excesiva, suciedad en férulas ni fallos de láser. |

> **Nota sobre diagnóstico óptico avanzado (dBm y temperatura) con Broadcom `niccli`:**  
> En tarjetas Broadcom NetXtreme-E con firmware saludable, el comando `.\niccli_x64.exe -i 1 cable -m --show` lee directamente el número de serie y la potencia óptica (TX/RX en dBm) del transceptor. Si la tarjeta reporta `Device Health: Bad (Flash/Recover card)`, el microcontrolador bloquea la lectura I2C, pero las pruebas de tráfico con `iPerf3` y `Get-NetAdapterStatistics` siguen siendo 100 % válidas para certificar los módulos.
