# Módulo 01 — Windows y diagnóstico de PC

**Entorno:** notebook HP 14 con Windows 11 Home, Intel Core i3-1005G1, 4 GB de RAM y SSD de 119 GB. Es un equipo en uso, así que solo hago cambios reversibles.

**Herramientas:** Administrador de tareas, Visor de eventos, Administración de discos, Administrador de dispositivos, Servicios, msconfig.

## Casos resueltos

### Caso 1 — "La compu anda lenta"

Reclamo típico de help desk, practicado sobre un equipo real.

- **Problema:** notebook con la memoria casi llena, con pocos programas abiertos.
- **Diagnóstico:** en el Administrador de tareas, la memoria estaba al 92 % (3,4 de 3,7 GB) y la CPU y el disco tenían poca carga. Chrome era la aplicación que más memoria usaba (461,5 MB). En "Aplicaciones de arranque", Chrome se iniciaba con Windows con impacto alto, y también estaban habilitados Copilot y Mobile devices.
- **Causa:** el equipo tiene solo 4 GB de RAM, y además cargaba programas innecesarios al iniciar.
- **Qué hice:**
  1. Deshabilité el inicio automático de Chrome, Copilot y Mobile devices. Dejé habilitados el audio, la seguridad de Windows y los gráficos Intel.
  2. Pasé el ahorro de memoria de Chrome de Moderado a Máximo.
  3. Reinicié y volví a medir.
- **Resultado:** la mejora fue chica.

| Medición | Antes | Después |
| --- | --- | --- |
| Memoria en uso | 3,4 GB (92 %) | 3,3 GB (89 %) |
| Memoria disponible | 347 MB | 375 MB |
| Memoria confirmada | 5,5 GB | 4,6 GB |

- **Límite de la prueba:** en la primera medición VirtualBox estaba abierto y en la segunda no, así que parte de la diferencia puede venir de ahí.
- **Conclusión:** los ajustes ayudan, pero no resuelven el problema de fondo. La recomendación es ampliar la RAM: Windows informa 1 de 2 ranuras usadas, a confirmar con el manual del equipo antes de comprar.
- **Prevención:** revisar las aplicaciones de arranque cada vez que se instala un programa y cerrar las que no se usan.

**Capturas**

Antes:

![Procesos ordenados por memoria, antes](img/caso1-antes-procesos.png)
![Memoria al 92 %, antes](img/caso1-antes-memoria.png)
![Aplicaciones de arranque, antes](img/caso1-antes-arranque.png)

Después:

![Aplicaciones de arranque, después](img/caso1-despues-arranque.png)
![Memoria al 89 %, después](img/caso1-despues-memoria.png)

### Caso 2 — "Me quedé sin espacio en el disco"

Reclamo típico de help desk, practicado sobre un equipo real y compartido con otros usuarios.

- **Problema:** SSD de 118 GB con 98,9 GB usados (84 %) y 19,3 GB libres.
- **Diagnóstico:** medí antes de borrar.
  1. En Configuración → Almacenamiento, los archivos temporales eran solo 880 MB: el problema estaba en otro lado.
  2. Primera hipótesis: una máquina virtual de VirtualBox. La descarté, porque su carpeta pesaba 21,3 MB.
  3. Con PowerShell medí las carpetas del usuario: AppData ocupaba 38,5 GB y el Escritorio, 11,9 GB.
  4. Dentro de AppData, lo más pesado eran los datos de Chrome (12,7 GB). También había carpetas de Roblox, Discord y Zoom, programas que ya no se usaban.
- **Causa:** acumulación de datos de Chrome, archivos personales en el Escritorio, programas sin uso y carpetas que quedaron de aplicaciones ya desinstaladas.
- **Qué hice:**
  1. Desinstalé Power BI Desktop (1,10 GB), que no se usaba.
  2. Limpié la caché de npm con `npm cache clean --force`: pasó de 0,74 GB a 0.
  3. Eliminé las carpetas que quedaban de Roblox, Discord y Zoom (2,56 GB).
  4. Limpié la caché de Chrome y los archivos temporales de Windows. No medí por separado cuánto liberó cada uno.
  5. No toqué los archivos de otros usuarios.
- **Resultado:** 3,9 GB más de espacio libre.

| Medición | Antes | Después |
| --- | --- | --- |
| Usado | 98,9 GB (84 %) | 95,1 GB (80 %) |
| Libre | 19,3 GB | 23,2 GB |

