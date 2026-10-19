# Guia del Usuario

[Italiano](Guida-Utente) | [English](User-Guide) | **Español** | [Français](Guide-Utilisateur) | [Deutsch](Benutzerhandbuch)


## Indice

1. [Introducción](#1-introducción)
2. [Requisitos e instalación](#2-requisitos-e-instalación)
3. [Primer inicio e idioma de la interfaz](#3-primer-inicio-e-idioma-de-la-interfaz)
4. [Panorámica de la interfaz](#4-panorámica-de-la-interfaz)
5. [Pestaña Reglajes](#5-pestaña-reglajes)
6. [Pestaña En vivo](#6-pestaña-en-vivo)
7. [Pestaña Comparar](#7-pestaña-comparar)
8. [Pestaña Rendimiento](#8-pestaña-rendimiento)
9. [Pestaña Preparación](#9-pestaña-preparación)
10. [Configuración](#10-configuración)
11. [Datos, privacidad y funcionamiento sin conexión](#11-datos-privacidad-y-funcionamiento-sin-conexión)
12. [Solución de problemas y soporte](#12-solución-de-problemas-y-soporte)
13. [Licencia y marcas](#13-licencia-y-marcas)

---

## 1. Introducción

ACE Setup Tool es una aplicación de escritorio para Windows que lee y escribe los archivos `.carsetup` de **Assetto Corsa Evo**, compara dos reglajes, diagnostica automáticamente los problemas más comunes y relaciona los parámetros del reglaje con la telemetría MoTeC y los tiempos por vuelta registrados durante las sesiones.

El programa trabaja exclusivamente con los archivos ya presentes en el PC: lee reglajes, registros del juego, telemetría exportada y resultados de las sesiones EVO desde las carpetas del juego, los interpreta y los organiza. No modifica el juego, no requiere conexión a internet para funcionar y no envía reglajes, telemetría ni datos de conducción a ningún servicio remoto.

> [!TIP]
> **Cómo usar esta guía**
>
> Los capítulos siguen el orden de las pestañas de la aplicación, de izquierda a derecha tal como aparecen en el menú de navegación: Reglajes, En vivo, Comparar, Rendimiento, Preparación. Cada pestaña tiene su propio capítulo; la configuración general, la privacidad y el soporte cierran el manual.

---

## 2. Requisitos e instalación

### Requisitos del sistema

| Requisito | Detalle |
| --- | --- |
| Sistema operativo | Windows 10 u 11, de 64 bits |
| Runtime | Ninguno en la versión estándar: .NET y Windows App SDK están incluidos |
| Juego | Assetto Corsa Evo instalado, para leer sus reglajes, registros y telemetría |

No hay nada que instalar antes: la versión estándar incluye tanto el runtime de .NET como el Windows App SDK. Quien ya tenga instalado **.NET 10 (x64)** puede descargar en su lugar la variante `-net`, el mismo programa sin el runtime incorporado: más ligera de descargar e instalar. Para comprobar si .NET 10 ya está presente, abrir una terminal y escribir `dotnet --list-runtimes`: si aparece una línea `Microsoft.NETCore.App 10.x`, la variante `-net` funcionará; en caso contrario, conviene descargar la versión estándar, que no requiere nada preinstalado.

### Instalador o versión portable

El último instalador se descarga desde la sección **Releases** del repositorio oficial. La instalación es por usuario — en `%LOCALAPPDATA%\Programs\AceSetupTool` — no requiere privilegios de administrador y no toca las carpetas del juego.

Quien no pueda o no quiera instalar software puede descargar el archivo ZIP portable de la misma versión, extraerlo y ejecutar el programa sin instalar nada. Debe conservarse toda la carpeta extraída: junto al ejecutable se encuentran el runtime de .NET, el Windows App SDK y los recursos necesarios para el arranque.

> [!NOTE]
> **Dónde viven la configuración y el archivo**
>
> Incluso en la versión portable, la configuración y el almacén de telemetría no están dentro de la carpeta del programa, de modo que se conservan al extraer una versión más reciente sobre una anterior.
>
> | Configuración | `%APPDATA%\AceSetupTool\` |
> | --- | --- |
> | Almacén de telemetría (base de datos SQLite) | `%LOCALAPPDATA%\AceSetupTool\` |

### Descarga e integridad

GitHub Releases es el único canal de distribución oficial. Cada versión contiene el instalador, la versión portable, las dos variantes `-net` más ligeras y un archivo `SHA256SUMS.txt` con las sumas de comprobación para verificar los archivos descargados. Evitar descargar el ejecutable desde réplicas o enlaces no indicados en el repositorio oficial.

---

## 3. Primer inicio e idioma de la interfaz

En el primer inicio, la aplicación ejecuta un escaneo inicial de los registros del juego, los datos de telemetría MoTeC y los resultados EVO encontrados en el PC, para construir su propio almacén local. Suele tardar unos minutos, depende de cuántos archivos ya estén presentes, y se ejecuta una sola vez: los inicios posteriores actualizan el almacén de forma incremental.

### Cómo se elige el idioma

ACE Setup Tool admite cinco idiomas — **italiano, inglés, español, francés y alemán** — y en el primer inicio intenta adivinar el correcto en este orden:

1. un idioma establecido explícitamente en Configuración, si existe;
2. el idioma que el propio juego registra haber usado la última vez, cuando su registro lo indica de forma explícita;
3. una estimación obtenida de cómo el juego solicita sus propios recursos de localización en los registros, usada solo cuando el punto anterior no está disponible;
4. el idioma de la interfaz de Windows, si es uno de los cinco admitidos;
5. el inglés, como último recurso.

El idioma siempre se puede cambiar manualmente desde **Configuración → Idioma** (véase el capítulo 10): el cambio surte efecto tras reiniciar la aplicación.

---

## 4. Panorámica de la interfaz

El panel de navegación a la izquierda de la ventana principal enumera las cinco pestañas de la aplicación, en el orden en que aparecen en el programa:

| Pestaña | Para qué sirve |
| --- | --- |
| **Reglajes** | Abrir, modificar y guardar un archivo `.carsetup`; historial de revisiones, guía de problemas de conducción y diario de experimentos. |
| **En vivo** | Panel con los datos en tiempo real del juego mientras se está en pista, con comentarios automáticos sobre el desarrollo de la vuelta. |
| **Comparar** | Diferencias parámetro a parámetro entre dos reglajes y, si la telemetría lo permite, comparación prudente del rendimiento observado. |
| **Rendimiento** | Estadísticas por reglaje, por sesión y por telemetría; clasificaciones EVO; avisos de diagnóstico automáticos; gráficos. |
| **Preparación** | Cálculo de combustible y estrategia de paradas para una carrera, a partir del consumo observado en telemetría. |

El menú **Archivo**, arriba, contiene la Configuración y el comando para salir; el signo de interrogación abre la ventana Acerca de, con la versión instalada y los créditos.

> [!NOTE]
> **Tema claro y oscuro**
>
> La interfaz sigue automáticamente el tema de Windows (claro u oscuro); se puede forzar un tema específico desde Configuración → Apariencia. Esta guía usa un diseño imprimible independiente del tema elegido en la aplicación.

---

## 5. Pestaña Reglajes

Es la pestaña principal: aquí se elige un coche, un circuito y un reglaje en los tres menús superiores, y se modifican los parámetros en unidades reales — psi, grados, milímetros, newton por metro — en lugar de los valores de índice sin procesar que usa el archivo binario.

### Neumáticos, electrónica, suspensión

Los parámetros se organizan en subpestañas: **Neumáticos** (presión, camber, convergencia, caster para las delanteras), **Electrónica** (TC1, TC2, ABS, mapa de motor, reparto y multiplicador de frenada, diferencial), **Combustible**, **Suspensión** (dureza de muelles, tope), **Amortiguadores** (compresión y extensión lenta y rápida) y **Aerodinámica** (altura al suelo, splitter, ángulo de alerón).

![Editor del reglaje y de los parámetros de los neumáticos](images/01-setup-gomme.png)

*Subpestaña Neumáticos: presión, camber y convergencia de cada rueda, con el resumen de vueltas registradas para el reglaje abierto.*

Junto a camber, convergencia y presión, un pequeño icono de rueda inclinada muestra de un vistazo si cada valor está dentro de su ventana configurada, con un color según el caso, en lugar de tener que leer cada número para saberlo.

![Editor de los parámetros de suspensión](images/02-setup-sospensioni.png)

*Subpestaña Suspensión: dureza de muelles y topes para cada rueda.*

![Editor de ayudas electrónicas y frenos](images/03-setup-aiuti.png)

*Subpestaña Electrónica: ayudas a la conducción, reparto de frenada y diferencial.*

Los campos que el juego recalcula por sí mismo — por ejemplo los valores aerodinámicos derivados — son de solo lectura: no se pueden ajustar por el usuario en el archivo original, así que tampoco aquí.

### Guardar, recargar, CSV, PDF

**Guardar cambios** escribe en el archivo `.carsetup` solo los parámetros realmente modificados, pidiendo confirmación del número de cambios antes de aplicarlos; **Recargar** descarta los cambios sin guardar y vuelve a leer el archivo del disco. **Exportar CSV** e **Importar CSV** permiten compartir un reglaje en formato de texto legible, útil para compararlo fuera del programa o para aplicar en bloque valores preparados en otro lugar.

**Exportar PDF** genera una hoja imprimible con todos los valores actuales del reglaje, incluidos los cambios aún no guardados: estos se marcan con un asterisco y una leyenda al pie de página, de modo que la hoja siempre refleja exactamente lo que se ve en pantalla.

**Abrir carpeta** abre el Explorador de archivos en la carpeta del reglaje seleccionado, con el archivo `.carsetup` ya resaltado, para copiarlo, archivarlo o compartirlo sin buscarlo.

> [!WARNING]
> **Copia de seguridad automática**
>
> Si en Configuración está activada la opción "Copia de seguridad antes de escribir un reglaje", cada guardado conserva también una copia del archivo anterior en el historial descrito a continuación.

### Historial y restauración

La subpestaña **Historial** conserva copias byte a byte del reglaje antes y después de cada guardado, además de las instantáneas manuales creadas con **Crear instantánea**. Cada entrada registra fecha, motivo (manual, antes de guardar, después de guardar, antes de restaurar) y una suma SHA-256 para verificar su integridad. **Restaurar** devuelve el archivo a la revisión seleccionada tras pedir confirmación — y tras guardar igualmente una instantánea del estado actual, de modo que una restauración también puede deshacerse. Las copias consecutivas idénticas no se duplican.

Todo ocurre en el disco local: ninguna copia sale del PC.

### Guía y Diario de experimentos

La subpestaña **Guía** propone ajustes para los problemas de conducción más habituales — subviraje o sobreviraje en entrada, a mitad de curva o en salida, inestabilidad en frenada o sobre pianos, sobrecalentamiento de neumáticos, escasa tracción, falta de agarre en curva lenta, inestabilidad a alta velocidad — cada uno con una breve descripción para reconocerlo y una lista de ajustes posibles con la dirección recomendada (aumentar o disminuir).

Al seleccionar uno solo y pulsar **Aplicar seleccionado**, el asistente modifica los campos afectados como un único cambio pendiente y abre automáticamente un experimento en la subpestaña **Diario**: el diario recuerda los valores antes y después, permite añadir una nota de prueba y registrar el resultado una vez probado en pista — **Mejor** mantiene el cambio, mientras que **Igual**, **Peor** y **Abandonar** preparan la restauración de los valores anteriores como cambio pendiente, para guardar explícitamente.

> [!NOTE]
> **Un cambio cada vez**
>
> El diario admite un solo experimento abierto por reglaje: hay que concluirlo — o abandonarlo — antes de iniciar otro. Esto evita mezclar varios ajustes en la misma prueba y perder de vista cuál fue el que realmente funcionó.

### Presiones en frío sugeridas

Cuando el coche tiene configurada una ventana de presión en caliente explícita (en Configuración → Umbrales de diagnóstico), el programa puede proponer una corrección de la presión en frío para cada rueda, calculada a partir de la mediana de la presión en caliente observada en al menos tres vueltas representativas del mismo reglaje. La corrección propuesta nunca supera ±3 psi y, si los datos no son suficientes o la corrección requerida es excesiva, lo indica en lugar de inventar un valor. **Aplicar sugerencias** prepara los nuevos valores como cambios pendientes, para revisar y guardar como cualquier otro cambio.

---

## 6. Pestaña En vivo

Mientras Assetto Corsa Evo está en ejecución, la pestaña En vivo lee su Shared Memory y muestra en tiempo real la sesión, los tiempos, los datos del vehículo, los neumáticos y la electrónica, sin salir del juego. Cuando el juego no está iniciado, la pestaña simplemente espera y el resto del programa sigue funcionando con normalidad: no es un requisito para usar las demás pestañas.

La bandera de carrera activa — verde, amarilla, azul, roja, blanca, negra, a cuadros y otras — se muestra como un icono de color en lugar de tener que leerla solo en el juego, junto con el tiempo que queda antes de que termine la sesión en curso, cuando el juego lo indica.

Sobre los datos en bruto, un panel de **comentarios y sugerencias** compara la vuelta en curso con las anteriores — mejora o pérdida de tiempo, ganancias y pérdidas por sector, velocidad media, uso del freno — en cuanto hay disponible al menos una vuelta de referencia válida. La Shared Memory de ACE solo está disponible en Windows.

Cuando el coche sale del box, o al inicio de una nueva sesión, En vivo compara la electrónica cargada en el coche (TC1, TC2, ABS, mapa motor y reparto de frenada) con los reglajes guardados para el coche y el circuito abiertos en la pestaña Reglaje: si solo uno coincide, la pestaña Reglaje lo selecciona sola, de modo que siempre muestra el reglaje realmente en uso. Si varios reglajes tienen la misma electrónica, la selección no cambia.

---

## 7. Pestaña Comparar

Se eligen dos reglajes — incluso de circuitos distintos — y **Comparar** muestra las diferencias parámetro a parámetro, con la posibilidad de ver solo las diferencias y exportarlas a CSV. Si los dos reglajes son idénticos, el programa lo indica explícitamente en lugar de mostrar una tabla vacía.

![Comparación entre dos reglajes con las diferencias resaltadas](images/04-confronto.png)

*Las diferencias entre los dos reglajes se resaltan fila por fila.*

### Rendimiento A/B observado

Cuando ambos reglajes tienen vueltas de telemetría archivadas en el mismo circuito, el panel **Rendimiento A/B observado** añade a la comparación estática una lectura del rendimiento realmente registrado: número de vueltas, mejor, mediana, percentil 90 y consistencia (MAD) de cada reglaje, la diferencia entre las medianas con un intervalo de confianza del 95%, y un veredicto independiente para el ritmo y para la consistencia — A más rápido, B más rápido, equivalentes, no concluyente o datos insuficientes.

> [!WARNING]
> **Observacional, no causal**
>
> La comparación no controla el clima, el tráfico, la carga de combustible, el desgaste de neumáticos ni el aprendizaje del piloto: indica una asociación observada entre dos reglajes, no una prueba de que uno sea realmente mejor. El programa lo recuerda directamente en la interfaz.

---

## 8. Pestaña Rendimiento

Reúne las estadísticas calculadas a partir del almacén local de telemetría y registros, organizadas en subpestañas.

### Por reglaje, por sesión, por telemetría

![Estadísticas agregadas por reglaje](images/05-risultati-setup.png)

*Subpestaña "Por reglaje": tiempos, presiones, temperaturas y consumo agregados para cada reglaje usado en el coche y circuito seleccionados.*

**Por reglaje** agrega vueltas útiles, tiempo mejor y mediano, presiones en caliente, cuota de la vuelta sobre el tope, temperaturas de frenos y consumo de cada reglaje probado en el coche y circuito elegidos; **Por sesión** muestra el mismo tipo de datos agrupados por sesión de juego; **Por telemetría** abre la comparación animada descrita más abajo.

En la tabla **Por reglaje** los reglajes se ordenan por mejor tiempo y junto a cada tiempo mediano aparece un punto de color: verde si la mediana está dentro del 0,5% de la mejor de la tabla, ámbar hasta el 2%, rojo por encima; gris cuando no hay mediana que comparar. Si falta la telemetría MoTeC de un reglaje o está incompleta, sus tiempos se toman del registro del juego.

### Clasificaciones EVO

El programa importa automáticamente los resultados de entrenamientos, clasificación y carrera publicados por el juego, y muestra, por coche y circuito, piloto, nacionalidad, mejor tiempo, sectores, diferencia con el líder, paradas y penalizaciones. Un interruptor permite incluir también versiones anteriores de EVO, cuando los resultados abarcan más de una actualización del juego.

### Avisos de diagnóstico y umbrales

![Avisos de diagnóstico automáticos](images/06-risultati-segnalazioni.png)

*Los avisos indican qué revisar, con gravedad y valor medido.*

Para cada combinación de reglaje y telemetría disponible, el programa comprueba automáticamente presiones fuera de la ventana configurada, desequilibrios de suspensión, apoyo excesivo sobre el tope, altura mínima al suelo demasiado baja, camber no coherente con las temperaturas de la banda de rodadura, temperaturas de frenos y neumáticos fuera de umbral, y uso excesivo de TC o ABS. Cada aviso indica el área, la gravedad, el valor medido y una sugerencia breve de qué modificar.

Los umbrales de referencia son valores GT3 típicos de partida, no medidos específicamente en Assetto Corsa Evo: se pueden personalizar por coche desde **Umbrales de vehículo...**, o calibrar automáticamente por el programa a partir de las propias vueltas más rápidas con **Calibrar con mis vueltas**. Los umbrales personalizados se exportan e importan en JSON, para compartirlos con otros pilotos sin sobrescribir por descuido lo ya configurado.

### Gráficos

![Gráficos de acelerador, freno y volante a lo largo de la vuelta](images/07-risultati-grafici.png)

*Trazas de acelerador, freno y ángulo de volante a lo largo de la distancia de la vuelta.*

La subpestaña Gráficos cubre, según los datos disponibles: distribución y evolución de los tiempos por vuelta, tiempo frente a una métrica a elegir, comparación por rueda respecto a la ventana de referencia, velocidad y delta acumulado sobre la distancia, acelerador/freno/volante, recorrido de la suspensión y apoyo sobre el tope, mapa del circuito coloreado por velocidad, tendencia de tiempos entre sesiones, predicción del desgaste de neumáticos, superposición de dos vueltas con un mapa de calor del delta a lo largo del trazado y — cuando está disponible la G lateral — delta por microsector y por curva derivados automáticamente de la vuelta.

### Comparación telemétrica animada

![Comparación animada entre una vuelta archivada y telemetría externa](images/09-risultati-telemetria.png)

*La vuelta archivada del reglaje (en azul) comparada con una grabación MoTeC externa, con velocidad, acelerador y freno sincronizados.*

Al elegir una vuelta archivada del reglaje y cargar un archivo MoTeC `.ld` externo — la vuelta de un compañero de equipo, una referencia guardada en otro lugar — la línea de tiempo anima ambos coches sobre el mapa del circuito, sincronizando velocidad, acelerador y freno. El zoom, el desplazamiento y el ajuste automático del circuito ayudan a identificar de dónde proviene una ventaja o desventaja. La forma del trazado se reconstruye a partir de la telemetría de velocidad y guiñada: el grosor de las líneas es solo gráfico y no refleja el ancho real de la pista.

---

## 9. Pestaña Preparación

![Cálculo de combustible y estrategia de paradas para la carrera](images/08-preparazione.png)

*Cálculo automático de vueltas totales, paradas en boxes y carga de combustible a partir del consumo observado.*

A partir del consumo medio y el tiempo por vuelta observados en telemetría para el coche y circuito elegidos, esta pestaña calcula las vueltas totales estimadas, la duración total, el número y momento de las paradas en boxes, y la carga de combustible recomendada para la salida y para la clasificación. La duración de la carrera se establece en minutos o en número de vueltas; el tiempo perdido por parada, la capacidad del depósito y el margen de seguridad de combustible son parámetros ajustables. Si la carga calculada supera la capacidad del depósito, el programa lo señala y propone más paradas. Sin datos de telemetría para esa combinación de coche y circuito, el cálculo no se puede ejecutar: primero hay que hacer un escaneo de telemetría desde la pestaña Rendimiento.

---

## 10. Configuración

![Panel de configuración](images/09-impostazioni.png)

*Carpetas, apariencia, idioma, formato CSV y umbrales de diagnóstico en un único panel.*

### Carpetas

El programa localiza por sí mismo las carpetas de reglajes, registros, telemetría y resultados de sesión del juego; cada una se puede sobrescribir manualmente si no se encuentra o si se desea apuntar a una ubicación distinta. Dejar el campo vacío significa "derivar automáticamente de la carpeta de datos".

### Apariencia e idioma

El tema sigue a Windows de forma predeterminada, o se puede forzar a claro u oscuro. El idioma es automático (del juego, luego del sistema, como se describe en el capítulo 3) o uno de los cinco fijos. También se puede ajustar el tamaño del texto del panel En vivo. El idioma, las carpetas y el tamaño del texto En vivo requieren un reinicio para surtir efecto; el programa lo indica y ofrece reiniciar de inmediato.

### CSV

El separador de campo y el separador decimal usados para importar y exportar CSV: por defecto siguen la configuración regional de Windows, pero se pueden fijar explícitamente para intercambiar archivos con quien use una configuración distinta.

### Análisis y umbrales de diagnóstico

Desde aquí se abren los umbrales de diagnóstico globales y por coche usados por los avisos del capítulo 8, con calibración automática a partir de las propias vueltas y exportación/importación en JSON.

### Actualizaciones

Cuando hay una versión más reciente disponible, aparece un aviso pulsable en la barra de estado, al pie de la ventana principal, que lleva directamente aquí. El botón "Descargar e instalar" descarga el paquete adecuado para la instalación actual (completo o `-net`), verifica la suma SHA256 publicada con la release, luego cierra el programa, instala en modo silencioso y lo reinicia con la nueva versión. Si algo falla, el programa lo indica y ofrece la página de la release en GitHub para descargar el instalador manualmente.

### Otras opciones

"Reabrir la ventana donde se dejó" recuerda la posición y el tamaño de la ventana entre un inicio y otro; "Copia de seguridad antes de escribir un reglaje" activa la instantánea automática antes de guardar descrita en el capítulo 5.

---

## 11. Datos, privacidad y funcionamiento sin conexión

ACE Setup Tool lee los archivos `.carsetup`, los registros del juego, la telemetría MoTeC exportada y los resultados de las sesiones EVO desde las carpetas locales del juego. Interpreta los archivos de reglaje usando tablas índice → valor medidas directamente en el juego, agrega la telemetría por reglaje, coche y circuito, y la archiva en una base de datos SQLite local, en `%LOCALAPPDATA%\AceSetupTool\`.

El programa no implementa su propia telemetría ni transmite reglajes, vueltas, notas o datos de conducción a servidores remotos: todo el procesamiento ocurre en el PC. El tráfico de red previsto es una comprobación periódica, contra las releases de GitHub, de si hay disponible una versión más reciente, más la descarga del instalador cuando se elige actualizar con el botón de Ajustes.

---

## 12. Solución de problemas y soporte

### No hay datos en Rendimiento

Comprobar en Configuración que las carpetas de registros, telemetría y resultados de sesión apunten a las correctas, y luego ejecutar una actualización desde la pestaña Rendimiento: el primer escaneo completo puede tardar unos minutos si hay muchos archivos que leer.

### Un valor no se puede aplicar, o falla el guardado

Algunos parámetros solo existen para ciertos coches, o solo si el juego ya los ha escrito en el archivo original; el programa lo indica en lugar de inventar un valor. Si el guardado falla, el archivo `.carsetup` podría estar abierto o bloqueado por otro programa, incluido el propio juego: cerrarlo y volver a intentarlo.

### Notificar un fallo

Abrir una incidencia en la sección **Issues** del repositorio oficial, indicando la versión de la aplicación (visible en Configuración y en la ventana Acerca de), la versión de Windows y los pasos para reproducir el problema. No adjuntar archivos de telemetría, registros o reglajes que contengan información que no se quiera hacer pública.

---

## 13. Licencia y marcas

ACE Setup Tool es **freeware propietario**: se puede usar de forma gratuita según la licencia y el EULA distribuidos con el programa, pero no es software de código abierto y su código fuente no se distribuye. Todos los derechos sobre el producto, salvo los componentes de terceros, están reservados a Adriano Gastaldello, persona física. Las licencias de los componentes de terceros siguen regidas por sus respectivos titulares y figuran en `THIRD-PARTY-NOTICES.txt`, incluido en el paquete de distribución.

ACE Setup Tool es un proyecto independiente y no oficial. No está afiliado, respaldado ni patrocinado por Kunos Simulazioni ni por el editor de Assetto Corsa EVO. Los nombres de productos y marcas mencionados pertenecen a sus respectivos propietarios.

---

*ACE Setup Tool — Guia del Usuario, version 1.3.0 — Copyright (c) 2026 Adriano Gastaldello.*
