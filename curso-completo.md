# Tarificación y suscripción

> Cómo una aseguradora le pone precio a cada riesgo y decide a quién aceptar, contado para cualquier área: factores de riesgo y tarifa, el precio final, el motor de tarifas y sus versiones, las reglas de suscripción, la suscripción automática y la manual, los datos externos (buró, registros, geografía, telemática y clima), precios y pruebas A/B en seguros, y el gobierno de los modelos.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/tarificacion-y-suscripcion/

---

# Tabla de contenido

*Los 13 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/tarificacion-y-suscripcion/temario.html.

## Parte 1 · El precio del riesgo

Qué es tarificar y suscribir, con qué factores se mide un riesgo y cómo se llega de la tarifa al precio que paga el cliente.

### 01. Tarificar y suscribir: cuánto cobrar y a quién aceptar

Las dos decisiones que hace la aseguradora antes de emitir, quién las toma, en qué sistemas viven y por qué un error en cualquiera se paga años después.

- La analogía del prestamista: mira a quién le presta y a qué tasa
- Tarificar: el precio según el riesgo; suscribir: aceptar, condicionar o rechazar
- Selección adversa: lo que pasa si cobras lo mismo a todos y tu competidor no
- El mapa en una sección: canales, motor de tarifas, reglas de suscripción, datos externos y *core* (completo en Cómo funciona una aseguradora)
- Quién decide: el área técnica, el actuario, el suscriptor, comercial y el supervisor
- Por qué el error tarda en verse: la tarifa barata se nota en la siniestralidad del año siguiente
- La aseguradora ficticia del curso y sus tres carteras

**Laboratorios**

- Precio único o por riesgo: tu aseguradora cobra igual a todos y un competidor tarifica por riesgo; deja correr tres años y mira cómo se te van los buenos clientes y te quedan los malos
- La cotización de punta a punta: un cliente cotiza en un comparador; mira los datos que viajan, las fuentes que se consultan, los factores y reglas que se aplican y la respuesta, con el tiempo de cada paso

**Lo que te llevas:** Cobrar igual a riesgos distintos no es justo ni sostenible: la competencia se lleva los buenos y te deja los malos.

### 02. Factores de riesgo y tarifa: lo que hace cara o barata una póliza

Las variables que miden el riesgo en cada ramo y cómo se convierten en una tarifa: una prima base multiplicada por factores.

- Frecuencia y severidad: cuántas veces y cuánto cuesta, en una idea (la práctica, en Ciencia de datos actuariales)
- Factores en autos: edad y experiencia, zona, auto, uso, kilómetros y siniestros previos
- Factores en hogar: ubicación, construcción, antigüedad, protecciones y suma asegurada
- Factores en vida y salud: edad, sexo donde se permite, tabaquismo, salud y ocupación
- La tarifa multiplicativa: prima base por factores, y las tablas de relatividades
- Agrupar y suavizar: zonas, tramos de edad y el factor que salta de golpe
- Variables prohibidas y variables que las delatan: lo que la ley no deja usar
- Bonus-malus y descuentos por historial en una sección
- La matemática a fondo: Teoría del riesgo, cap. 7 «Teoría colectiva del riesgo»; Teoría del riesgo, cap. 8 «Primas a priori: tarificación con modelos lineales generalizados»; Teoría del riesgo, cap. 9 «Teoría de la credibilidad y sistemas *bonus-malus*»

**Laboratorios**

- Tarifa por factores: activa y desactiva factores (edad, zona, auto, siniestros) y mira cómo cambia la prima de diez conductores y quién paga de más o de menos
- Mapa de zonas: agrupa los barrios en zonas de riesgo moviendo los límites y mira cómo cambian el factor de cada zona y la prima de una casa en el borde

**Lo que te llevas:** Una tarifa es una prima base multiplicada por factores: cada factor mide una parte del riesgo y tiene que poder explicarse.

### 03. De la tarifa al precio: recargos, descuentos, mínimos y el precio final

La prima técnica es solo el comienzo: gastos, comisiones, impuestos, descuentos comerciales, mínimos y redondeos hasta el número que ve el cliente.

