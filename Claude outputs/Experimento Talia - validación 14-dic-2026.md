# Talia y el plan de n8n: retorno de inversión (14-dic-2026)

## Contexto: por qué hay que decidir hoy

**El problema.** El equipo de Contabilidad gasta mucho tiempo consultando y escribiendo en el 360. Además, tiene poco acceso intuitivo para procesar la información y priorizar su trabajo.

**El experimento.** Para resolverlo, desde el 12-nov se construyó Talia: una agente de agentes en Slack que consulta y escribe en el 360 por el equipo, con flujos de n8n y análisis con IA. Hoy suma 85 flujos. La meta: que al menos 60 % de los pedidos del equipo busquen ahorrar ese tiempo.

**Lo que cambió.** El 14-dic Talia dejó de responder. n8n llegó a 11,001 de las 10,000 ejecuciones del plan y no se reinicia hasta el 1-ene. Si no se decide hoy, el equipo hace el resto del cierre de noviembre sin Talia.

**La decisión.** ¿Conviene pagar €144 al mes por 50,000 ejecuciones? Para saberlo, hay que medir si Talia de verdad ahorra tiempo y cuánto vale ese tiempo. El resumen ejecutivo da la respuesta, y cada sección siguiente sostiene una parte con su tabla.

## Resumen ejecutivo

Sí hay retorno de inversión al aumentar el plan de n8n de **€69.60 al mes con 10,000 ejecuciones** a **€144 al mes con 50,000 ejecuciones** (el servicio no genera IVA).

- **Dónde está el ahorro hoy.** La adopción muestra que los **reportes de cartera** ahorran hasta **6,106 minutos operativos al mes (102 horas)** del equipo para entender y priorizar su portafolio.
- **Ahorro total si se quitan los frenos.** Sin topes de permisos para leer y escribir al 360, y con Producto corrigiendo las fallas de escritura, se ahorrarían **9,663 minutos operativos al mes (161 horas)**. Esto suma todos los tipos de pedido más lo que hoy se frena.
- **Valor de ese ahorro.** Con un **costo promedio de MXN 2.89 por minuto operativo**, esos 9,663 minutos valen **MXN 27,958 al mes**.
- **ROI de Talia en general: 403 % al mes.** Talia cuesta MXN 5,555 al mes: n8n con el plan nuevo (MXN 3,079) más el asiento Premium de Claude (MXN 2,477). Por cada peso que cuesta, regresan 5 en tiempo del equipo.
- **El cambio de plan por sí solo.** Cuesta MXN 1,591 más al mes y protege entre MXN 10,530 y 11,700 al mes de ahorro que hoy se pierde cuando Talia se apaga a mitad de mes.

> Juan validó los minutos por pedido el 14-dic. Solo se cuenta el tiempo del equipo de Contabilidad, no el de Dirección. Claude se toma como el asiento Premium completo con pago mensual, aunque Juan también lo usa para otro trabajo. Talia se seguiría pagando aunque los minutos reales fueran solo 20 % de los validados. Falta confirmar si Talia genera uso extra de Claude por el límite diario de corridas.

---

## El plan de 10K ya se rebasó: Talia se apaga a mitad de mes

n8n confirma 11,001 ejecuciones de 10,000 en diciembre (110 %), y el conteo no se reinicia hasta el 1-ene. Al ritmo actual, el mes pide 16,000 a 17,200 ejecuciones aun con los ajustes del 14-dic. Sin subir de plan, el equipo pasa 10.5 días hábiles sin Talia: unos 82 pedidos que ahorran tiempo regresan a mano, unos 4,560 minutos que valen ~MXN 13,190.

| Concepto | Dato | Fuente |
| --- | --- | --- |
| Plan actual | Pro, €69.60 al mes (el servicio no genera IVA), 10,000 ejecuciones | Pantalla de facturación de n8n (14-dic) |
| Uso de diciembre | 11,001 de 10,000 (110 %) | Pantalla de facturación de n8n |
| Reinicio del conteo | 1-ene; la facturación renueva el 18-dic | Pantalla de facturación de n8n |
| Consumo medido del 1 al 14-dic | Entrada de Slack 3,752; llave del 360 2,576; adjuntos 393; memoria 151; documentos 62; programados ~1,300; publicaciones ≥386 | Registros de n8n |
| Proyección mensual | 19,000 a 20,000; con los ajustes del 14-dic, 16,000 a 17,200 | Cálculo de Talia |
| Holgura con 50,000 | ~3 veces el consumo proyectado | Cálculo de Talia |
| Días hábiles sin Talia si no se sube | 10.5 (15 al 30-dic; el 24 a media jornada, el 31 no se trabaja) | Calendario de Tally |
| Ahorro que regresa a mano en esos días | ~82 pedidos del equipo, ~4,560 minutos, ~MXN 13,190 | Cálculo de Talia |

