# Parte 1 · Análisis forense del sistema

## 1. Entorno de trabajo
Describe el entorno de trabajo que has elegido para realizar la actividad.

**Respuesta:**

Todos los miembros del grupo trabajamos con el mismo entorno, instalado en nuestros portátiles personales con Windows 11 Pro. Las herramientas son las mismas para todos, para que los resultados sean comparables:

| Herramienta | Versión | Para qué la hemos usado |
|---|---|---|
| Autopsy | 4.23.1 | Abrir la imagen forense (`AFI_W.E01` a `AFI_W.E04`), explorar el sistema de ficheros, ver archivos eliminados, accesos directos, dispositivos USB y exportar listados y ficheros |
| Registry Explorer | 2026.10.2 | Leer los hives del registro de la imagen (SYSTEM, SOFTWARE y SAM) para obtener los datos del sistema operativo, las cuentas de usuario y la zona horaria |
| epochconverter.com | | Convertir las fechas guardadas en el registro (formato Unix) a fecha legible |

El método ha sido siempre el mismo: la imagen se carga en Autopsy como fuente de datos, que la abre sin modificarla, y los hives del registro se exportan desde la imagen y se leen con Registry Explorer. Los ficheros relevantes se exportan solo para comprobar su contenido y su hash, y todas las fechas se indican en UTC porque es como las guarda el registro (Autopsy las muestra en hora de Madrid, por eso las convertimos).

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

En Deleted Files aparecen 506 entradas eliminadas. Casi todas son ficheros del sistema, caché de navegación o entradas vacías sin interés.

![Captura 1](<capturas/Pablo/2026-12-02 09_03_50-ArchivosEliminados - Autopsy 4.23.1.png>)

Lo relevante son 20 fotografías en la carpeta $OrphanFiles. Muestran presuntas drogas (polvo blanco, pastillas), paquetes almacenados, su elaboración y su consumo. Sus nombres hacen referencia a almacenes en Mataró y Terrassa.

![Captura 2](<capturas/Pablo/2026-12-02 09_18_12-ArchivosEliminados2 - Autopsy 4.23.1.png>)

Se han recuperado 19. La foto proceso final.jpg está dañada y no se puede ver.
Cuenta: están asociadas a la cuenta John (SID terminado en -1003) (capturas 3 y 4).
Ruta original: no se puede saber. Su carpeta de origen (entrada 15704 de la MFT) ya no existe y no coincide con My Pictures ni con mataro store (capturas 5, 6 y 7).
Fechas: las 20 se copiaron al disco a la vez el 19/06/2013 a las 04:11:24 CEST.

En la papelera de la cuenta John hay dos elementos borrados, recuperados completos. Su ruta original aparece en el fichero INFO2:

![Captura 8](<capturas/Pablo/2026-12-02 09_27_45-ArchivosEliminados8 - Autopsy 4.23.1.png>)

Dc1.link, que estaba en el Escritorio como manufacturing amfetas at home.link. Aunque su extensión es .link, en realidad es un PDF. Autopsy lo marca como Extension Mismatch (capturas 11 y 12).
Dc2, la carpeta My Documents\terrassa store. Contiene tres fotos del exterior de un edificio y un plano (store plane.gif) (capturas 9 y 10).

Se enviaron a la papelera el 01/05/2013 hacia las 22:05 CEST.

### 4.2 Documentos y fotografías
Documentos y fotografías relacionados con las presuntas conductas delictivas.

**Respuesta:**

### 4.3 Metadatos de las fotografías
¿Existen? ¿Qué información permiten obtener?

**Respuesta:**

Con Autopsy 4.23.1 desde EXIF Metadata y Geolocation he encontrado 8 fotografías con metadatos (captura 1). Las 20 fotografías eliminadas del apartado 4.1 no tienen metadatos.

He encontrado 3 fotografías en John\My Documents\mataro store, hechas con un móvil Samsung GT-I8190 el 4 de abril de 2013. Una de ellas, 20130404_102715.jpg, tiene coordenadas GPS (41,5326 / 2,4373) que la sitúan en el centro de Mataró (capturas 2 y 3).

He encontrado otras 3 fotografías en la carpeta terrassa store de la papelera de John, hechas con el mismo modelo de móvil el 29 de marzo de 2013. Ninguna tiene coordenadas GPS.