- Prima de riesgo, prima técnica y prima comercial
- Recargos por gastos, comisión del canal y utilidad
- Descuentos: por paquete, por pago anual, por canal digital y los que autoriza comercial
- Impuestos, derechos de emisión y recargo por fraccionamiento
- Primas mínimas, topes y redondeos
- El margen de maniobra: cuánto puede bajar el precio el corredor o el vendedor y quién lo controla
- La matemática a fondo: Teoría del riesgo, cap. 3 «Principios de cálculo de primas»; Matemática actuarial, cap. 11 «Primas comerciales, valores garantizados y reservas modificadas»

**Laboratorios**

- Cascada del precio: mueve gastos, comisión, descuentos e impuestos y mira cómo se arma el precio final desde la prima de riesgo, paso a paso
- Descuento sin control: deja que el canal aplique hasta un 20 % de descuento y mira cuánto baja la prima de la cartera y cuánto sube la siniestralidad

**Lo que te llevas:** El precio que ve el cliente es la prima de riesgo más todo lo que se le suma y se le resta: cada capa tiene dueño y límite.

## Parte 2 · El motor de tarifas

El sistema que aplica la tarifa en milisegundos a todos los canales, y cómo se cambia sin romper nada.

### 04. El motor de tarifas: de la hoja del actuario a la cotización en milisegundos

Cómo una tarifa pasa a un sistema que responde cotizaciones para la web, los corredores y los comparadores, igual para todos y con rastro de cada precio.

- Qué es un motor de tarifas: tablas, fórmulas y reglas fuera del código del *core*
- Tablas de factores, búsquedas por rango e interpolación
- Del modelo a la tabla, o el modelo entero desplegado: dos formas de publicar una tarifa
- La API de cotización: entrada, salida, tiempo de respuesta y el volumen de los comparadores (las APIs por dentro están en Backend y APIs)
- El desglose del precio: cada factor aplicado, para el cliente, el corredor y el auditor
- Rendimiento: cotizaciones por segundo, caché y lo que pasa en la campaña de fin de mes
- Ejemplos del mercado: Earnix, Akur8 y WTW Radar, y los motores construidos en casa

**Laboratorios**

- Cotizador: llama a la API con un conductor, mira la respuesta con cada factor y el tiempo; cambia una tabla y vuelve a cotizar
- Hora pico: sube las cotizaciones por segundo de un comparador y mira el tiempo de respuesta con y sin caché, y cuándo el comparador deja de mostrar tu precio

**Lo que te llevas:** Una tarifa no existe hasta que un motor la aplica igual a todos los canales y deja rastro de cada precio.

### 05. Versiones, vigencias y cambios de tarifa

Cambiar una tarifa sin sorpresas: versiones con fecha, el impacto sobre la cartera que renueva, el registro ante el supervisor y la vuelta atrás.

- Versiones y vigencias: qué tarifa toma una póliza nueva, un endoso y una renovación
- El estudio de impacto: cuánto sube o baja la prima de cada cliente de la cartera
- Topes de cambio en la renovación: suavizar el aumento para no perder clientes
- Pruebas antes de publicar: casos que tienen que dar lo mismo y casos que tienen que cambiar
- Tarifas registradas ante el supervisor y la nota técnica
- Publicar, vigilar y volver atrás: el día del cambio de tarifa

**Laboratorios**

- Impacto de un cambio: sube el factor de una zona y de un tramo de edad, y mira el histograma de cambios de prima en la cartera que renueva y cuántos clientes suben más de un 10 %
- Tope de renovación: mueve el tope de aumento por año y mira cuántos años tarda la cartera en llegar a la tarifa nueva y cuánto se deja de cobrar mientras tanto

**Lo que te llevas:** Una tarifa nueva se publica con versión, fecha y estudio de impacto; nunca se edita la que usan las pólizas vigentes.

## Parte 3 · La suscripción

Cómo se decide a quién aceptar y en qué condiciones, qué decide el sistema solo y qué llega a la mesa de un suscriptor.

### 06. Reglas de suscripción: el apetito de riesgo escrito

Del manual del suscriptor a las reglas que corre el sistema: aceptar, rechazar, condicionar, pedir más datos o derivar, y los límites de autoridad.