- **Pendiente recomendado:** que cada usuario pase sus archivos del Escritorio a un disco externo o a la nube, y revisar los datos de los perfiles de Chrome.
- **Prevención:** desinstalar lo que no se usa, revisar si quedan carpetas en AppData y mirar el almacenamiento cada tanto.

**Comando usado para medir las carpetas** (solo lectura):

```powershell
Get-ChildItem $HOME -Directory -Force | Where-Object { -not $_.LinkType } | ForEach-Object { [PSCustomObject]@{ Carpeta = $_.Name; GB = [math]::Round((Get-ChildItem $_.FullName -Recurse -File -Force -ErrorAction SilentlyContinue | Measure-Object Length -Sum).Sum / 1GB, 2) } } | Sort-Object GB -Descending | Select-Object -First 10
```

**Capturas** (recortadas para no mostrar datos personales)

Antes:

![Uso de almacenamiento, antes](img/caso2-antes-almacenamiento.png)

Diagnóstico:

![Carpetas más pesadas del usuario](img/caso2-carpetas-usuario.png)
![Detalle de AppData y Escritorio](img/caso2-detalle-appdata-escritorio.png)
![Caché de npm limpia y carpetas que quedaban](img/caso2-restos-aplicaciones.png)

Después:

![Espacio usado y libre, después](img/caso2-despues-disco.png)

### Caso 3 — "Mandé a imprimir y no sale nada"

**Falla simulada:** no tengo una impresora física, así que creé una de prueba (`IMPRESORA-LAB`) que apuntaba a una dirección IP sin respuesta. Al terminar la eliminé.

- **Problema:** el documento queda en la cola con error y no se imprime.
- **Diagnóstico:**
  1. El servicio Cola de impresión (Spooler) estaba en ejecución, así que no era la causa.
  2. El trabajo figuraba en la cola con estado "Error", y la impresora también.
  3. La impresora usaba el puerto `IP_LAB`, con la dirección 192.0.2.10.
  4. Con `Test-NetConnection` comprobé que esa dirección no respondía al ping ni en el puerto 9100, el habitual de las impresoras de red.
- **Causa:** la impresora estaba configurada con una dirección IP que no respondía.
- **Qué hice:**
  1. Verifiqué que las otras impresoras no tuvieran trabajos pendientes, para no borrar nada ajeno.
  2. Detuve el Spooler, borré los archivos de la cola y lo volví a iniciar.
  3. Corregí el puerto de la impresora. Como no hay equipo físico, usé el puerto que guarda en PDF.
  4. Mandé una impresión de prueba.
- **Inconveniente:** un archivo temporal de la cola no se pudo borrar porque lo usaba otro proceso. Al reiniciar el servicio, la cola quedó vacía igual.
- **Resultado:** la cola quedó vacía, el servicio en ejecución y la prueba se imprimió bien.
- **Qué aprendí:** vaciar la cola solo destraba. Si no se corrige la causa, el próximo trabajo se vuelve a trabar.
- **Prevención:** asignar a las impresoras de red una IP fija o una reserva en el DHCP, para que la dirección no cambie.

**Comandos principales** (PowerShell como administrador):

```powershell
# Diagnóstico
Get-Service Spooler
Get-PrintJob -PrinterName "IMPRESORA-LAB"
Get-PrinterPort -Name "IP_LAB" | Select-Object Name, PrinterHostAddress
Test-NetConnection 192.0.2.10 -Port 9100

# Vaciar la cola (borra los trabajos de TODAS las impresoras)
Stop-Service Spooler -Force
Remove-Item "$env:SystemRoot\System32\spool\PRINTERS\*" -Force
Start-Service Spooler
```

**Capturas** (recortadas y con el nombre de usuario tapado)

Diagnóstico:

![Trabajo con error en la cola](img/caso3-trabajo-trabado.png)

![Impresora en estado de error](img/caso3-impresora-en-error.png)

![Dirección IP del puerto](img/caso3-puerto-ip.png)

![La dirección no responde](img/caso3-sin-respuesta-red.png)

Solución:

![Cola destrabada y servicio reiniciado](img/caso3-destrabar-cola.png)

![Impresión de prueba correcta](img/caso3-prueba-corregida.png)

![Impresora de prueba eliminada](img/caso3-impresoras-final.png)
