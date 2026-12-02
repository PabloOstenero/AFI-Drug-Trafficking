# Parte 1 · Análisis forense del sistema

## 1. Entorno de trabajo
Describe el entorno de trabajo que has elegido para realizar la actividad.

**Respuesta:**

---

## 2. Sistema operativo
Describe el sistema operativo instalado y documenta, como mínimo:

### 2.1 Tamaño de la partición
Tamaño de la partición que vas a analizar.

**Respuesta:**

La imagen `AFI_W.E01` ocupa 2.623.832.064 bytes (unos 2,44 GiB) y el tamaño de sector es de 512 bytes, lo que da 5.124.672 sectores. En Autopsy el sistema de ficheros (con carpetas propias de NTFS como `$Extend` y `$OrphanFiles`) cuelga directamente de la imagen y no aparece ninguna tabla de particiones con más volúmenes, por lo que entendemos que la partición analizada ocupa prácticamente toda la imagen.

Herramienta: Autopsy 4.23.1 (propiedades del origen de datos).

![Tamaño de la imagen y del sector](capturas/luismi/captura-21.png)

La captura `captura-21` muestra las propiedades de la imagen: tamaño, tamaño de sector y la zona horaria con la que está configurado el caso en Autopsy (Europe/Madrid).

### 2.2 Sistema operativo y versión

**Respuesta:**

El sistema instalado es Microsoft Windows XP Service Pack 3, de 32 bits (x86), versión 5.1 con la compilación 2600, en la carpeta `C:\WINDOWS`. El equipo se llama JOHNPC. En el registro consta además que se instaló desde la ruta `D:\I386`, que es la carpeta típica de un CD de instalación de Windows XP.

Herramientas: Autopsy 4.23.1 (Data Artifacts, Operating System Information) y Registry Explorer v2026.10.2 sobre el hive SOFTWARE, clave `Microsoft\Windows NT\CurrentVersion`.

![Operating System Information](capturas/luismi/captura-dela22ala25.png)

En la captura `captura-dela22ala25` Autopsy muestra el nombre del equipo, el sistema operativo, la arquitectura, la ruta, el Product ID, el propietario y la organización. La versión 5.1 y la compilación 2600 se ven en la captura `captura-26`.

### 2.3 Usuario y organización registrados
Nombre del usuario y organización registrados.

**Respuesta:**

El usuario registrado es John y la organización es home. Son los datos que se escribieron al instalar Windows, así que indican quién instaló el sistema pero no prueban por sí solos quién lo usaba después.

Herramientas: Autopsy y Registry Explorer (valores `RegisteredOwner` y `RegisteredOrganization`). Capturas: `captura-dela22ala25` y `captura-26`.

### 2.4 Product ID
Product ID asociado al sistema.

**Respuesta:**

El Product ID es 76487-341-1072684-22504. En Registry Explorer el valor `ProductId` aparece cortado por el ancho de la columna, por eso el número completo se toma de Autopsy.

Herramientas: Autopsy y Registry Explorer. Capturas: `captura-dela22ala25` y `captura-26`.

### 2.5 Service Pack
Service Pack instalado.

**Respuesta:**

Está instalado el Service Pack 3. Lo confirman dos fuentes: el nombre del programa en Autopsy («Microsoft Windows XP Service Pack 3») y el valor `CSDVersion` del registro, que dice «Service Pack 3».

Herramientas: Autopsy y Registry Explorer. Capturas: `captura-dela22ala25` y `captura-26`.

### 2.6 Fecha y hora de instalación
Fecha y hora de instalación del sistema operativo.

**Respuesta:**

Antes de dar las fechas conviene saber en qué zona horaria trabaja el equipo. En `SYSTEM\ControlSet001\Control\TimeZoneInformation` consta "Pacific Standard Time" (hora del Pacífico), con un desfase base de 480 minutos (UTC-8) y un desfase activo (`ActiveTimeBias`) de 420 minutos (UTC-7, es decir, con horario de verano). Por tanto la hora local del equipo en abril y mayo de 2013 es UTC-7. El registro guarda todas sus fechas en UTC, y así las damos nosotros; la hora local del equipo se indica solo como referencia. Autopsy, en cambio, muestra las fechas de los ficheros en hora de Madrid (CET/CEST) porque así está configurado el caso.

![Zona horaria del equipo](capturas/luismi/captura-28.png)

La captura `captura-28` muestra la clave `TimeZoneInformation` con el nombre de la zona y los valores de desfase.

El valor `InstallDate` de la clave `SOFTWARE\Microsoft\Windows NT\CurrentVersion` es 1366298222. Es un número de segundos desde el 01/01/1970 en UTC (formato Unix), que convertido da el 18/04/2013 a las 15:17:02 UTC, que son las 08:17:02 en la hora local del equipo (UTC-7).

Herramientas: Registry Explorer para leer el valor y epochconverter.com para convertirlo.

![InstallDate y su conversión](capturas/luismi/captura-26.png)

La captura `captura-26` muestra el valor `InstallDate` en el registro y su conversión a fecha legible.

### 2.7 Último apagado (shutdown)
Fecha y hora del último apagado.