- El apetito de riesgo: qué quiere asegurar la aseguradora y qué no
- El manual de suscripción: la experiencia del suscriptor puesta por escrito
- Tipos de decisión: aceptar, rechazar, aceptar con recargo, con exclusión o con deducible mayor, pedir requisitos y derivar
- Reglas de conocimiento: si el auto tiene más de quince años, si la casa está en zona inundable
- Límites de autoridad: hasta qué suma decide el sistema, el suscriptor, el jefe y el reasegurador
- Escribir reglas que se entiendan: tablas de decisión, orden, conflictos y reglas que nunca se disparan
- Quién mantiene las reglas y cómo se prueba un cambio

**Laboratorios**

- Tabla de decisión: escribe las reglas de aceptación del seguro de hogar y pruébalas contra cien solicitudes; mira cuántas acepta, rechaza y deriva, y encuentra las reglas que se contradicen
- Límites de autoridad: arma la escalera de sumas aseguradas y mira a quién le llega cada solicitud y cuántas se acumulan en cada nivel

**Lo que te llevas:** La suscripción se escribe como reglas explícitas, con dueño y límites de autoridad: lo que no está escrito no se puede automatizar ni auditar.

### 07. Suscripción automática y manual: el sistema decide y la persona revisa

Qué parte de las solicitudes se emite sola, cómo trabaja la mesa de suscripción con el resto y cómo se equilibra la velocidad con el control.

- Emisión directa (*straight-through processing*): la solicitud que nadie toca
- La derivación: por qué una solicitud va a la mesa y qué información llega con ella
- La mesa de trabajo del suscriptor: colas, prioridades, requisitos pendientes y plazos de respuesta
- Requisitos: inspección del auto, fotos, peritaje de la casa, informe médico
- IA que asiste al suscriptor: leer documentos, resumir el caso y sugerir una decisión, con la persona al mando
- Revisar lo automático: muestras de auditoría de las emisiones directas
- Indicadores: tasa de emisión directa, tiempo de respuesta, conversión y siniestralidad de lo aceptado
- La matemática a fondo: Muestreo y control de calidad, cap. 13 «Muestreo de aceptación por atributos»

**Laboratorios**

- Velocidad o control: mueve los umbrales de derivación y mira la tasa de emisión directa, la cola de los suscriptores, el tiempo de respuesta y la siniestralidad del año
- Un día en la mesa: atiende la cola de un suscriptor simulado, pide requisitos, acepta o rechaza, y mira cuántas solicitudes se pierden porque el cliente compró en otra aseguradora

**Lo que te llevas:** Se automatiza lo que las reglas deciden bien y se deriva lo que necesita criterio: el arte está en dónde poner el umbral.

### 08. Suscripción por ramo: vida y salud, autos, hogar y empresas

Lo que mira el suscriptor en cada ramo: la declaración de salud y los exámenes en vida, la inspección en autos, la ubicación en hogar y la visita de riesgo en empresas.

- Vida: declaración de salud, cuestionarios dinámicos, exámenes médicos según suma y edad, y los manuales de los reaseguradores
- Salud: preexistencias, carencias y exclusiones
- Autos: inspección del vehículo por foto o por taller, y el riesgo del conductor
- Hogar: ubicación, construcción, suma asegurada y la infraseguración
- Empresas y riesgos grandes: la visita de inspección, el informe de riesgo y el reaseguro facultativo
- La regla de la buena fe: lo que el cliente declara y lo que pasa si mintió

**Laboratorios**

- Cuestionario de salud dinámico: responde como distintos solicitantes y mira cómo cambian las preguntas, los exámenes que se piden y la decisión final
- Infraseguro: asegura una casa por menos de lo que vale, lanza un incendio parcial y mira cuánto paga la aseguradora con la regla proporcional

**Lo que te llevas:** Cada ramo tiene sus pruebas de riesgo, y su costo tiene que ser proporcional a la suma en juego.

## Parte 4 · Los datos externos

Lo que la aseguradora sabe del riesgo sin preguntarle al cliente: burós, registros, mapas, sensores y clima.