He encontrado 1 fotografía en la caché de Internet de John (emcdda_building[1].jpg, cámara Nikon D300) y 1 en la de Jessy (Scan_Pic0005[1].jpg, dispositivo HP). Son imágenes de páginas web visitadas.

Por tanto, las fotografías de las carpetas de los almacenes, ambas de la cuenta John, se hicieron con un mismo modelo de móvil, y una de ellas se tomó en Mataró.

![Captura 1](<capturas/Pablo/2026-12-02 10_53_18-MetadatosFotos - Autopsy 4.23.1.png>)

![Captura 2](<capturas/Pablo/2026-12-02 10_53_18-MetadatosFotos9 - Autopsy 4.23.1.png>)

### 4.4 Hojas de cálculo

**Respuesta:**

Hemos buscado hojas de cálculo en Autopsy 4.23.1 (File Views, By Extension, Documents, Office, y By MIME Type) y hemos exportado el listado con "Save Table as CSV" para trabajar con las rutas, las fechas y los hashes. Aparecen 13 ficheros `.xls` y no hay ningún `.xlsx`, `.ods` ni `.csv`. Además hemos revisado el listado de ficheros eliminados (582 entradas) y no contiene ninguna hoja de cálculo.

![Listado de ficheros ofimáticos](capturas/luismi/captura44a.png)

La captura `captura44a` es una imagen de apoyo con la tabla exportada de Autopsy (ruta, fechas, tamaño y hashes de cada fichero). Los datos completos están en el fichero `tablascsv.csv` de la carpeta de capturas y los que nos interesan se recogen en las tablas de más abajo.

Diez de los trece son plantillas de Windows y las descartamos: cinco `excel.xls` y cinco `excel4.xls`, uno en la carpeta `Templates` de cada perfil (Default User, Ian, Jessy y John) y otro en `WINDOWS\system32\config\systemprofile`. Los cinco `excel.xls` tienen el mismo hash MD5 (`8c488fa7aae7091b4ac726679bee3088`) y los cinco `excel4.xls` otro igual entre ellos (`79bb371793849c47a92bbd86fbc10ffe`), todos con fecha de modificación del 14/04/2008 y creados el 18/04/2013, cuando Windows creó cada perfil (entre las 15:11 y las 15:22 UTC). Que sean idénticos en cinco perfiles distintos indica que no los ha creado ningún usuario.

| Carpeta Templates de | Creados (UTC, 18/04/2013) | Ficheros |
|---|---|---|
| Default User | 15:11:17 | excel.xls (5.632 bytes) y excel4.xls (1.518 bytes) |
| systemprofile | 15:17:02 | excel.xls y excel4.xls |
| John | 15:18:50 | excel.xls y excel4.xls |
| Jessy | 15:21:34 | excel.xls y excel4.xls |
| Ian | 15:22:15 | excel.xls y excel4.xls |

Quedan tres hojas que sí son de usuario. Las fechas están en UTC (Autopsy las muestra en hora de Madrid y las hemos convertido restando 2 horas en CEST y 1 en CET):