**Respuesta:**

Windows guarda la configuración del sistema en varias copias dentro del hive SYSTEM (`ControlSet001`, `ControlSet002`...), y cada una puede tener valores distintos. Para saber cuál es la que realmente usa el equipo hay que mirar la clave `SYSTEM\Select`, cuyo valor `Current` indica el número del conjunto en uso. En este caso `Current` vale 1, así que el conjunto válido es `ControlSet001` y es de él de donde se toma el dato. Los valores de otros conjuntos no se han utilizado para esta respuesta.

![Clave Select](capturas/luismi/captura-27b.png)

La captura `captura-27b` muestra la clave `Select` con el valor `Current` = 1. También se ven `Default` = 1, `Failed` = 0 y `LastKnownGood` = 2: el conjunto 1 es el predeterminado, no consta ningún arranque fallido y el conjunto 2 es la copia de la última configuración que arrancó correctamente.

Dentro de ese conjunto, el valor `ShutdownTime` de `SYSTEM\ControlSet001\Control\Windows` es un dato binario de 8 bytes en formato FILETIME de Windows, que cuenta intervalos de 100 nanosegundos desde el 01/01/1601. El valor leído es `84-C2-79-59-92-6C-CE-01` y para convertirlo hemos seguido estos pasos:

1. Se invierte el orden de los bytes (el registro los guarda en little endian): `01 CE 6C 92 59 79 C2 84`.
2. Ese número en decimal es 130160815062499972.
3. Se divide entre 10.000.000 para pasar a segundos: 13.016.081.506.
4. Se restan 11.644.473.600 segundos, que son los que hay entre 1601 y 1970, para pasar a formato Unix: 1.371.607.906.
5. Este valor Unix se convierte a fecha con epochconverter.com.

El resultado es el 19/06/2013 a las 02:11:46 UTC, es decir, las 19:11:46 del 18/06/2013 en la hora local del equipo (UTC-7). La web también enseña una "Local time" de las 04:11:46, pero es la de nuestro ordenador (hora de Madrid) y no la del equipo analizado.

Es la fecha del último apagado ordenado. Si el equipo se hubiera apagado de golpe, por ejemplo por un corte de luz, este valor no se habría actualizado.

Herramientas: Registry Explorer (hive SYSTEM) y epochconverter.com.

![ShutdownTime](capturas/luismi/captura-27.png)

La captura `captura-27` muestra el valor binario `ShutdownTime` en el registro y su conversión a fecha.

---

## 3. Usuarios del sistema
Determina qué usuarios están definidos en el sistema, sin contar las cuentas predeterminadas. Para cada uno, documenta:

**Respuesta (cuentas definidas):**

El hive SAM contiene 7 cuentas. Cuatro son las predeterminadas de Windows XP y no se cuentan: Administrator (RID 500), Guest (501), HelpAssistant (1000) y SUPPORT_388945a0 (1002, cuenta del servicio de ayuda y soporte de Microsoft). Se ven en las capturas `captura30` y `captura-30b`, y ninguna de ellas tiene inicios de sesión registrados. Las otras tres son cuentas de usuario:

| Usuario | RID | Grupo | Inicios de sesión |
|---|---|---|---|
| John | 1003 | Administrators | 16 |
| Ian | 1004 | Administrators | 10 |
| Jessy | 1005 | Administrators | 8 |

Las tres cuentas son administradoras del equipo. Las fechas de este apartado salen del registro y están en UTC.

Herramienta: Registry Explorer, pestaña "User accounts" del hive SAM (`SAM\Domains\Account\Users`).

![Cuentas de usuario](capturas/luismi/captura31-32.png)

La captura `captura31-32` muestra las cuentas John, Ian y Jessy con su fecha de creación, último inicio de sesión y último cambio de contraseña.

### 3.1 Último inicio de sesión (logon)
Fecha y hora del último inicio de sesión.

**Respuesta:**

| Usuario | Último inicio de sesión (UTC) |
|---|---|
| John | 28/03/2013 03:10:49 |
| Ian | 25/04/2013 02:06:52 |
| Jessy | 23/04/2013 02:18:56 |

El acceso más reciente registrado es el de Ian. Captura: `captura31-32`, columna "Last Login Time".

### 3.2 Último cambio de contraseña
Fecha y hora del último cambio de contraseña.

**Respuesta:**

| Usuario | Último cambio de contraseña (UTC) |
|---|---|
| John | 18/04/2013 15:18:44 |
| Ian | 18/04/2013 15:18:44 |
| Jessy | 18/04/2013 15:18:44 |

Las tres fechas coinciden con el segundo exacto en que se creó cada cuenta (columna "Created On"), así que la contraseña se puso al crear la cuenta y no se ha vuelto a cambiar. Además las tres cuentas se crearon en el mismo segundo, lo que encaja con un proceso automático del asistente de instalación de Windows y no con altas hechas a mano. Captura: `captura31-32`, columnas "Created On" y "Last Password Change".

### 3.3 Contradicciones
¿Existe alguna contradicción entre estas fechas y las del apartado anterior? Si la hay, explica a qué podría deberse y en qué datos apoyas tu explicación.

