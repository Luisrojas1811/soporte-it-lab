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