## Los reportes de cartera concentran dos tercios del ahorro

De los 9,116 minutos que el equipo ahorra al mes, 6,106 (67 %) vienen de reportes de cartera: listas y Excel que cruzan muchos clientes. Es el trabajo más largo a mano y el que más se repite.

| Tipo de pedido | Pedidos del equipo que ahorran tiempo (26-nov a 14-dic) | Al mes | Minutos ahorrados por pedido (validados) | Minutos al mes | MXN al mes |
| --- | --- | --- | --- | --- | --- |
| Reporte de cartera | 36 | 58 | 105 | 6,106 | 17,668 |
| Análisis de un cliente | 26 | 42 | 50 | 2,100 | 6,076 |
| Criterio | 7 | 11 | 25 | 283 | 818 |
| Consulta puntual | 16 | 26 | 8 | 207 | 598 |
| Acción en el 360 | 10 | 16 | 12 | 194 | 561 |
| Diagnóstico | 5 | 8 | 20 | 162 | 467 |
| Redacción | 2 | 3 | 20 | 65 | 187 |
| **Total** | **102** | **~165** | — | **9,116** | **26,376** |

## Quitar topes y fallas de escritura suma unos 550 minutos al mes

De 258 escrituras que el equipo le pidió al 360, 88 no terminaron. 67 se pueden recuperar: 42 frenadas por el límite de 20 por hora, 8 rechazadas en la entrada de la llave y 17 fallas técnicas. Al mes son 88 escrituras a mano (264 minutos a 3 minutos cada una) más 3 pedidos que se frenaron por el límite de escrituras o porque el expediente no acepta XML (283 minutos).

| Por qué no terminó | Escrituras del equipo | ¿Se cuenta como recuperable? | Quién lo resuelve |
| --- | --- | --- | --- |
| Límite de 20 escrituras por hora | 42 (todas de Eduardo) | Sí | Juan: es un control que aprobó el 20-nov |
| Falla técnica al escribir | 17 | Sí | Producto |
| Rechazada en la entrada de la llave (permisos o catálogo del 360 que no se pudo leer) | 8 | Sí | Juan y Producto |
| Aprobación vencida | 12 | No: depende de que el owner apruebe a tiempo | Owner |
| Reemplazada por un pedido nuevo | 7 | No: ya se repitió | — |
| Otra | 2 | No | — |
| **Total que no terminó** | **88 de 258** | **67 recuperables** | — |

## Cada minuto del equipo cuesta MXN 2.89

El costo por minuto sale del costo mensual promedio de los cuatro specialists internos, entre 168 horas al mes. Arturo es proveedor externo, cobra por cliente y queda fuera del promedio.

| Concepto | Valor |
| --- | --- |
| Costo mensual promedio por specialist interno | MXN 29,166 |
| Horas al mes (confirmado por Juan) | 168 |
| Costo por hora | MXN 173.61 |
| Costo por minuto | MXN 2.89 |

## Talia cuesta MXN 5,555 al mes: n8n y un asiento Premium de Claude

Talia corre en el asiento Premium de Claude de Juan, dentro del plan Team. Anthropic no publica descuento por organización: el único descuento es pagar anual ($100 contra $125 al mes). El riesgo oculto es el límite del plan Team: 25 corridas de rutinas al día, y Talia recibe unos 41 mensajes por día hábil, con picos de 75. Las corridas de más se cobran como uso extra, si está encendido, o no corren.