| Fichero | Ruta | Cuenta | Tamaño (bytes) |
|---|---|---|---|
| Contactes.xls | `Documents and Settings\John\Desktop\` | John | 14.848 |
| contrasenyas.xls | `Documents and Settings\John\My Documents\` | John | 24.064 |
| Dc1.xls | `RECYCLER\S-1-5-21-1343024091-152049171-725345543-1004\` | Ian (RID 1004) | 323.584 |

| Fichero | Modificado | Cambio MFT | Acceso | Creado |
|---|---|---|---|---|
| Contactes.xls | 28/03/2013 04:07:40 | 23/04/2013 00:58:27 | 23/04/2013 00:58:27 | 23/04/2013 00:58:27 |
| contrasenyas.xls | 22/04/2013 23:34:22 | 23/04/2013 00:57:53 | 23/04/2013 00:57:53 | 23/04/2013 00:57:53 |
| Dc1.xls | 01/03/2013 01:48:58 | 28/03/2013 03:09:54 | 28/03/2013 03:09:51 | 23/04/2013 02:12:47 |

| Fichero | MD5 | SHA-256 |
|---|---|---|
| Contactes.xls | `84f9be74d345e59725a8c793e7370d8f` | `3bcb717c2dce638850e397de296fa6d37cb59e35312bcc93d7b43c37454fb2af` |
| contrasenyas.xls | `0a76cd274e4f4750b69cc57a4aa9a5b0` | `6b3141cdc7414abefb54958a111d357ef4e4fac4a67dc739eda45e9c40e7a7ac` |
| Dc1.xls | `8bf95bc38e190d29924815187bf67f88` | `48beaa0f327b48198204b938001a8c4f3c5dd952f3a9b170bb064e2bc41ff6ed` |

Hemos exportado las tres hojas y hemos comprobado que el MD5 y el SHA-256 de las copias coinciden con los que calcula Autopsy sobre la imagen.

Contactes.xls está protegida con contraseña: al intentar abrirla pide una clave (captura `captura44d`) y no hemos podido ver su contenido ni sus metadatos. Se trata en el apartado 4.6.

![Contactes.xls protegida](capturas/luismi/captura44d.png)

La captura `captura44d` muestra la petición de contraseña al abrir `Contactes.xls`.

contrasenyas.xls contiene una lista de credenciales en texto claro: el usuario y la contraseña de dos direcciones de correo de Hotmail, de una cuenta de eBay y de una de un foro de motor. No reproducimos aquí las contraseñas. Está en la carpeta Mis documentos de la cuenta John.

![Contenido de contrasenyas.xls](capturas/luismi/captura44c.png)

La captura `captura44c` muestra el contenido de la hoja.

Dc1.xls es el nombre que Windows XP da a un fichero cuando lo mueve a la papelera ("D" más la letra de la unidad más un número). Para saber cómo se llamaba antes hemos abierto el fichero `INFO2` de esa carpeta de la papelera, que guarda la ruta original y la fecha de borrado. La ruta original es `C:\Program Files\eMule\config\Emule Known.met.xls`. La fecha de borrado está en los 8 bytes `E0 7B 7A B8 61 2B CE 01` del registro (formato FILETIME de Windows); los pasamos a decimal (130089137947180000), a segundos Unix (1364440194) y con epochconverter.com dan el 28/03/2013 a las 03:09:54 UTC, que coincide con su fecha de cambio. Es decir, el fichero se borró de la carpeta de eMule hacia la papelera de la cuenta Ian ese día.

![INFO2 y fecha de borrado](capturas/luismi/captura44e.png)

La captura `captura44e` muestra la ruta original que guarda `INFO2` y la conversión de la fecha de borrado.

![INFO2 en hexadecimal](capturas/luismi/captura44e2.png)

La captura `captura44e2` muestra los bytes de la fecha de borrado en la vista hexadecimal de `INFO2` (posición `0x120`), seguidos del tamaño del fichero (`00 F0 04 00`, 323.584 bytes, el mismo de `Dc1.xls`) y del inicio de la ruta (`C:`).

El contenido de Dc1.xls es una tabla con las columnas "Fitxer", "Hash del fitxer", "Tamany", "Data última escriptura", "Data última publicació", "Data última compartició" y "Bytes Uploaded". Corresponde a la lista de ficheros conocidos del programa eMule (un programa de intercambio de ficheros entre usuarios) exportada a una hoja de cálculo. Tiene decenas de entradas (en la captura se ven 51) y varias tienen bytes subidos, lo que indica que esos ficheros se compartieron con otros usuarios. Muchos de los nombres sugieren contenido de abuso sexual infantil; no los reproducimos en este documento.

![Contenido de Dc1.xls](capturas/luismi/captura44b.png)

La captura `captura44b` muestra el contenido de la hoja con la columna de nombres de fichero tapada por la naturaleza de esos nombres; se ven las cabeceras, los hashes, los tamaños, las fechas y los bytes subidos.

Los metadatos internos de las hojas los hemos leído con LibreOffice (Archivo, Propiedades) sobre las copias exportadas:

![Propiedades de Dc1.xls](capturas/luismi/captura44h1.png)

La captura `captura44h1` muestra las propiedades de `Dc1.xls`: creada por el autor "14525" y modificada por "cfouz" el 28/02/2013 a las 17:48:56.

![Propiedades de contrasenyas.xls](capturas/luismi/captura44h2.png)

La captura `captura44h2` muestra las propiedades de `contrasenyas.xls`: creada por "cfouz" el 16/04/2013 a las 13:30:34 y modificada por "cfouz" el 22/04/2013 a las 15:34:21.

| Fichero | Autor | Guardado por | Creación | Último guardado |
|---|---|---|---|---|
| Dc1.xls | 14525 | cfouz | 28/02/2013 17:48:56 | 28/02/2013 17:48:56 |
| contrasenyas.xls | cfouz | cfouz | 16/04/2013 13:30:34 | 22/04/2013 15:34:21 |
| Contactes.xls | no disponible (protegida) | | | |

Las horas son las que muestra LibreOffice, que son una hora más que las que están guardadas en el fichero (en UTC serían 16:48:56 para `Dc1.xls`, y 12:30:34 y 14:34:21 para `contrasenyas.xls`).

Dc1.xls lleva además como título y asunto "IEF Case - 432 12", que es un nombre típico de una exportación de una herramienta forense, por lo que pudo prepararse fuera de este equipo. En ambas hojas el usuario que la guardó es "cfouz", que no coincide con ninguna de las cuentas del sistema (John, Ian y Jessy), así que no podemos atribuir a ninguna de ellas la creación de los documentos. Además, las fechas internas de contrasenyas.xls (22/04/2013 como último guardado) no coinciden con la modificación del sistema de ficheros (22/04/2013 23:34:22 UTC) y no hemos podido explicar la diferencia: puede deberse a la zona horaria del equipo donde se editó el fichero o a que se copió desde otro soporte.

Las tres hojas tienen una fecha de creación en este volumen distinta de la de modificación: Contactes.xls y contrasenyas.xls se crearon el 23/04/2013 entre las 00:57 y las 00:58 UTC pero se modificaron antes, y Dc1.xls se creó el 23/04/2013 a las 02:12:47 UTC y se modificó el 01/03/2013. Es lo que ocurre cuando un fichero se copia desde otro soporte, porque se conserva la fecha de modificación y la de creación es la de la copia. Para comprobarlo hemos mirado si hubo dispositivos USB conectados esos días.

![Documentos recientes](capturas/luismi/captura44f.png)

La captura `captura44f` muestra, en Recent Documents, el acceso directo `Emule Known.met.lnk`. Apunta a `F:\UOC\agaur\Emule Known.met.xls`, se accedió el 23/04/2013 a las 02:14:01 UTC (04:14:01 CEST) y está en `Documents and Settings\Ian\Recent`, es decir, lo abrió la cuenta Ian. Esa hoja no está en el disco analizado: se abrió desde la unidad F.

![Contenido del acceso directo](capturas/luismi/captura44f2.png)

La captura `captura44f2` muestra el contenido del acceso directo, que incluye el nombre de volumen KINGSTON y la ruta `F:\UOC\agaur\Emule Known.met.xls`.

![Dispositivos USB en Autopsy](capturas/luismi/captura44g.png)

La captura `captura44g` muestra los dispositivos USB conectados según Autopsy. Dos son de la marca Kingston: un Kingston Data Traveler 100 G2 de 8 GiB (identificador 001CC0C5FC16BC31E31F0025), conectado el 28/03/2013 a las 03:08:26 UTC, y un Kingston DataTraveler / Patriot Xporter (identificador 5B8802000100), conectado el 23/04/2013 a las 02:07:08 UTC (04:07:08 CEST).

![Dispositivos USB en el registro](capturas/luismi/captura44g2.png)

La captura `captura44g2` muestra la clave `USBSTOR` del registro, con las mismas dos memorias Kingston y sus marcas de tiempo: 28/03/2013 03:08:27 UTC y 23/04/2013 00:49:40 UTC. El dato del registro y el de Autopsy del 23/04 no coinciden en la hora, pero ambos son del mismo día y anteriores a la creación de las hojas en el volumen.

![Unidades montadas](capturas/luismi/captura44g1.png)

La captura `captura44g1` muestra `MountedDevices` en el registro: la letra F: figura como un medio extraíble (`STORAGE#RemovableMedia`), no como un disco fijo. Esta clave no guarda el modelo ni el número de serie, así que no podemos asegurar con ella cuál de las dos memorias fue la F:, aunque el nombre de volumen KINGSTON del acceso directo es compatible con las dos.

