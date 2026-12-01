# Changelog

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/).
Versionado según [SemVer](https://semver.org/lang/es/).

## [1.3.0] — sin publicar

### Mapa

- **El mapa viaja en la app y anda sin señal.** Las calles de Gran
  Resistencia y Corrientes, hasta el último pasaje, van adentro de la app
  (~5 MB, datos de OpenStreetMap). Antes se bajaban de los servidores de
  OSM tile por tile: sin señal el mapa quedaba gris, cada vistazo gastaba
  datos, y esos servidores no permiten que una app dependa de ellos. De
  noche tiene su propia paleta oscura en vez de los colores invertidos.
  Los colores son propios: verdes y agua apagados para que el color de cada
  línea sea lo que más se ve, y calles con borde para leerlas al sol. Si
  el archivo no se pudiera leer, vuelve al mapa por red de siempre.

### Cómo llego

- **Sin señal, igual arma el viaje.** Con conexión, la app deja guardada la
  red entera (se renueva cada tres días); si después el servidor no
  contesta, calcula el viaje en el teléfono con el mismo método, y lo dice:
  "Sin conexión: lo calculamos con los recorridos guardados". Comparado
  contra el servidor sobre 300 viajes al azar, da los mismos tiempos en
  los 300. Necesita la migración 0021; sin ella, la app sigue como antes.
- **El planificador cuenta los metros del colectivo, no solo las paradas**
  (migración 0018, en el servidor: vale también para la 1.2 ya instalada).
  Antes, un minuto por parada; en el puente, donde hay casi 10 km entre una
  parada y otra, el 904 parecía más rápido de lo que es. Ahora es medio
  minuto por parada más los metros a 27 km/h. Medido sobre 300 viajes al
  azar: cambia la primera opción en 35, con 130 m menos de colectivo y 38 m
  menos de caminata en promedio.

### Datos

- **La 102A y la 106A de Corrientes, con el recorrido que tienen desde
  agosto** (migración 0019, en el servidor: vale también para la 1.2 ya
  instalada). Cambiaron el 12/8/2026 y el portal de datos abiertos de la
  Municipalidad nunca se actualizó, así que la app mostraba recorridos que
  ya no existen. Los trazados nuevos salen de las calles que publicaron El
  Litoral y ERSA, ruteadas sobre OpenStreetMap y revisadas calle por calle
  por alguien que conoce la zona. Viven en
  `tools/data/corrientes_correcciones.json`, y el importador los aplica
  encima del portal: regenerar el seed no los pierde.

### Tarifas

- **Corrientes capital muestra su boleto: $1.890**, vigente desde noviembre
  de 2025 (Ordenanza 7658, publicado por la Municipalidad). Hasta acá decía
  que no lo sabíamos. La de Gran Resistencia ahora cita la fuente oficial,
  el Gobierno del Chaco.

### Recorridos

- **Cada recorrido dice hacia dónde va.** La lista de una línea decía
  "Ramal A · Ida" y abajo "Ida: Barrio 17 de Octubre → Hipermercado
  Libertad"; alguien que la vio preguntó cómo se leía. Ahora dice "Hacia
  Hipermercado Libertad" y abajo "Desde Barrio 17 de Octubre · Ramal A", con
  "¿Para dónde vas? Tocá uno para verlo en el mapa." arriba. El ramal solo
  aparece si la línea tiene más de uno. Lo mismo en las líneas de una
  parada, en los pasos del viaje y en el cartel de arriba del mapa.
- **El 904B, el 904C, Colonia Benítez, la 101 y la 106D también dicen
  hacia dónde van** (migración 0020, en el servidor). Sus nombres no tenían
  destino y quedaban en "Ida/Vuelta". El sentido salió de dónde están la
  primera y la última parada, no del nombre: la "Ida" del 904B va de
  Corrientes a Resistencia, al revés que la del 904A.

### Buscador

- **"Casa" y "Trabajo o facu" a un toque**, arriba del buscador. La primera
  vez el botón pide buscar el lugar (calle y altura, esquina o lugar) y lo
  guarda; después, un toque arma el viaje. Eligiendo de dónde salís, sale
  desde ahí. Manteniéndolo apretado se cambia o se quita. Se guarda solo en
  el teléfono, y la política de privacidad lo dice.
- **Los lugares también se encuentran por como les dice la gente.** "utn"
  encuentra la facultad (antes salía la calle Gutnisky), "unne" los campus
  (antes, bibliotecas), "facultad" la UTN y los campus (antes, bibliotecas y
  la calle Facundo) y "terminal" las dos terminales de ómnibus primero. Los
  apodos están en `place_aliases.dart`, y un test verifica que cada uno
  apunte a un lugar que existe en los datos.
- **"chango más" encuentra el Changomás, y "gala y convenciones" el Gala.**
  Lo reportó una usuaria. Si lo escrito no aparece tal cual, se prueba con
  las palabras juntas y, por último, palabra por palabra en cualquier orden,
  sin contar las letras sueltas como la "y". Los artículos siguen contando:
  "el hiper" no busca "hiper".
- **Hoteles, salones de eventos, centros de convenciones y casinos** ahora
  están entre los lugares (60 nuevos, con datos de OSM de noviembre).

### Diagnóstico

- **"Enviar diagnóstico", sin rastreadores.** Tocando "Ruta Libre" arriba del
  mapa se abre una hoja con la versión, la web, la política de privacidad y
  el botón para mandarnos el registro de la app. El registro guarda en el
  teléfono los últimos 200 eventos: alarma armada o desarmada, servicio de
  viaje iniciado o rechazado por Android, pantalla prendida, alarma sonó,
  permisos de ubicación y errores. **Nunca la ubicación**: cualquier número
  con pinta de coordenada se borra antes de guardarse, y hay tests que lo
  prueban. Sale del teléfono solo si la persona lo comparte, y se borra con
  "Borrar registro". Sirve para entender un "no me sonó la alarma" sin
  Crashlytics ni nada parecido.

## [1.2.0] — 2026-10-14

### Cómo llego

- **Transbordo caminando.** Si para cambiar de colectivo hay que bajarse y
  caminar hasta otra parada (hasta 250 m), el planificador lo arma y dice
  cuánto: "Caminás 46 m y te cambiás a la 904A en …". Es lo que conecta el 904
  con las líneas urbanas de Corrientes. Medido sobre 300 viajes al azar:
  resuelve 58 que antes daban "no hay", y no pierde ninguno. En el mapa, la
  caminata entre las dos paradas va punteada. Necesita la migración 0015
  (`plan_trip_v2`); sin ella, la app usa el planificador de antes.
- **Los viajes se ordenan por lo que tardan**, no por lo que se camina
  (migración 0017, en el servidor: vale también para la 1.2 ya instalada).
  Del centro de Corrientes a la Terminal de Resistencia, la primera opción
  mandaba a tomar la 101 para el lado contrario y volver en el 904A: 89
  paradas. Ahora es el 904B y la 110, 46. Y nunca más dos 904 seguidos, que
  era cruzar el río y volver.
- La vuelta del 904A, del 206 y del Tirol decían el mismo "desde → hasta"
  que su ida. Ahora dicen hacia dónde van.

### Avisos

- **Paros y desvíos arriba del mapa.** Un cartel corto que se toca para ver
  el detalle y se cierra con la X. Se cargan a mano desde Supabase
  (`docs/avisos.md`) y vencen solos. Sin conexión no se muestran: un aviso
  viejo, de memoria, es peor que ninguno. Necesita la migración 0016.

### Alarma

- **El interruptor dice que suena con la pantalla apagada**, ahora que la
  prueba del emulador lo verificó (`docs/alarma-pantalla-apagada.md`). Hasta
  acá decía "Necesita la app abierta".

### Datos

- **Paradas de Corrientes con nombre de esquina**: 1349 de 1357, sacadas del
  callejero de OpenStreetMap.
- **Gran Resistencia**: las paradas cargadas en OSM con nombres que no ubican
  ("Parada de colectivo", "Línea 8 y 104") pasan a nombrarse por su esquina.

## [1.1.0] — 2026-10-13

- La notificación del viaje no aparecía en Android 13 o más nuevo: ahora se
  pide el permiso al armar la alarma.
- Las paradas de Corrientes capital se dibujaban dos veces en el mapa.
- La app vuelve a bajar las paradas al actualizarse, para que aparezcan las
  de Corrientes.

## [1.0.0] — 2026-10-09

Primera versión. Transporte público del **Gran Resistencia** (Chaco) y
**Corrientes capital**, con datos reales, sin publicidad y sin cuenta.

### Mapa y recorridos

- Mapa de OpenStreetMap con el crédito de la licencia ODbL siempre visible.
- **Si las calles del mapa no cargan, la app lo dice.** Hallazgo de la prueba
  cerrada: un tester vio el mapa en blanco, sin calles ni paradas, y la app no
  daba ninguna explicación — parecía rota. Los tiles de OSM son lo único de la
  pantalla que necesita red sí o sí, así que ahora, cuando no llegan, aparece
  un cartel que dice eso y aclara que lo que ya está bajado sigue andando. Se
  va solo apenas entra un tile.
- **Modo oscuro de verdad, mapa incluido**: con el teléfono en modo oscuro,
  también las calles se oscurecen —los mismos tiles de OSM invertidos—, así
  que el mapa no encandila de noche en la parada.
- **Las paradas se ven de entrada**, sin pedir el GPS ni elegir una línea: el
  mapa nunca arranca vacío.
- Trazado de cada recorrido con halo blanco, para que se lea sobre calles
  claras y oscuras, y encuadre automático al elegirlo.
- Paradas como pines tocables, con las **cabeceras marcadas** y
  descongestionado por zoom: encuadrado entero se ven ~15 de las 47 de un
  recorrido, y todas a partir del zoom 16. Nada se pierde, se acerca y aparecen.
- **Las 254 paradas de Corrientes capital**, con su esquina y las 22 líneas que
  paran en cada una. Se dibujan con un marcador **hueco**, distinto del de las
  del Gran Resistencia, porque hacen algo distinto: abren una hoja corta que
  dice qué líneas paran ahí y de dónde sale el dato. No entran al
  planificador —la cobertura de OSM es muy despareja: la 104 tiene una parada
  cada 61 m y la 101 tiene una sola en doce kilómetros— y verse iguales haría
  leer esa diferencia como un bug.

### Buscar

- **Buscador de líneas** por número, barrio o **destino**, ignorando tildes:
  "peron" encuentra "Barrio Perón".
- Líneas agrupadas por red: Gran Resistencia, Interurbano Chaco,
  Chaco ↔ Corrientes y Corrientes capital.
- **Buscador de destino** sobre una copia local de las 1474 paradas: responde
  por tecla y **funciona sin señal**, que es donde se usa.
- **Las calles también se buscan**, rotuladas por localidad: "san juan"
  ofrece la San Juan de Barranqueras Y la del centro de Resistencia, que no
  son la misma calle (~2900 calles de OSM en el mismo asset de lugares).
  Elegir una como destino no adivina el punto: el mapa vuela a la calle y el
  lugar exacto lo marcás vos tocando.
- **Las ALTURAS también: "9 de Julio 1260" cae en la cuadra real.** El área
  tiene ~58.000 números de puerta mapeados en OpenStreetMap (importes
  catastrales) y la app los trae en su propio asset — que se carga recién
  cuando alguien escribe un número: quien nunca lo hace, nunca lo paga. Si
  el número justo no está mapeado, se ofrece **el mapeado más cercano con SU
  número** ("San Juan 5249") y un cartel que lo dice: disfrazar el 5249 de
  5240 sería mentir la dirección, e interpolar sería inventarla. Y si esa
  calle no tiene números, quedan las esquinas y la calle entera con el mapa
  para marcar — también con su cartel. Nunca "nada coincide" para una
  dirección real.

### Viajes

- **"¿Cómo llego?"**: de dónde estás a dónde vas, con viajes directos y de un
  transbordo. Sin transbordos la respuesta sería "no hay" 6 de cada 10 veces.
- **El 904 solo aparece para cruzar el río.** Hallazgo de la prueba
  cerrada: el 904 no levanta gente para viajes dentro del Chaco ("de
  Barranqueras a Resistencia centro no deja subir"), pero sus paradas del
  lado Chaco eran paradas como cualquiera y el planificador lo ofrecía.
  Ahora un tramo en el 904 solo vale si la subida y la bajada quedan en
  orillas distintas — también como parte de un transbordo, así que "un
  urbano hasta Barranqueras y ahí el 904 a Corrientes" sigue apareciendo.
  El río es el meridiano -58.86, que sale de los datos: cae en el agua,
  entre la cabecera del puente del lado Chaco y la primera parada de
  Corrientes. Es del servidor (migración 0012): no hace falta una versión
  nueva de la app.
- **Cuando ningún colectivo te deja cerca, te dice cuál te ACERCA.** Un destino
  en los barrios de Corrientes terminaba en "no encontramos cómo llegar",
  aunque el 904 cruza el puente. Ahora aparece el colectivo que más te
  acerca —un viaje real, que se puede iniciar— y aparte el último tramo:
  la línea urbana que para cerca de donde te bajás Y de tu destino, según
  las paradas de Corrientes en OpenStreetMap, con el aviso de que el
  recorrido exacto no está en ningún dato y hay que confirmarlo con el
  chofer. Si no hay paradas cargadas cerca, lo dice así en vez de callarse.
- Una opción por línea, no por ramal: el pasajero piensa en "la 9".
- El destino es **cualquier punto del mapa**, no solo una parada.
- **El origen no es solo el GPS**: se elige a mano escribiendo el lugar, y se
  puede cambiar sin empezar de nuevo. Así se planifica un viaje desde el
  sillón la noche anterior, y la app contesta igual en un teléfono al que se
  le negó el permiso de ubicación — antes eso terminaba en un cartel de error
  y la pregunta principal quedaba sin respuesta.
- **"Iniciar viaje"**: la guía paso a paso, un paso por pantalla y grande, para
  leerla parada en la vereda con el colectivo viniendo. Caminá hasta tal
  parada, tomá la 3, viajá 14 paradas, bajate, caminá hasta tu destino,
  llegaste. El mapa se mueve a donde hay que mirar en cada paso.
  **No dice minutos**: no sabemos a qué velocidad anda el colectivo, y un
  número ahí hace que alguien se baje antes de tiempo. Los pasos se avanzan a
  mano, no con el GPS: un paso que salta cuando no correspondía es peor que
  ninguno.
- **"Faltan 3 paradas para bajarte", en vivo.** Con la guía abierta, la app
  sigue tu posición y la cuenta contra las paradas en orden del recorrido: es
  geometría, no un horario inventado. Cuando queda una parada —o menos de 250
  metros— el renglón se enciende y el teléfono **vibra una vez**: se acabó
  viajar pegado a la ventanilla contando esquinas. En las caminatas dice los
  metros que faltan, y tu punto azul avanza por el trazado. Tres reglas
  honestas: si no hay GPS no se muestra nada (la guía funciona igual que
  siempre), si tu posición no cae en el tramo el contador **se calla** en vez
  de adivinar, y el seguimiento **muere solo** al cerrar la guía — nunca corre
  de fondo.
- **Alarma "avisame para bajar", por si te dormís.** Pasa de verdad: uno se
  duerme arriba del colectivo y se despierta en la terminal. Con la guía
  andando y el contador en vivo, un interruptor arma la alarma y, **dos
  paradas antes de la tuya** —a quien hay que
  despertar no le alcanza el aviso de una parada: entre abrir los ojos y
  juntar las cosas, "muy justo", dijo la prueba de campo—, suena **el tono
  de alarma del sistema en loop por el canal de alarmas** —o sea, aunque el
  teléfono esté en silencio, que arriba del colectivo es exactamente cuándo
  hace falta— con vibración sostenida y la pantalla entera pidiendo bajarse.
  Solo la apaga el botón: una alarma que se apaga rozándola medio dormido no
  despertó a nadie. Es opt-in por viaje y queda armada en los transbordos
  (hay que bajarse dos veces).
  Su límite honesto: **necesita la app abierta.** Con la pantalla apagada
  todavía no suena.
- **Media obra hecha para sacarle ese límite.** Mientras la alarma está
  armada corre un servicio en primer plano —con su notificación fija, que es
  el trato de Android— que mantiene el proceso vivo y el GPS llegando. Eso
  está probado y funciona. **Pero no alcanza**: la decisión de sonar vive del
  lado de Flutter, que con la pantalla apagada deja de dibujar y por lo tanto
  de pensar, así que la alarma espera a que enciendas la pantalla. Se midió
  en emulador y quedó documentado en `docs/alarma-pantalla-apagada.md` con el
  plan para terminarlo. Por eso la app y la ficha siguen diciendo que
  necesita la app abierta: es lo que es hoy.
- **La cámara te sigue durante el viaje, al zoom de cada paso** — y te
  suelta apenas tocás. Al iniciar te enfoca al instante (el origen del viaje
  sos vos, sin esperar al GPS); caminando el zoom se mete hasta los metros
  —la vereda, la esquina que viene— y arriba del colectivo se abre a las
  cuadras. Cada fix corre la cámara detrás tuyo con el contador a la vista.
  Arrastrar o pinzar el mapa apaga el seguimiento EN EL ACTO —la cámara
  nunca le pelea el mapa al dedo— y un
  botón lo vuelve a prender. Cada viaje nuevo arranca siguiendo: haber
  corrido la cámara en un viaje no es una preferencia para el siguiente.
- El mapa dibuja **el camino que hacés vos**, recortado entre la parada donde
  subís y la donde bajás, no el recorrido entero de la línea. El corte es en la
  parada exacta, proyectada sobre el trazado: en una avenida recta los
  vértices del mapa están a cuadras entre sí, y cortar en el más cercano
  hacía que la línea arrancara antes de la parada.
- **Iniciar viaje suena y vibra**: dos notas cortas que suben —un sonido
  propio de la app, generado por código, no el del sistema que en muchos
  teléfonos es feo— y un toque de vibración, para saber que el botón agarró
  antes de guardar el teléfono. Respeta el modo silencio.
- **Siempre hay salida**: con un viaje elegido, una ✕ en el panel sale del
  "¿cómo llego?", y el ATRÁS del teléfono desanda un paso por vez (viaje →
  lista de opciones → mapa) en vez de cerrar la app. Con la guía andando,
  atrás no la corta —un roce en el bolsillo no puede perder el viaje—: avisa
  que se sale con "Terminar".
- Al elegir el destino el mapa **se acerca a él** antes de ofrecer los viajes:
  uno eligió un nombre de una lista, y verlo en su cuadra es lo que confirma
  que era ese.
- **Elegido el viaje, el panel de abajo lo resume y lo arranca**: qué
  colectivo(s), dónde subís, dónde bajás, cuántas paradas y cuánto a pie —
  con "Iniciar viaje" GRANDE abajo al medio y "ver otras opciones" a un
  toque. Antes quedaba el mapa pelado con un botón chico a un costado: el
  momento del "dale, empezá" era el más mudo de la app ("podría parecer
  bug", dijo la prueba de campo — tenía razón).
- **Compartir el viaje** por donde sea, con enlace al destino en OpenStreetMap.
- **"¿Y para volver?"**: un toque invierte origen y destino y la lista de
  viajes se recalcula sola. La vuelta puede ser otro colectivo —o el mismo por
  otra calle— y por eso no alcanza con leer la ida al revés.
- **Cartel para el chofer**: esperando el colectivo (y en el transbordo), un
  botón llena la pantalla con el número de la línea en su color. De noche, en
  una parada mal iluminada, la pantalla del teléfono es la superficie más
  brillante de la vereda — y una mano levantada no dice a cuál de los tres
  que vienen le estás haciendo señas.
- **El viaje sobrevive a cerrar la app.** Si Android mata la app —o se apaga
  el teléfono— con la guía andando, al reabrir aparece "Tenías un viaje en
  curso · Retomar": el viaje entero se levanta del teléfono, sin volver a
  consultar a la base y sin señal. Se ofrece hasta tres horas después —ningún
  viaje del Gran Resistencia dura más— y retomar es una decisión tuya, nunca
  automática: la app no puede saber si seguís arriba del colectivo.

### Paradas

- **"¿Qué colectivos pasan por acá?"** tocando cualquier parada.
- **"A cuánto llego caminando"** desde tu ubicación, con distancia y tiempo
  estimado.
- **"¿Cómo llego acá?"** para planificar el viaje hasta esa parada.
- **"¿Ya no existe, o está en otra esquina?"**: un enlace al nodo de la parada
  en OpenStreetMap. Es la única forma real de arreglar una parada que se
  levantó y el mapa todavía dibuja: ningún dato nuestro la distingue de una
  vigente, así que se dice de dónde sale y se deja el camino abierto para
  corregirla. También en las paradas de Corrientes, donde pesa más porque no
  las cruza ningún recorrido nuestro.
- **Cerca mío** por GPS, con la distancia real calculada en el servidor.

### Horarios

- Por tipo de día, con los **feriados argentinos** resueltos solos (incluye los
  movibles por computus) y la próxima salida resaltada, refrescada por minuto.
- **Cartel de "sin confirmar"**: los horarios se transcriben de lo que publican
  las empresas y no están verificados con ellas.
- Cargados los de la **904A** (Terminal Resistencia ↔ Campus UNNE Corrientes).
  El resto de las líneas todavía no tiene horarios: no hay fuente pública.
- **"Cada cuánto pasa"** en los tres ramales del 904, con la norma al lado: el
  pliego que rige el permiso de la línea fija un servicio cada 50 a 100 minutos
  en el ramal A, cada 10 a 12 en el B y cada 12 a 15 en el C, en hora pico.
  Es lo único oficial que existe sobre cuándo pasa el colectivo, y se muestra
  por lo que es: **una obligación de la empresa, no una medición de la calle**,
  y no un horario — no dice a qué hora sale el primero ni qué horas son "pico",
  que la norma no define. Tocándolo se explica entero, con la resolución citada.
  Para las otras 29 líneas no se muestra nada: no hay norma publicada y
  estimarla por el largo del recorrido sería inventar un horario con otro
  nombre.

### Otras

- **Buscá por LUGAR, no por esquina**: el hospital, la escuela, el shopping,
  la plaza. 2612 lugares del Gran Resistencia empaquetados con la app, así
  que anda sin señal desde la instalación. Los lugares y las paradas salen en
  una sola lista, ordenada por qué tan bien coincide con lo que escribiste.
- **Cuánto sale el boleto**, siempre con la fecha desde la que rige y con la
  fuente al lado: $1.885 en el Gran Resistencia y $1.890 en el interurbano,
  salvo el ramal del Campus de la UNNE, que sale $2.921,10 —un 55% más— y por
  eso se muestra aparte. Donde no hay dato confirmado no se muestra nada: un
  precio "aproximado" es peor que ninguno cuando alguien llega a la máquina
  con la plata contada.
- **Favoritos y últimos destinos**: estrella en cada línea y en cada parada.
  Las líneas marcadas quedan **fijadas arriba** del panel, y el buscador de
  destino abre con lo guardado y los últimos ocho lugares en vez de un cartel.
  Nada de esto sale del teléfono.
- **Tipografía propia** (Inter): elegida por los números, que es casi todo lo
  que la app muestra de reojo.
- **Aviso por lluvia**: un chip chico arriba a la izquierda del mapa con la
  probabilidad de lluvia. Tocándolo cuenta que con lluvia suele haber menos
  unidades y demoras. El reclamo se gradúa con la intensidad —una llovizna no
  afirma que haya menos coches— y nunca dice cuántos hay *ahora*: esa fuente
  no existe. Si no llueve, el chip no aparece.
- Modo oscuro.
- **Arranque instantáneo**: todo lo estático se guarda en el teléfono, así que
  a partir de la segunda vez la app abre sin esperar la red. Y **dice de cuándo
  son esos datos** al pie del panel: es lo que hace que la app ande sin señal,
  pero también significa que lo que estás mirando puede tener semanas, y sin la
  fecha un recorrido viejo y uno de hoy se ven igual.
- Lo guardado **se refresca solo** cuando pasa una semana: se sigue mostrando la
  copia al instante y la actualización baja de fondo para la próxima vez. Antes
  la copia no se renovaba nunca, así que corregir un dato exigía publicar una
  versión de la app.

### Datos

- **1474 paradas, 133 recorridos y 32 líneas** de OpenStreetMap y del portal
  de datos abiertos de la Municipalidad de Corrientes.
- Las paradas que OSM no declara se **infieren de la geometría** del recorrido
  y del lado de la calle: 2638 inferidas contra 3261 declaradas.
- Paradas duplicadas unificadas (una parada física, un solo registro).
- Aparte de esas, **254 paradas de Corrientes capital** y **2612 lugares** del
  Gran Resistencia van empaquetados con la app: andan sin señal desde la
  instalación y no dependen de la base.

### Se sabe que falta

- **Horarios de casi todas las líneas.** No los publica ninguna fuente abierta;
  el pedido formal está en `docs/propuesta-datos-abiertos.md`.
- **"¿Cómo llego?" no funciona dentro de Corrientes capital.** Las paradas se
  ven y se puede consultar qué líneas paran en cada una, pero no se puede
  planificar un viaje: el dataset municipal publica los recorridos y no las
  paradas —ese recurso fue dado de baja del portal—. Las 254 paradas que OSM
  sí tiene encajan bien con esos recorridos (202 a menos de 80 m, mediana de
  5 m), pero están repartidas de forma muy despareja: una sola línea, la 104,
  concentra más de la mitad, y cuatro líneas no llegan ni a cinco paradas en
  más de diez kilómetros. Sin saber dónde para cada línea, la respuesta sería
  adivinada. El pedido está en `privado/mails-para-mandar.md`.
- Las paradas que ya no existen en la realidad pero OSM todavía mapea son
  indistinguibles de las vigentes. Ahora se pueden corregir en OSM desde la
  app, pero el cambio recién se ve cuando reimportamos los datos: no hay
  reportes dentro de la app todavía.
- Los tiles del mapa se ven claros también en modo oscuro.

[1.0.0]: https://github.com/avalosddanilo/rutalibre/releases/tag/v1.0.0