### 09. Datos externos: buró, registros y bases compartidas

El historial crediticio, los registros de vehículos y de licencias, las bases de siniestros compartidas y el prellenado: datos que mejoran el precio y la decisión, y sus reglas.

- Por qué datos de afuera: el cliente no sabe, no recuerda o no dice
- El buró de crédito y el puntaje de seguros: qué predice y dónde está prohibido o limitado
- Registros de vehículos, licencias e infracciones: el auto y el conductor verificados
- Bases compartidas de siniestros entre aseguradoras: el historial que el cliente no declaró
- Prellenado (*prefill*): cotizar con la placa o la dirección en lugar de veinte preguntas
- Integrar al proveedor: la llamada en la cotización, el tiempo de respuesta, el costo por consulta y qué hacer si no contesta
- Consentimiento, finalidad y derechos del titular (a fondo en Protección de datos)
- La matemática a fondo: Matemática del riesgo financiero, cap. 10 «*Scoring* de crédito: regresión logística, discriminación, calibración y estabilidad»

**Laboratorios**

- Con y sin buró: agrega el puntaje de crédito a la tarifa de autos y mira cuánto mejora la separación de riesgos y qué clientes suben o bajan de precio
- El proveedor que no contesta: mueve la latencia y la disponibilidad de una fuente externa y decide qué hace el motor cuando falla (esperar, cotizar sin el dato o derivar)

**Lo que te llevas:** Un dato externo vale lo que mejora la decisión menos lo que cuesta, lo que tarda y lo que arriesga en privacidad.

### 10. Geografía, telemática y clima en el precio y la decisión

La dirección convertida en riesgo de inundación o de robo, el conductor medido por su forma de manejar y el clima que cambia el mapa del riesgo.

- Geocodificar: de la dirección escrita al punto en el mapa, y los errores que cuestan caro
- Mapas de riesgo: inundación, sismo, incendio forestal, robo y su uso en la tarifa y en las reglas
- Acumulación: cuántas casas aseguradas hay en la misma manzana (la práctica con modelos de catástrofes, en Ciencia de datos actuariales)
- Telemática en la tarifa: del puntaje de manejo al descuento y al precio por kilómetro (el procesamiento de la señal está en Ciencia de datos actuariales)
- Clima y cambio climático: tarifas que se quedan viejas y zonas que dejan de asegurarse
- Imágenes satelitales y de calle para suscribir sin inspección
- La matemática a fondo: Teoría del riesgo, cap. 17 «Modelos de catástrofes: curvas de excedencia, PML y bonos catastróficos»
- A fondo: Aprendizaje automático, cap. 15 «Datos de sensores y telemática»

**Laboratorios**

- Mapa de riesgo: mueve el umbral de zona inundable sobre un mapa de la ciudad y mira cuántas casas cambian de precio, cuántas se derivan y cuánto se acumula en una cuenca
- Descuento telemático: elige cómo convertir el puntaje de manejo en descuento y mira quién se inscribe, cuánto se ahorra en siniestros y cuánto se regala

**Lo que te llevas:** El riesgo tiene dirección: geocodificar bien y medir la acumulación es tan importante como el precio de cada póliza.

## Parte 5 · Precio, pruebas y gobierno

Cómo responde el cliente al precio, cómo se prueba un cambio en una industria regulada y cómo se gobiernan los modelos que deciden.

### 11. Precio y demanda: conversión, retención y sus límites

Cuánto cambia la venta y la renovación cuando cambia el precio, qué es optimizar precios y por qué algunos reguladores pusieron límites.

- Elasticidad: cuántos clientes se pierden por cada punto de aumento
- Conversión en nuevos negocios y retención en renovaciones: dos curvas distintas
- El comparador: cuando el precio más bajo se lleva casi todo
- Optimización de precios: la prima técnica más un ajuste por demanda
- Los límites: la penalización a la lealtad y la prohibición pública de cobrar más al que renueva que al nuevo en algunos mercados
- Precio justo y explicable: lo que el supervisor y el cliente pueden pedir
- La matemática a fondo: Modelos lineales, cap. 11 «Regresión logística y modelos lineales generalizados»; Cálculo en varias variables, cap. 5 «Fórmula de Taylor, extremos y multiplicadores de Lagrange»; Matemática del riesgo financiero, cap. 21 «Elasticidad de la demanda y optimización de precios con restricciones en banca y seguros»