**Respuesta:**

Comparamos los inicios de sesión con la instalación (18/04/2013 15:17:02 UTC) y con el último apagado (19/06/2013 02:11:46 UTC):

| Usuario | Último inicio de sesión | Anterior a la instalación | Posterior al apagado |
|---|---|---|---|
| John | 28/03/2013 03:10:49 | Sí, 21 días antes | No |
| Ian | 25/04/2013 02:06:52 | No | No |
| Jessy | 23/04/2013 02:18:56 | No | No |

Hay una contradicción clara con John. Su último inicio de sesión es de marzo, anterior a la instalación del sistema y también a la creación de su propia cuenta (18/04/2013 15:18:44 UTC), y una cuenta no puede iniciar sesión antes de existir. Ian y Jessy no tienen este problema, y ningún inicio de sesión es posterior al último apagado.

Para explicarlo hemos mirado las fechas de los ficheros en Autopsy (captura `captura-29`, que está en hora de Madrid). La unidad se creó el 18/04/2013 a las 09:53:08 CEST (07:53:08 UTC), pero hay elementos con fechas de marzo: la carpeta `Program Files` tiene como último acceso el 28/03/2013 a las 04:08:47 CET (03:08:47 UTC) y `RECYCLER` figura modificada ese mismo día a las 04:09:53 CET (03:09:53 UTC). Son uno o dos minutos antes del último inicio de sesión de John (03:10:49 UTC), y todos son anteriores a la creación del propio volumen. Esto nos hace pensar que parte de los datos del disco, entre ellos la información de la cuenta de John, vienen de un estado anterior del sistema, de finales de marzo, por ejemplo por una restauración, una clonación o una reinstalación sobre un sistema ya existente. Es una hipótesis que no podemos demostrar con lo que tenemos, y para confirmarla habría que revisar `WINDOWS\setupapi.log`, los registros de eventos y las carpetas de perfil de los usuarios.

También hemos visto una segunda diferencia entre las fechas de la instalación. La cuenta Administrator se creó a las 08:04 UTC (captura `captura30`) y en Autopsy `Documents and Settings` se creó a las 08:04:02 UTC (10:04:02 CEST), mientras que HelpAssistant (15:12:13 UTC), SUPPORT_388945a0 (15:14:32 UTC, captura `captura-30b`), `InstallDate` (15:17:02 UTC) y los tres usuarios (15:18:44 UTC) son unas siete horas posteriores. La diferencia coincide con el desfase de la zona horaria del equipo, 420 minutos o UTC-7 (captura `captura-28`). Una explicación posible es que durante la primera fase de la instalación se guardara la hora del reloj del equipo sin aplicar la zona horaria, de modo que, leídas como hora local, todas las fechas salen seguidas entre las 07:53 y las 08:18 de la mañana, es decir, una instalación de unos 25 minutos. De nuevo es una hipótesis, aunque encaja con los datos.

Queda un punto sin explicar. El último inicio de sesión registrado es del 25/04/2013 (Ian) y el último apagado es del 19/06/2013, casi dos meses después, sin ningún inicio de sesión en medio. En la captura `captura-29` los últimos accesos a `WINDOWS` (19/06/2013 04:10:58 CEST) y a `Documents and Settings` (04:11:01 CEST) equivalen a las 02:10:58 y las 02:11:01 UTC, es decir, menos de un minuto antes del apagado de las 02:11:46 UTC. Esto indica que ese día el equipo se encendió y se apagó en un espacio muy corto de tiempo, sin que conste ningún usuario que iniciara sesión. Podría deberse a un arranque posterior a la intervención del equipo, pero con los datos que tenemos no podemos confirmarlo. Como límite, el último acceso de un fichero en Windows es poco fiable, y por eso estas fechas se toman solo como indicio.

---

## 4. Hallazgos
Localiza y analiza los siguientes hallazgos. Relaciónalos, cuando sea posible, con la cuenta de usuario a la que pertenecen.

### 4.1 Archivos eliminados
Archivos eliminados y su recuperación, cuando sea posible.

**Respuesta:**

### 4.2 Documentos y fotografías
Documentos y fotografías relacionados con las presuntas conductas delictivas.

**Respuesta:**

### 4.3 Metadatos de las fotografías
¿Existen? ¿Qué información permiten obtener?

**Respuesta:**

### 4.4 Hojas de cálculo

**Respuesta:**

### 4.5 Ficheros comprimidos

**Respuesta:**

### 4.6 Ficheros protegidos con contraseña
¿Has localizado alguno? ¿Has podido acceder a su contenido?

**Respuesta:**

### 4.7 Actividad de navegación por Internet
Historial, direcciones favoritas, búsquedas y otros rastros disponibles.

**Respuesta:**

---

## 5. Otras posibles conductas delictivas
¿Has localizado hallazgos relacionados con otro posible tipo de conducta delictiva? Si es así, descríbelos, documenta su localización e indica qué actuaciones plantearías en el supuesto del caso. Puedes usar como guía los apartados de la pregunta 4.

**Respuesta:**
