# bot-hosting.net alternativas: ¿qué host conviene para tu bot de Discord, cuánto pagas el primer año y cuándo merece la pena cambiar? (7 opciones comparadas con precios y tabla de planes)

La alternativa a bot-hosting.net depende de dos cosas: cuánta RAM necesita tu bot y cuánta paciencia tienes con las renovaciones manuales. Si tu bot es un proyecto de fin de semana que no pasa de 256 MB, hay hosts gratuitos que no te obligan a entrar cada pocos días a pulsar un botón. Si ya has decidido pagar, el plan Starter de Bot-Hosting.net (1 GB de RAM repartible entre 2 despliegues, 2,29 US$/mes o 22,90 US$/año) sigue siendo el más barato por gigabyte entre los que incluyen panel, bases de datos y copias automáticas.

Ese 1 GB, eso sí, es un pozo compartido: si metes dos bots, cada uno tira de la misma bolsa y no de 1 GB propio. Es el detalle que más decisiones cambia y el que casi ninguna comparativa explica.

> **Elección rápida:** bot pequeño y sin pagar → SillyDev (256 MB, 24/7, sin renovación manual) o Wispbyte (512 MB con controles de actividad). Vas a pagar → el **Starter de Bot-Hosting.net a 2,29 US$/mes** cubre de sobra un bot de moderación, tickets o música ligera; el **Starter+ a 3,39 US$/mes** añade 2 GB, copias cada 15 minutos y 4 despliegues si vas a meter varios bots o una base de datos. 👉 [Ver los planes y precios actuales de Bot-Hosting.net](https://bot-hosting.net/pricing?aff=vipgo)

## Los planes de Bot-Hosting.net y sus precios, uno por uno

La página de precios muestra siete planes, de Free a Enterprise, más un configurador propio. Todos comparten la misma base: contenedores aislados, sin suspensión por inactividad, reinicio automático tras una caída, gestor de archivos, SFTP, despliegue desde GitHub, bases de datos con un clic (MySQL, PostgreSQL, MongoDB o Redis), variables de entorno, puertos personalizados e IP estática.

| Plan | RAM / CPU | Disco y despliegues | Copias de seguridad | Precio (sin impuestos) | Contratar |
| --- | --- | --- | --- | --- | --- |
| **Free** | 256 MB / 25 % | 512 MB · 1 despliegue | Cada 1 h, 24 h de historial | 0 US$, sin tarjeta; renovación manual cada 4 días | [Empezar gratis](https://bot-hosting.net/pricing?aff=vipgo) |
| **Starter** | 1 GB / 50 % | 5 GB · 2 despliegues | Cada 15 min, 3 días de historial | 2,29 US$/mes · 22,90 US$/año | [Ver Starter en la página de precios](https://bot-hosting.net/pricing?aff=vipgo) |
| **Starter+** | 2 GB / 100 % | 8 GB · 4 despliegues | Cada 15 min, 7 días de historial | 3,39 US$/mes · 33,90 US$/año | [Abrir Starter+](https://bot-hosting.net/start?tier=starter_plus&interval=month&aff=vipgo) |
| **Pro** | 8 GB / 250 % | 25 GB · 12 despliegues | Cada 1 min, 30 días de historial | 8,99 US$/mes · 89,90 US$/año | [Ver Pro en la página de precios](https://bot-hosting.net/pricing?aff=vipgo) |
| **Advanced** | 4 GB | Escalón intermedio entre Starter+ y Pro | Por encima del Starter+ | Publicado en la página de precios según ciclo | [Consultar Advanced](https://bot-hosting.net/pricing?aff=vipgo) |
| **Enterprise** | 20 GB | Flotas grandes, varios proyectos | Hasta 90 días de historial | Publicado en la página de precios según ciclo | [Consultar Enterprise](https://bot-hosting.net/pricing?aff=vipgo) |
| **Custom** | La que elijas | Memoria al precio por GB de Enterprise, más CPU, disco y despliegues aparte | Hasta 90 días | Se factura según configuración, prorrateado | [Configurar un plan a medida](https://bot-hosting.net/pricing?aff=vipgo) |

Tres cosas de esa tabla que cambian el cálculo:

**Los precios no llevan IVA.** El impuesto de tu país se suma al pagar. Un plan de 2,29 US$ no cuesta 2,29 US$ en la tarjeta si estás en la UE.

**El anual equivale a 10 meses.** Pagas 10 y usas 12. En el Starter son 22,90 US$ frente a 27,48 US$ pagando mes a mes; en el Starter+ 33,90 frente a 40,68; en el Pro 89,90 frente a 107,88. La tarifa anual publicada es la que se renueva cada año si mantienes el plan.

**El plan gratuito se renueva a mano cada cuatro días.** Sin tarjeta, sin letra pequeña escondida, pero con esa tarea pendiente. Si te olvidas, el proyecto entra en un periodo de gracia y acaba suspendido.

## Por qué la gente busca alternativas a bot-hosting.net

Cuatro motivos reales, y solo uno tiene que ver con el precio.

**La renovación de cuatro días.** El plan gratuito es de verdad gratuito y no pide tarjeta, pero exige entrar al panel cada cuatro días. Para un bot de un servidor de amigos que usas a diario, es un trámite. Para un bot de producción, es un riesgo.

**El plan gratuito muestra anuncios y admite un solo despliegue.** Los planes de pago los quitan, pero si tu idea era alojar tres bots gratis en la misma cuenta, no cabe.

**No eliges región.** La plataforma coloca tu proyecto en la UE o en EE. UU. de forma automática; si necesitas una región concreta garantizada, hay que hablarlo antes de contratar. Para un bot de Discord la latencia importa poco, para una API que consume tu web importa más.

**La política de reembolso es corta.** Reembolso completo dentro de las 24 horas siguientes al pago, más el derecho de desistimiento de 14 días que ampara a los consumidores de la UE. Comparado con los 72 horas de garantía que ofrecen algunos competidores, es un margen estrecho para probar con calma.

Ninguno de los cuatro es un defecto grave. Son límites, y cada uno tiene un proveedor que los cubre mejor.

## Las 7 alternativas que merecen la pena, comparadas

Aquí van las opciones que aparecen una y otra vez en las comparativas de finales de 2026, con lo que publica cada una. Precios tal y como los muestra cada proveedor; unos incluyen IVA y otros no, y eso se nota en la comparación.

| Proveedor | Plan gratuito | Plan de pago más barato | En qué se diferencia | Límite a tener en cuenta |
| --- | --- | --- | --- | --- |
| **SillyDev** | 256 MB / 25 % CPU / 1 GB disco, 24/7 sin renovación manual | Escalado de pago | Es de los pocos gratuitos que no te obliga a pulsar nada cada pocos días | 256 MB se llenan rápido con audio o caché; infraestructura indie, guarda tu código en GitHub |
| **Wispbyte** | 512 MB con controles de actividad periódicos | Unos 5–10 €/año | Planes anuales muy baratos y panel propio | En los planes anuales baratos no esperes soporte con acompañamiento |
| **discordbothost** | 256 MB / 1 GB disco, renovación cada 7 días | 0,99 US$/mes por 512 MB y 2 GB | Despliegue desde repositorio público de GitHub incluido en el plan gratuito | El Starter tiene menos RAM que el Starter de Bot-Hosting.net; repos privados solo en pago |
| **FadeHost** | 1 bot de 256 MB, sin renovación | 2 US$/mes por 1 GB, 1 vCPU y 5 GB | El gratuito no caduca | Las copias de seguridad son un extra de pago (1 US$/bot al mes) |
| **Lunafy** | 256 MB / 50 % CPU / 512 MB, renovación cada 7 días | Desde 1 €/mes | Más CPU que la media en el plan gratuito | 512 MB de disco es justo si tu bot guarda datos |
| **Sparked Host** | Sin plan gratuito permanente | 1 US$/mes por 512 MB, 0,5 vCPU y 5 GB | El más barato para un único bot pequeño | El plan Basic no está gestionado y las copias se pagan aparte (3 espacios por 1 US$/mes) |
| **PebbleHost** | Sin plan gratuito | 3 US$/mes por 1 GB | MySQL incluido, copias automáticas de 7 días y varios bots de Node.js o Python en el mismo plan | Precio de entrada más alto que el Starter de Bot-Hosting.net |

Fuera de esa tabla quedan tres casos que no son «hosts de bots» pero resuelven el problema igual de bien. **Railway** (5 US$/mes en el plan Hobby) tiene sentido si tu bot ya convive con un panel web o una API y compartes base de datos; se factura por consumo, así que añadir una base gestionada puede llevarte a la franja de 7–12 US$/mes. Un **VPS de Hetzner** (CX23, unos 6,49 US$/mes más la IPv4) tiene sentido cuando acumulas cuatro o más bots, Lavalink y una base de datos: 2 vCPU y 4 GB de RAM dan para todo eso, a cambio de administrar tú el sistema, el cortafuegos y las copias. Y si lo que buscas es un host con región elegible y factura con IVA incluido, hay proveedores europeos desde 0,50–0,99 €/mes por 512 MB, con la contrapartida de menos RAM por euro.

## Cuánto cuesta de verdad: primer año, segundo y tercero

Los planes de Bot-Hosting.net se renuevan a la tarifa publicada, así que la proyección es sencilla. Cifras sin impuestos.

- **Starter:** 22,90 US$ el primer año, 22,90 el segundo y 22,90 el tercero. Total a tres años: 68,70 US$.
- **Starter+:** 33,90 al año. Total a tres años: 101,70 US$.
- **Pro:** 89,90 al año. Total a tres años: 269,70 US$.

Comparado con pagar mes a mes, el anual te ahorra 4,58 US$ al año en el Starter, 6,78 en el Starter+ y 17,98 en el Pro. Sobre el papel el ahorro es modesto; sobre el bolsillo, el Starter+ anual sale a 2,82 US$/mes, por debajo del precio mensual del Starter.

Ahora el IVA. Si estás en España, ese 21 % se añade en el checkout: el Starter+ anual pasa de 33,90 a unos 41 US$ equivalentes en tu moneda. Es la razón por la que comparar el precio de Bot-Hosting.net (sin impuestos) con el de un host que anuncia precio con IVA incluido te da una impresión equivocada en ambos sentidos.

La otra partida que casi nadie mete en el cálculo son las copias. Aquí vienen incluidas, con historial de 24 horas en el plan gratuito, 3 días en el Starter, 7 en el Starter+ y 30 en el Pro. En Sparked Host son un extra de 1 US$/mes, y en FadeHost 1 US$/bot al mes. Si tu bot guarda configuración de servidores, esa diferencia mensual se acumula.

👉 [Comparar Starter y Starter+ con el precio final en la página de precios](https://bot-hosting.net/pricing?aff=vipgo)

## Qué plan elegir según lo que vayas a alojar

**Un bot de moderación, tickets o utilidades en un servidor pequeño.** Starter, 2,29 US$/mes. La mayoría de bots de discord.js o discord.py no pasan de 100 MB de RAM en uso normal. Si además quieres copias cada 15 minutos y sitio para un segundo bot con su propia base de datos, Starter+.

**Tres o cuatro bots, algunos con base de datos.** Starter+ (2 GB, 4 despliegues) o Pro si esperas picos. Ojo con el pozo compartido: en el Starter+, 2 GB entre 4 despliegues son 512 MB de media por bot.

**Un bot de música con Lavalink.** Pro o superior. Lavalink solo ya se come varios cientos de megabytes, y el plan gratuito de 256 MB no llega. Bot-Hosting.net ofrece Lavalink como servicio de un clic, lo que evita montarlo a mano.

**Solo estás probando o es un bot de broma para diez amigos.** El plan Free sobra, con la renovación de cuatro días apuntada en el calendario. Si eso te parece demasiado, SillyDev o FadeHost te quitan la tarea de encima.

**Tu bot es Java, Rust, C++ o PHP.** Bot-Hosting.net cubre esos runtimes, junto con Node, Python, Go, Lua y Bun. Muchos hosts centrados en discord.js solo aceptan Node y Python.

## Los detalles que solo aparecen en la letra pequeña

**Tu código no es una copia de seguridad.** La propia compañía lo recuerda en sus respuestas públicas: bajo sus términos, cada usuario mantiene sus propios archivos y copias. Las copias automáticas del panel sirven para revertir un cambio, no para sustituir un repositorio en GitHub.

**Existe un periodo de gracia antes de suspender un proyecto por impago o falta de renovación.** No es un corte inmediato, pero tampoco indefinido. Si tu bot gratuito se queda suspendido un viernes, no cuentes con recuperarlo el lunes sin margen.

**El reembolso completo caduca a las 24 horas.** Después quedan los 14 días de desistimiento para consumidores de la UE, con las condiciones habituales de ese derecho. Prueba el plan en la primera hora, no en la primera semana.

**Los recursos son una bolsa común.** RAM, CPU y almacenamiento se reparten entre todos los despliegues del plan. Un bot que se desboca puede dejar sin aire a los demás del mismo plan.

**La región no se elige en el checkout.** Si la latencia o la ubicación te importan por cumplimiento normativo, pregunta antes.

**El plan gratuito lleva anuncios.** No afecta al funcionamiento del bot, pero está ahí.

## Cómo migrar tu bot sin perder la configuración

El proceso es el mismo vengas de donde vengas, y hay un truco que evita el paso más molesto: si pegas el mismo token del bot, tus servidores no tienen que volver a invitarlo. El bot sigue siendo el mismo; solo cambia de máquina.

1. Descarga el proyecto completo desde tu host actual, o asegúrate de que está en un repositorio de Git.
2. Exporta la base de datos si usabas SQLite (el archivo `.db`) o haz un dump si era MySQL, PostgreSQL o MongoDB.
3. En Bot-Hosting.net, conecta el repositorio de GitHub o sube un ZIP. El panel detecta el runtime y construye solo.
4. Pega el token en una variable de entorno, nunca dentro del código.
5. Importa la base de datos y sube el archivo SQLite a la carpeta `/data` si tu bot guarda ahí.
6. Arranca el bot nuevo con el proceso antiguo parado. Dos instancias con el mismo token se pisan.
7. Prueba un comando y una escritura en base de datos antes de cancelar el host viejo. Guarda los archivos del anterior hasta que el nuevo lleve 48 horas estable.

El panel incluye un botón de IA que lee la consola y explica por qué un bot no arranca, útil cuando el fallo es un intent privilegiado sin activar o un token caducado.

## Preguntas frecuentes

**¿Bot-Hosting.net es realmente gratis?**
Sí, con 256 MB de RAM, 25 % de CPU, 512 MB de disco y un despliegue, sin tarjeta. La contrapartida es la renovación manual cada cuatro días y los anuncios en el panel.

**¿Puedo cambiar de plan más adelante?**
Sí, desde el panel y en cualquier momento. Los recursos se recalculan sobre los despliegues que ya tienes.

**¿Los precios incluyen impuestos?**
No. El IVA de tu país se añade al pagar. Tenlo en cuenta si comparas con hosts que anuncian precio con IVA incluido.

**¿Sirve para un bot de música?**
Sí, con Lavalink como servicio de un clic y suficiente RAM: el plan gratuito no llega, el Starter+ es el mínimo razonable y el Pro es lo cómodo. Recuerda que las plataformas de origen cambian sus reglas y pueden bloquear bots de música; eso ningún host lo arregla.

**¿Puedo elegir la región del servidor?**
No en el checkout. La asignación es automática entre UE y EE. UU.; si necesitas una región garantizada, hay que consultarlo antes de contratar.

**¿Qué pasa si no renuevo el plan gratuito a tiempo?**
El proyecto entra en un periodo de gracia y después se suspende. Mantén el código en GitHub para poder relanzarlo en cualquier sitio.

**¿Merece la pena para un solo bot grande?**
Depende del tamaño. Hasta 8 GB, el Pro sale más barato que un VPS equivalente en precio y en tiempo de administración. A partir de ahí, o si compartes máquina con una web, un VPS propio empieza a compensar.

## La decisión, en dos líneas

Si tu bot consume menos de 256 MB y no quieres pagar, elige un gratuito sin renovación manual (SillyDev, FadeHost) y guarda el código en GitHub. Si vas a pagar por un bot de Discord normal, el **Starter a 2,29 US$/mes** cubre el 90 % de los casos; sube al **Starter+ a 3,39 US$/mes** solo si necesitas un segundo o tercer despliegue, copias cada 15 minutos o una base de datos propia.

Antes de contratar, confirma dos cosas en la página de precios: el importe con el IVA de tu país aplicado en el checkout y si el plan que eliges incluye el número de despliegues que necesitas, porque la RAM es una bolsa compartida y no una asignación por bot. Y si vas a probar, hazlo dentro de las primeras 24 horas: el reembolso completo caduca ahí.

👉 [Empezar con el plan gratuito o pasar al Starter desde la página de precios](https://bot-hosting.net/pricing?aff=vipgo)