| Concepto | Precio | MXN al mes | Nota |
| --- | --- | --- | --- |
| n8n Pro de 50,000 ejecuciones | €144 al mes, sin IVA | 3,079 | A 21.38 pesos por euro |
| Asiento Premium de Claude (plan Team) | $125 al mes con pago mensual; $100 con pago anual | 2,477 (1,981 con pago anual) | A 19.81 pesos por dólar. Se cuenta completo aunque Juan lo usa para más trabajo |
| Uso extra de Claude por corridas arriba de 25 al día | Tarifa de API | Sin dato | Se ve en la administración de Claude, en créditos de uso |
| Syntage | MXN 33,750 al mes | No se cuenta | El equipo lo usa con o sin Talia |
| Horas de Producto (Dilson y Alan) | — | Sin dato | No hay registro de horas dedicadas a Talia |
| **Total medido** | — | **5,555** | 5,060 con Claude pagado anual |

## Talia regresa 5 pesos por cada peso que cuesta, y aguanta minutos reales mucho menores

El tiempo que Talia ahorra al equipo vale MXN 27,958 al mes y Talia cuesta MXN 5,555. Quedan MXN 22,403 de margen para cubrir el uso extra de Claude y las horas de Producto. Talia deja de pagarse solo si los minutos reales bajan a 20 % de los validados.

| Escenario | Valor del tiempo ahorrado al mes | Costo de Talia (n8n y Claude) | ROI mensual |
| --- | --- | --- | --- |
| Minutos validados, con topes y fallas corregidos | MXN 27,958 | MXN 5,555 | 403 % |
| Minutos validados, como está hoy | MXN 26,376 | MXN 5,555 | 375 % |
| Mitad de los minutos validados | MXN 13,979 | MXN 5,555 | 152 % |
| Una cuarta parte de los minutos validados | MXN 6,990 | MXN 5,555 | 26 % |
| Punto de equilibrio | 20 % de los minutos validados | MXN 5,555 | 0 % |

## El cambio de plan por sí solo regresa 6 veces lo que cuesta

Subir cuesta MXN 1,591 más al mes. Con 10,000 ejecuciones, Talia se apaga cuando se consume entre 58 % y 62 % del mes. El plan nuevo protege el resto: entre MXN 10,530 y 11,700 al mes de tiempo ahorrado.

| Concepto | Plan actual | Plan nuevo | Diferencia |
| --- | --- | --- | --- |
| Precio | €69.60 (MXN 1,488) | €144 (MXN 3,079) | €74.40 (MXN 1,591) |
| Ejecuciones al mes | 10,000 | 50,000 | +40,000 |
| Parte del mes con Talia encendida | 58 % a 62 % | 100 % | 38 % a 42 % |
| Ahorro que protege al mes | — | — | MXN 10,530 a 11,700 |
| ROI del cambio | — | — | 562 % a 636 % |
| Ejecuciones extra | No se pueden comprar | €2 por cada 1,000, hasta 500,000, con pago mensual | — |

## El experimento de Talia se valida en intención, todavía no en entrega

69 % de los pedidos del equipo buscan consultar o escribir datos para mover una promesa, arriba del 60 % de la meta. Pero solo 58 % ahorró tiempo de verdad y 50 % tocó el 360: la demanda existe, y lo que frena el ahorro es la plomería.

| Cómo se mide el KPI (equipo de Contabilidad, 175 pedidos) | Resultado | ¿Cumple 60 %? |
| --- | --- | --- |
| Intención: pedidos para consultar o escribir datos que mueven una promesa | 121 (69 %) | Sí |
| Resultado: pedidos que ahorraron tiempo, sin vueltas ni frenos | 102 (58 %) | No, por 2 puntos |
| Evidencia en el 360: el hilo registra una lectura o escritura real | 88 (50 %) | No. Por regla del 13-nov, los datos del SAT se leen de Syntage, no del 360 |
| Cualquier pedido de datos, sin importar para qué | 160 (91 %) | Sí, pero la definición es demasiado amplia |

## Edgar y Eduardo aprovechan más a Talia; Ivette casi no toca el 360

El provecho varía mucho por persona. Ivette pide números de clientes de China que salen de Syntage, así que casi no pasa por el 360. Cristina, como supervisora, pide sobre todo fichas y listas fuera de las promesas.

| Persona | Intención | Ahorró tiempo | Tocó el 360 | Lecturas al 360 vía Talia | Escrituras pedidas al 360 |
| --- | --- | --- | --- | --- | --- |
| Edgar | 86 % | 81 % | 81 % | 50 | 25 |
| Ivette | 85 % | 77 % | 8 % | 0 | 1 |
| Eduardo | 78 % | 70 % | 63 % | 282 | 155 |
| Arturo | 77 % | 46 % | 38 % | 4 | 5 |
| Cristian | 63 % | 52 % | 48 % | 414 | 70 |
| Cristina (supervisión) | 47 % | 35 % | 47 % | 127 | 2 |
| Juan (fuera del KPI) | — | — | — | 2,298 | 57 |