Con estos datos, lo más probable es que las tres hojas se copiaran al equipo desde una memoria USB Kingston el 23/04/2013: la memoria de ese día se conectó poco antes de que se crearan en el volumen, y el acceso directo de la cuenta Ian muestra que el mismo día se abrió una hoja desde una unidad extraíble llamada KINGSTON. El 28/03/2013 la otra memoria Kingston se conectó a las 03:08:26 UTC, un minuto antes de que Dc1.xls pasara a la papelera (03:09:54 UTC) y dos antes del último inicio de sesión de John (03:10:49 UTC). Son hipótesis compatibles con las fechas; no probamos qué persona usó cada memoria.

Como limitaciones: que dos hojas estén en el perfil de John y que otra esté en la papelera de Ian solo las relaciona con esas cuentas, no con una persona concreta, y la papelera indica en qué cuenta se borró el fichero pero no quién estaba usando el equipo. Además, Dc1.xls tiene una fecha de cambio (28/03/2013) anterior a su fecha de creación (23/04/2013), cosa poco habitual en NTFS, que apunta a que sus datos se copiaron desde otro volumen o a que el reloj del equipo se alteró, y no hemos podido resolverlo. Por último, Contactes.xls queda sin analizar hasta conseguir su contraseña.

### 4.5 Ficheros comprimidos