**Laboratorios**

- Curva de demanda: mueve el precio de renovación de distintos segmentos y mira retención, prima total y ganancia esperada
- Lealtad castigada: aplica más aumento a quien nunca se va y compáralo con una regla de precio igual para nuevos y renovados; mira ganancia y quién paga la diferencia

**Lo que te llevas:** El precio se apoya en el riesgo y se ajusta a la demanda solo dentro de lo justo, lo explicable y lo permitido.

### 12. Pruebas A/B en seguros: experimentar con precio y reglas

Cómo probar un cambio de precio, de regla o de pantalla en una industria regulada donde el resultado de verdad, la siniestralidad, tarda un año en verse.

- Qué se puede probar: pantallas, preguntas, mensajes, reglas de suscripción y, con cuidado, precio
- Por qué el precio es distinto: tarifas registradas, trato justo y el cliente que compara
- Campeón y retador (*champion-challenger*): una parte del tráfico con la regla nueva
- Métricas rápidas y lentas: conversión hoy, siniestralidad dentro de un año
- Tamaño de muestra, duración y el resultado que parece bueno por azar
- Asignación aleatoria por cliente, por corredor o por zona, y la contaminación entre grupos
- Documentar el experimento para el supervisor
- La matemática a fondo: Diseño de experimentos, cap. 1 «El método experimental: replicación, bloqueo y aleatorización»; Diseño de experimentos, cap. 3 «El diseño completamente aleatorizado»; Inferencia estadística, cap. 7 «Contrastes de hipótesis y el lema de Neyman-Pearson»

**Laboratorios**

- Campeón y retador: manda el 20 % de las solicitudes a una regla de suscripción nueva y mira conversión, emisión directa y siniestralidad simulada mes a mes
- El falso ganador: corre la misma prueba con poca muestra varias veces y mira cuántas veces «gana» el retador por azar; luego aumenta la muestra

**Lo que te llevas:** En seguros un experimento se juzga por la siniestralidad, que llega tarde: se decide con paciencia, con muestra suficiente y con el regulador al tanto.

### 13. Gobierno de modelos: tarifas y reglas que se pueden explicar

El inventario, la validación, la explicabilidad, la equidad y la vigilancia de los modelos que ponen precio y deciden, y el expediente que pide el supervisor.

- Qué es un modelo en una aseguradora: tarifas, puntajes, reglas automáticas y modelos de IA
- El inventario y el dueño de cada modelo
- Validación independiente: quien construye no aprueba
- Explicar el precio y la decisión: al cliente, al corredor y al supervisor
- Equidad: variables prohibidas, variables sustitutas y pruebas de impacto por grupo
- Vigilancia en producción: deriva de datos, de mezcla y de siniestralidad (a fondo en MLOps)
- El expediente del supervisor y las leyes de IA como referencia pública
- La cotización del curso de punta a punta: de los factores al precio, la decisión y el rastro
- La matemática a fondo: Matemática del riesgo financiero, cap. 10 «*Scoring* de crédito: regresión logística, discriminación, calibración y estabilidad»; Aprendizaje automático, cap. 11 «Interpretabilidad: explicar un modelo y una predicción»; IA en producción (MLOps), cap. 7 «Monitoreo: deriva de datos y de concepto»

**Laboratorios**

- Equidad en la tarifa: quita una variable prohibida y mira cuánto de su efecto sigue entrando por variables correlacionadas, y cómo cambia la prima por grupo
- Deriva: deja correr el modelo de suscripción doce meses mientras cambia la mezcla de solicitudes y mira cuándo se dispara la alerta
- Explica este precio: elige un cliente y mira el desglose de su prima y de su decisión en lenguaje simple, como lo vería él y como lo vería el supervisor

**Lo que te llevas:** Un modelo que pone precio o decide se inventaría, se valida, se explica y se vigila como cualquier otro control de la aseguradora.