## Talia tiene 85 flujos, pero el uso real está en tres agentes

Atención en Slack, la llave del 360 y datos concentran casi todo el uso. Tres capacidades se construyeron antes que la demanda: carga en lote, reportes para Amazon y el formulario de errores.

| Agente o capacidad | Qué hace | Estado | Evidencia de uso |
| --- | --- | --- | --- |
| Talia · atención en Slack | Recibe el pedido, elige agente o herramienta y responde en el hilo | Opera; detenida por el tope | 769 mensajes de 7 personas; 282 pedidos con tema; 85 % por mensaje directo |
| Llave del 360 | Lee y escribe en el 360 con permisos por rol y aprobación del owner | Opera | 3,490 llamadas: 3,175 lecturas y 315 escrituras, de las que 206 terminaron |
| Datos y contexto | Lee Syntage, correos y adjuntos; arma Excel, Word y PDF; contexto completo de una cuenta | Opera | 493 adjuntos; 87 documentos; 47 lecturas de correo; 2 contextos de cuenta |
| Deuda en Stripe | Cuánto debe un cliente, solo lectura | Opera | 254 consultas |
| Asistente | Recordatorios, tareas, mensaje del día, documentos que faltan, juntas | Opera | 60 recordatorios y tareas |
| Buzón del SAT | Lee y asigna avisos del SAT; pregunta el padrón a Importaciones | Opera | 390 avisos; 35 hilos de padrón |
| Tipo de cambio (Tensec) | Detecta transferencias al extranjero | Opera | 152 estados de cuenta leídos |
| Auditoría de riesgo | Puntaje, veredicto y proceso de baja | Opera | 7 casos |
| Auditoría contable | Revisión mensual contra el catálogo de focos rojos | En prueba | 23 lecturas |
| Sellos digitales | Entrega segura de sellos al cliente | En prueba | 9 entregas |
| Aprobaciones | Botones de aprobar o rechazar | Opera | 22 decisiones |
| Carga en lote al 360 | Escribe muchas filas desde un Excel aprobado | Casi sin uso | 2 lotes de prueba |
| Reportes para Amazon | Arma y firma el reporte mensual | Casi sin uso | Sin firmas |
| Gestor de avisos, Roles, Innovación, respaldo | Frecuencia de avisos, quién pide, retro y errores, copia en GitHub | Opera | Formulario de errores sin reportes |

## Los cuellos de botella están en la plomería, no en el equipo

El equipo pide lo correcto. El ahorro se pierde en escrituras que no terminan, en el tope de n8n y en archivos que el 360 no acepta.

| Cuello de botella | Evidencia | Quién lo resuelve |
| --- | --- | --- |
| Tope de ejecuciones de n8n | 11,001 de 10,000; Talia apagada hasta el 1-ene si no se sube | Juan |
| Escrituras al 360 que no terminan | 109 de 315 en total (35 %) | Juan (límite) y Producto (fallas y permisos) |
| Subidas al expediente | El botón caduca si llega otra tabla al hilo; el expediente no acepta XML | Producto |
| Vueltas y errores | 37 pedidos repitieron el mismo entregable; 5 errores de Talia | Talia y quien pide |
| Ruido de los canales | ~10 ejecuciones de entrada por cada mensaje real | Juan: decidir canales |
| Fuentes que no existen | 10 entregas parciales (pedimentos, nómina, montos vacíos en el 360) | Owner y Producto |
| Adopción desigual | Juan hace 67 % de las llamadas al 360; Ivette y Arturo bajaron más de 80 % | Juan |
| Límite de 25 corridas diarias de rutinas en Claude | Talia recibe ~41 mensajes por día hábil, con picos de 75 | Juan: revisar créditos de uso en la administración de Claude |
| Sin medición de costo por pedido | No se sabe cuánto Claude y n8n gasta cada pedido | Talia propone, Juan valida |

## Subir el plan el 15-dic evita 10 días hábiles sin Talia

La compra solo la puede hacer Juan. Lo demás lo prepara Talia y lo aprueba Juan.