**Respuesta:**

### 4.6 Ficheros protegidos con contraseña
¿Has localizado alguno? ¿Has podido acceder a su contenido?

**Respuesta:**

Sí, hemos localizado un fichero protegido con contraseña entre las hojas de cálculo: `Contactes.xls`, que está en `Documents and Settings\John\Desktop\`, es decir, en el escritorio de la cuenta John. Es un fichero de 14.848 bytes, con MD5 `84f9be74d345e59725a8c793e7370d8f` y SHA-256 `3bcb717c2dce638850e397de296fa6d37cb59e35312bcc93d7b43c37454fb2af`. Se modificó por última vez el 28/03/2013 a las 04:07:40 UTC y se creó en este volumen el 23/04/2013 a las 00:58:27 UTC, dos fechas distintas que, como las otras dos hojas de usuario, son compatibles con una copia desde otro soporte (ver el apartado 4.4).

Lo encontramos al exportar la hoja y abrirla en local: al intentarlo, el programa pide una contraseña antes de mostrar nada (captura `captura44d`), de modo que el contenido está cifrado y no se puede leer sin ella. Por la misma razón tampoco hemos podido obtener sus metadatos (autor, fecha de creación interna), que en las otras dos hojas sí aparecen.

![Contactes.xls protegida](capturas/luismi/captura44d.png)

La captura `captura44d` muestra la petición de contraseña al abrir `Contactes.xls`.

Por tanto, no hemos podido acceder a su contenido. Por el nombre del fichero ("contactes" significa contactos en catalán) podría ser una agenda, pero es solo una suposición que no podemos comprobar mientras siga cifrado, y no lo damos como un hallazgo.

Como actuaciones propuestas, y al disponer de autorización judicial para analizar el disco, probaríamos a abrir el fichero con las contraseñas que aparecen en el propio equipo (por ejemplo, las de la hoja `contrasenyas.xls` de la misma cuenta) y, si no funcionara, con diccionarios de palabras relacionadas con el caso, dejando constancia de cada intento. Hasta entonces el fichero queda sin analizar. Autopsy marca además otros resultados como "Encryption Detected" y "Encryption Suspected" (captura `captura44g`, árbol de Analysis Results), que habría que revisar para saber si alguno corresponde a otros ficheros protegidos.

### 4.7 Actividad de navegación por Internet
Historial, direcciones favoritas, búsquedas y otros rastros disponibles.

**Respuesta:**

---

## 5. Otras posibles conductas delictivas
¿Has localizado hallazgos relacionados con otro posible tipo de conducta delictiva? Si es así, descríbelos, documenta su localización e indica qué actuaciones plantearías en el supuesto del caso. Puedes usar como guía los apartados de la pregunta 4.

**Respuesta:**
