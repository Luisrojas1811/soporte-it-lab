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