| Actividad | Fecha | Responsable | Aprueba | Consultado | Informado |
| --- | --- | --- | --- | --- | --- |
| Subir el plan a 50,000 con pago mensual | 15-dic | Juan | Juan | Talia | Pablo |
| Comprobar que Talia y los flujos vuelven a responder | 15-dic | Talia | Juan | — | Equipo |
| Revisar en la administración de Claude si Talia gasta créditos de uso extra | 15-dic | Juan | Juan | Talia | — |
| Decidir si el asiento de Claude pasa a pago anual ($100 en lugar de $125) | 18-dic | Juan | Juan | Talia | Pablo |
| Decidir si cambia el límite de 20 escrituras por hora | 16-dic | Juan | Juan | Talia, Cristina | Owners |
| Aviso de consumo al 70 % y lectura semanal por proceso | 17-dic | Talia | Juan | — | — |
| Plan de Producto para fallas, permisos, botón y XML | 18-dic | Dilson, Alan | Juan | Talia | Owners |
| Registrar el experimento y su resultado en el Laboratorio | 18-dic | Talia | Juan | Cristina | Equipo |
| Decidir pago anual o mensual con un mes de consumo | 14-ene-2027 | Juan | Juan | Talia | Pablo |

## Lo que falta confirmar

Juan confirmó los minutos, que el servicio no genera IVA y las 168 horas. Quedan tres datos; ninguno cambia la conclusión, porque el punto de equilibrio está en 20 % de los minutos validados.

| Dato | Por qué importa | Quién lo confirma |
| --- | --- | --- |
| Uso extra de Claude por el límite de 25 corridas diarias | Puede sumar costo o explicar pedidos que no corrieron | Juan, en la administración de Claude |
| Pago mensual o anual del asiento de Claude | Cambia el costo de Talia en ~MXN 500 al mes | Juan |
| Horas de Producto dedicadas a Talia | Es el único costo sin cifra | Dilson y Alan |

## Método y fuentes

Los pedidos y su clasificación salen de la memoria de Talia en n8n. Las llamadas al 360 salen del registro de la llave, y los costos de las fuentes que se listan.

| Dato | Fuente | Nota |
| --- | --- | --- |
| Pedidos y su tipo | Tabla «Talia · memoria» de n8n, 26-nov a 14-dic | Clasificación manual de Talia, pedido por pedido |
| Equipo del KPI | Cristian, Eduardo, Edgar, Ivette, Arturo y Cristina | Juan, Producto y Operaciones fuera |
| Llamadas al 360 | Registro «Llave 360 · registro» de n8n, 23-nov a 14-dic | Cruzado por hilo de Slack con cada pedido |
| Proyección mensual | 13 días hábiles de pedidos llevados a 21; 16 días hábiles de escrituras llevados a 21 | — |
| Costo del equipo | Costos de Recursos Humanos del 19-oct, entre 168 horas | Promedio de 4 specialists internos |
| Tipo de cambio | 21.38 pesos por euro y 1.0791 dólares por euro (11-dic), o sea 19.81 pesos por dólar | [euribor.com.es](https://euribor.com.es/cambio-euro-peso-mexicano/) |
| Precio de Claude | Team Premium: $125 al mes con pago mensual, $100 con pago anual; uso extra a tarifa de API | [Precios de Claude](https://claude.com/pricing), [plan Team](https://support.claude.com/en/articles/9266767-what-is-the-team-plan), [créditos de uso](https://support.claude.com/en/articles/12005970-manage-usage-credits-for-team-and-seat-based-enterprise-plans) |
| Límite de rutinas | 25 corridas al día en Team y Enterprise; las de más, con uso extra | [Rutinas en Claude Code](https://claude.com/resources/articles/introducing-routines-in-claude-code) (abril 2026; puede haber cambiado) |
| Plan y uso de n8n | Pantalla de facturación de n8n (14-dic) | €69.60 al mes; 11,001 de 10,000 |
| Planes de n8n | [Precios de n8n](https://n8n.io/pricing/) y [soporte: cómo agregar ejecuciones](https://support.n8n.io/article/can-i-add-more-executions) | Pro-1 de 10K sube a Pro-2 de 50K; extras solo con Pro-2 de pago mensual |
| Detalle por pedido | claude/talia-analisis-slack/clasificacion-pedidos-14dic2026.csv | Análisis completo en «Talia en Slack: análisis de uso del 12-nov al 14-dic-2026» |
