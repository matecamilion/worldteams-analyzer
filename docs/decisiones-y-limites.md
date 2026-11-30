# Revisor de planos — Decisiones y límites

**Proyecto:** herramienta web para detectar textos encimados en planos PDF\
**Producción:** <https://worldteams-analyzer.vercel.app>\
**Autor:** Mateo\
**Fecha de entrega:** 30/11/2026

Los números de este documento salen del código, del README y de las corridas de `bench/`. Los
detalles técnicos completos están en el [README](../README.md).

---

## 1. Enfoque híbrido: texto del PDF + visión con IA

Un plano en PDF puede traer los textos como texto real (vectorial, lo normal al exportar desde
CAD) o como una imagen escaneada. Por eso cada página se trata según lo que trae:

- **Páginas vectoriales:** se leen las posiciones exactas de los textos con pdf.js y se calcula si
  sus cajas se pisan. No usa IA, es gratis y tarda milisegundos. En las 5 páginas vectoriales del
  plano de prueba: **7 de 7 choques y ninguna marca de más**.
- **Páginas escaneadas:** como no hay texto que leer, la imagen se parte en mosaicos que analiza
  un modelo de visión (DeepSeek), en dos pasadas con grillas desplazadas para que ningún texto
  quede siempre cortado por una unión. Después cada caja se **ajusta a la tinta real** de la
  imagen. Con la configuración actual, en la página escaneada del plano de prueba, en 6 corridas:
  **17 de 18 choques**, IoU medio 0,92–0,93.

**Por qué así:** usar IA en todas las páginas costaría más, tardaría más y sería menos exacto
donde el PDF ya trae la geometría exacta. Para el ajuste de cajas se probó pedirle a la IA un
segundo recorte: dio IoU 0,59 contra 0,93 del ajuste a tinta, con el doble de llamadas, y por eso
se descartó.

## 2. Revisión humana

La herramienta avisa de un **posible choque**; quien decide es la persona. Cada aviso empieza
"por revisar" y se puede **confirmar** ("Sí, es real") o descartar ("No, falsa alarma"), uno por
uno en la lista o con el modo guiado **"Revisar uno por uno"**. También se puede marcar a mano un
error que la herramienta no detectó.

Hay dos informes en PDF, armados en el navegador sobre el plano original:

- **Informe completo** (`…-con-marcas.pdf`): lo confirmado y lo que está sin revisar, cada uno con
  su estado.
- **Informe revisado** (`…-revisado.pdf`): sólo lo confirmado, incluido lo marcado a mano.

Las falsas alarmas no van en ninguno de los dos. La revisión se guarda en el navegador, asociada
a ese PDF: si se vuelve a subir el mismo archivo, la revisión reaparece.

## 3. Seguridad

- **Guardas en el servidor, no en la interfaz.** Cada página y cada API controlan la sesión y
  que el correo esté en la lista de habilitados. El Detector, el análisis y el registro del
  historial exigen además el video completo. Sin eso, la API responde 401/403 y no analiza nada.
- **Video verificado en el servidor.** El navegador sólo informa la posición cada 5 s, y el
  servidor acredita como mucho el tiempo real transcurrido. Saltar al final o mandar avisos
  falsos no sirve.
- **RLS en la base.** Las tres tablas (lista de habilitados, avance del video e historial) tienen
  seguridad por fila. La lista de habilitados y el avance sólo los toca el servidor, con una
  clave que nunca llega al navegador. En el historial, cada persona lee sólo sus filas.
- **El historial guarda sólo metadatos:** nombre del archivo, páginas, cantidad de avisos y
  fecha. Ni el PDF, ni sus textos, ni el texto de los hallazgos. Tiene un límite de 10 registros
  por minuto y 300 por día por persona.
- El PDF con marcas se arma en el navegador y no pasa por el servidor.

## 4. Rendimiento

Las páginas de un PDF se analizan **en paralelo**: primero la 1 sola y después de a 3. Se midió
con `scripts/run-samples.mts` sobre las 7 páginas escaneadas de las muestras, 2 corridas por
configuración (archivos locales `bench/samples-paralelo-*.corrida.json`):

| Páginas a la vez | Tiempo total (2 corridas) | Respuestas 429 | Detección (originales · rotadas) |
|---|---|---|---|
| 1 (en serie) | 109,0 s y 112,7 s | 0 | 23/23 · 50/50, sin marcas de más |
| 2 | 84,3 s y 62,2 s | 0 | 23/23 · 50/50, sin marcas de más |
| 3 (la elegida) | 59,6 s y 58,0 s | 0 | 23/23 · 50/50, sin marcas de más |

Con 3 a la vez, el análisis tarda **~47 % menos** y detecta lo mismo. Las páginas vectoriales
tardan milisegundos. Una página escaneada tarda entre 5 y 60 s, y tiene un tope de 120 s.

## 5. Costo por plano

- **Página vectorial:** USD 0, porque no usa IA.
- **Página escaneada:** entre **USD 0,004 y 0,012** por página, según el horario de tarifa de
  DeepSeek (medido el 26/11/2026, 3 corridas por página). En las corridas en paralelo dio
  USD 0,027–0,069 por las 7 páginas, es decir, ~USD 0,004–0,010 por página.
- **El plano de prueba** (5 páginas vectoriales y 1 escaneada) cuesta alrededor de **1 centavo de
  dólar**.
- **Opción medida pero no activada:** apagar el razonamiento del modelo baja el costo entre 7 y 9
  veces (USD 0,0006–0,0018 por página), pero en 4 de 8 corridas perdió un choque que con
  razonamiento se encuentra siempre.
- Un resultado ya analizado queda guardado en el navegador: volver a subir el mismo PDF no vuelve
  a consultar a la IA.

## 6. Límites conocidos

- **Muestra chica en escaneados.** La exactitud en páginas escaneadas se midió con un solo plano
  de prueba, con 3 choques. Los números son indicativos y no garantizan el resultado en otros
  planos.
- **Parámetros calibrados con ese plano:** umbral de gris, criterio del renglón y márgenes.
  Otros escaneos (más claros, con ruido o con texto más fino) pueden necesitar ajuste.
- **La IA no es determinista.** El mismo plano puede dar otro resultado en otra corrida: en las
  mediciones, 1 de cada 5 corridas pierde un choque o suma una marca de más. A veces inventa un
  choque sobre un rótulo limpio, visto 2 veces en 18 corridas. Por eso los avisos en páginas
  escaneadas son orientativos y pasan por la revisión humana.
- **El texto que lee la IA es aproximado:** puede leer "H=0.40" donde dice "H=2.40". Lo confiable
  es la ubicación del aviso, no la transcripción.
- **Baja resolución.** Por debajo de 140 ppi la imagen se amplía y la herramienta lo avisa.
  Ampliar no agrega detalle: con un plano real de 102 ppi se detectaron 4 de 5 choques, y las
  cotas chicas se leen mal.
- **Páginas rotadas** sólo se probaron con PDFs armados para eso, no con planos reales de CAD. Una
  imagen escaneada torcida unos grados no se endereza.
- **Los planos escaneados salen a un servicio externo** (DeepSeek). El proveedor alternativo,
  Gemini, existe en el código pero nunca se probó contra la API real.
- **Tamaño máximo del PDF: 4 MB**, por el límite de Vercel.
- **La revisión y los resultados guardados viven en el navegador.** No se comparten entre
  computadoras ni entre personas.
- **Cuentas no habilitadas:** Supabase registra al usuario al volver de Google, antes de que la
  app revise la lista. Esa cuenta no tiene sesión ni acceso, pero queda registrada.
