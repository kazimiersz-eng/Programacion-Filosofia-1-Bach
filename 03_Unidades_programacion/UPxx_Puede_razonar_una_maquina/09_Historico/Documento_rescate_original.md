SITUACIÓN DE APRENDIZAJE
¿PUEDE RAZONAR UNA MÁQUINA?
Filosofía — 1.º de Bachillerato

DOCUMENTO DE RESCATE / ESTADO ACTUAL DEL DISEÑO
================================================


0. CÓMO LEER ESTE DOCUMENTO
---------------------------

Estados:

[DECIDIDO]     Decisión ya discutida y aceptada.
[PROVISIONAL]  Solución de trabajo válida por ahora, pero pendiente de
               comprobación o desarrollo.
[PENDIENTE]    Aspecto que todavía no hemos diseñado.
[DESCARTADO]   Camino considerado y posteriormente rechazado. Se conserva
               para no volver accidentalmente a él.


1. IDEA CENTRAL
---------------

[DECIDIDO]

Título:

¿Puede razonar una máquina?

Materia:

Filosofía, 1.º de Bachillerato.

Pregunta guía:

¿Puede razonar una máquina?

La SdA no debe ser una unidad convencional de lógica a la que se añade
después una pregunta atractiva sobre máquinas. La pregunta tiene que
organizar realmente el recorrido.

Hilo conceptual:

razonamiento humano
→ formalización
→ validez
→ demostración mediante reglas
→ mecanización
→ diagnóstico del error humano
→ regreso al problema filosófico

Formulación de fondo:

La lógica permite formalizar determinadas estructuras del razonamiento.
Una vez formalizadas, ciertas operaciones pueden ejecutarse mediante reglas.
Esas operaciones pueden, además, implementarse físicamente.

Esto permite plantear dos problemas conectados:

1. Si una máquina ejecuta correctamente esas operaciones, ¿en qué sentido
   podemos decir que razona?

2. Si los humanos somos quienes llamamos "razonamiento" a esas operaciones,
   ¿por qué nuestro propio razonamiento falla de formas sistemáticas?

La SdA debe evitar el salto ilegítimo:

"una máquina puede efectuar operaciones lógicas"
→
"por tanto una máquina razona".

La mecanización muestra algo importante, pero no resuelve por sí sola el
problema filosófico. Precisamente esa insuficiencia forma parte del cierre.


2. INTUICIÓN DIDÁCTICA FUNDAMENTAL
----------------------------------

[DECIDIDO]

El recorrido tiene que poseer necesidad interna.

No:

lógica
+ electrónica
+ falacias
+ comentario de texto
+ IA/máquinas

Sí:

¿razonamos correctamente?
→ necesitamos una forma de analizar el razonamiento
→ lo formalizamos
→ podemos decidir validez
→ podemos demostrar siguiendo reglas
→ esas reglas pueden mecanizarse
→ una máquina puede ejecutar ciertas operaciones que llamamos lógicas
→ nosotros, sin embargo, seguimos razonando mal
→ ¿qué significa entonces "razonar"?

La potencia de la SdA está en esta continuidad.


3. PUNTO DE PARTIDA: WASON
--------------------------

[DECIDIDO]

Se utilizará la tarea de selección de Peter Wason.

Cartas:

E — K — 4 — 7

Regla:

"Si una carta tiene una vocal por una cara, tiene un número par por la otra."

Respuesta correcta:

E y 7.

Pero la finalidad didáctica inicial NO es comunicar la solución.

El alumnado responderá individualmente y justificará su elección.

La respuesta se conservará.

No debe corregirse/formalizarse completamente en ese momento.

Funciona como una "cápsula temporal intelectual":

respuesta intuitiva inicial
→ aprendizaje de herramientas lógicas
→ recuperación posterior
→ autodiagnóstico.

La vuelta posterior a Wason es esencial.

La pregunta final no será simplemente:

"¿Cuál era la respuesta correcta?"

sino:

"Con las herramientas que ahora tienes, ¿qué hizo exactamente tu yo de
hace unas sesiones?"

Valor didáctico:

- rompe la asimetría simplista "profesor sabe / alumno no sabe";
- muestra que la intuición no garantiza buen razonamiento;
- proporciona una evidencia antes/después;
- permite introducir después el sesgo de confirmación sin convertirlo
  en una definición memorizada.


4. SEGUNDO PROBLEMA INICIAL
---------------------------

[DECIDIDO]

Junto a Wason se emplearán argumentos con:

- conclusión verdadera;
- inferencia inválida.

Finalidad:

hacer visible desde el comienzo la diferencia entre:

- que una conclusión sea verdadera;
- que una conclusión parezca razonable;
- que la conclusión se siga de las premisas.

Esto genera la necesidad de disponer de un criterio independiente de
nuestra intuición.


5. LENGUAJE FORMAL
------------------

[DECIDIDO]

Se trabaja con L0.

Incluye:

- variables proposicionales;
- negación: ~
- los cinco conectores diádicos básicos utilizados habitualmente en clase.

[PROVISIONAL]

Debe fijarse en el documento definitivo la notación concreta de los cinco
conectores para que sea idéntica en:

- explicaciones;
- ejercicios;
- evaluación;
- calculadora lógica;
- futura plataforma.

Principio de diseño:

la plataforma nunca debe decidir ni alterar la notación lógica.


6. SEMÁNTICA Y VALIDEZ
----------------------

[DECIDIDO]

Se trabajan:

- formalización;
- interpretación de fórmulas;
- tablas de verdad;
- verdad y falsedad;
- conectiva principal y estructura de fórmulas;
- validez de argumentos;
- contraejemplo.

Idea central:

Un argumento es inválido cuando existe al menos una valoración en la que
las premisas son verdaderas y la conclusión es falsa.

El contraejemplo es una herramienta central porque permite mostrar la
invalidez y posteriormente reaparece en el diagnóstico de falacias formales.

Debe quedar muy clara la distinción:

VERDAD: propiedad/valor de proposiciones en una interpretación.

VALIDEZ: relación entre premisas y conclusión.

Una conclusión verdadera no convierte en válido el argumento empleado
para llegar a ella.


7. DEDUCCIÓN NATURAL
--------------------

[DECIDIDO]

Alcance real que usa el profesor:

- introducción y eliminación de los cinco conectores;
- reglas de negación correspondientes;
- doble negación.

No se reducirá artificialmente el sistema para que quepa en una
temporalización prefijada.

La progresión debe conducir desde:

- lectura de derivaciones;
- aplicación guiada de reglas;

hasta:

- derivaciones mixtas;
- elección autónoma de qué regla utilizar.

Principio importante:

No basta con que el alumno aplique una regla cuando el ejercicio ya le dice
qué regla toca.

La autonomía aparece cuando tiene que decidir qué transformación necesita.

[PROVISIONAL]

Se prevén tres sesiones específicas de deducción natural y una sesión
posterior que puede servir de consolidación si el grupo la necesita.

No se ha fijado todavía qué reglas exactas entran en cada una de las tres
sesiones.

Eso deberá decidirse atendiendo a dificultad didáctica, no repartiendo
mecánicamente conectores por sesión.


8. MECANIZACIÓN
---------------

[DECIDIDO]

La mecanización NO se convertirá en una unidad de electrónica.

Su función conceptual es mostrar:

una operación estudiada como relación formal
puede representarse mediante estados físicos/computacionales.

Recorrido conceptual:

fórmula
→ operación lógica
→ valores
→ implementación
→ circuito / paso de corriente.

Se utilizará la calculadora lógica ya construida por el profesor.

La calculadora incluye representación gráfica del paso de corriente.

Esto permite que el alumnado observe la relación entre:

- fórmula;
- valores;
- operación;
- comportamiento físico/computacional.

La mecanización debe funcionar como prueba de existencia del puente:

LÓGICA → MÁQUINA

y no como aprendizaje técnico independiente.


9. NAND
-------

[DECIDIDO]

NAND tiene dos funciones distintas.

Para todo el grupo:

- ejemplo conceptual de mecanización;
- permite mostrar que las operaciones lógicas pueden reducirse y realizarse
  mediante una base funcional muy restringida;
- no exige desarrollar ampliamente electrónica ni diseño de circuitos.

Ampliación extraordinaria:

- construir una fórmula en términos exclusivamente de NAND;
- sin barra de Sheffer;
- utilizando notación lógica mínima.

En el sistema actual del profesor esta tarea se puntúa por encima del 10
en el examen.

Por tanto:

NAND NO es puerta de aprobado.

NAND NO condiciona el aprendizaje mínimo.

NAND NO merece dos sesiones.

La comprensión del puente lógica-máquina sí pertenece a la SdA.

La construcción efectiva exclusivamente con NAND queda como ampliación.


10. FALACIAS Y SESGOS
---------------------

[DECIDIDO]

No se hará un catálogo de falacias.

Se trabajarán específicamente:

1. Afirmación del consecuente.
2. Negación del antecedente.

Estas dos se introducen porque pueden diagnosticarse directamente mediante
las herramientas de validez ya adquiridas, especialmente el contraejemplo.

Secuencia:

primero se demuestra el defecto;
después se da nombre al patrón.

No al revés.

Se trabajará también:

3. Sesgo de confirmación, conectado con Wason.
4. Falacia de la falacia, como límite del diagnóstico.

Distinción fundamental:

FALACIA:
defecto de un argumento.

SESGO:
tendencia sistemática del razonador.

No son el mismo nivel de análisis.

Los sesgos pueden ayudar a explicar por qué producimos o aceptamos ciertos
razonamientos, pero no deben confundirse con propiedades formales del
argumento.

Corrección importante ya acordada:

NO debe hablarse de "diagnosticar un sesgo mediante contraejemplo".

El contraejemplo sirve para demostrar invalidez.

El sesgo exige otra clase de evidencia, por ejemplo un patrón de selección
o de conducta inferencial.

Distinción de herramientas:

argumento formal
→ invalidez
→ valoración / contraejemplo

razonador
→ sesgo
→ patrón de respuesta o conducta

argumentación real
→ fuerza/calidad de las razones
→ reconstrucción y evaluación.


11. FALACIA DE LA FALACIA
-------------------------

[DECIDIDO]

Debe aparecer porque marca un límite epistemológico importante:

mostrar que un argumento es inválido o falaz
NO demuestra que su conclusión sea falsa.

La lógica puede destruir una justificación sin haber resuelto la verdad
de la conclusión.

Esto sirve además para impedir que "falacia" se convierta en arma retórica.


12. WALTON / ARGUMENTACIÓN INFORMAL
-----------------------------------

[DESCARTADO PARA ESTA SDA, SALVO EVENTUAL AMPLIACIÓN]

Se consideró utilizar esquemas argumentativos y preguntas críticas al estilo
de Walton.

Ejemplo:

un argumento de autoridad no se rechaza por llevar la etiqueta
"argumento de autoridad", sino que se examina mediante preguntas críticas.

La idea se considera valiosa.

Sin embargo, se decidió no desarrollar ese bloque aquí porque abriría otra
unidad:

- argumentación defeasible;
- autoridad;
- carga de prueba;
- fuerza de razones;
- preguntas críticas.

Puede reservarse para otra SdA o ampliación.

Motivo:

la SdA actual ya posee una línea conceptual muy fuerte y su principal riesgo
es querer contener dos unidades y media dentro de una.


13. PRODUCTO FINAL
------------------

[DECIDIDO EN SU FUNCIÓN; PROVISIONAL EN SU FORMATO]

Producto:

DICTAMEN FILOSÓFICO
"¿Puede razonar una máquina?"

No se evaluará que el alumno responda necesariamente "sí" o "no".

Debe justificar qué puede sostener.

Operaciones intelectuales que debe contener:

1. Identificar qué operación lógica realiza efectivamente la máquina.
2. Explicar por qué podemos comprobar formalmente su corrección.
3. Explicar en qué sentido esa operación coincide con algo que hacemos al
   razonar.
4. Identificar qué aspectos del razonamiento NO quedan demostrados por la
   mecanización estudiada.
5. Distinguir lo que la evidencia permite concluir de lo que excedería esa
   evidencia.
6. Formular una posición razonada sobre si resulta apropiado decir que la
   máquina "razona".

Principio evaluativo central:

afirmar solamente aquello que las razones disponibles permiten afirmar.

[PENDIENTE]

Formato definitivo:

- escrito;
- oral;
- combinación;
- extensión;
- modo de entrega.

No debe decidirse hasta concretar qué forma es más barata y fiable para
observar las operaciones intelectuales anteriores.


14. TEMPORALIZACIÓN ACTUAL
--------------------------

[PROVISIONAL FUERTE]

Previsión actual:

11 sesiones de aproximadamente 55 minutos.

No se fuerza la SdA a 10 sesiones.

Mapa:

SESIÓN 1
¿Razonamos tan bien como creemos?

- Wason.
- Justificación individual.
- Argumentos con conclusión verdadera e inferencia inválida.
- Wason no se corrige todavía.

Evidencia:
respuesta inicial razonada.


SESIÓN 2
¿Cómo representamos la forma de un razonamiento?

- L0.
- Formalización.
- Estructura proposicional.
- Conectiva principal.
- Traducción lenguaje natural ↔ lenguaje formal.

Evidencia:
ejercicios/ficha de formalización.


SESIÓN 3
¿Cómo sabemos qué dice una fórmula en cada caso?

- Semántica.
- Interpretación.
- Tablas de verdad.

Evidencia:
tablas construidas e interpretadas.


SESIÓN 4
¿Qué hace válido a un argumento?

- Premisas y conclusión.
- Verdad frente a validez.
- Decisión mediante tabla.
- Búsqueda de contraejemplos.

Evidencia:
diagnóstico de argumentos y contraejemplos.


SESIÓN 5
¿Podemos razonar aplicando reglas? I

- Inicio de deducción natural.
- Lectura de derivaciones.
- Primeras construcciones guiadas.

Evidencia:
derivaciones guiadas.


SESIÓN 6
¿Podemos razonar aplicando reglas? II

- Ampliación del sistema.
- Menos andamiaje.
- Combinación de reglas.

Evidencia:
derivaciones graduadas.


SESIÓN 7
¿Podemos razonar aplicando reglas? III

- Sistema utilizado por el profesor:
  introducción/eliminación de los cinco conectores + doble negación.
- Problemas mixtos.
- No se indica qué regla toca.

Evidencia:
derivaciones autónomas.


SESIÓN 8
¿Puede hacerse físicamente lo que hacemos con símbolos?

- Puente lógica-computación.
- Calculadora lógica.
- Manipulación de valores.
- Visualización del paso de corriente.
- Relación fórmula-operación-circuito.
- NAND como demostración conceptual.
- Construcción con NAND solo como ampliación >10.

Evidencia:
explicación breve del puente símbolo-máquina.


SESIÓN 9
Entonces, ¿por qué nosotros razonamos mal?

- Recuperación de la respuesta original de Wason.
- Reconstrucción del razonamiento inicial.
- Afirmación del consecuente.
- Negación del antecedente.
- Diagnóstico mediante contraejemplo.
- Distinción falacia/sesgo.
- Sesgo de confirmación.
- Falacia de la falacia.

Evidencia:
autodiagnóstico comparado con la respuesta inicial.


SESIÓN 10
Consolidación y transferencia.

Es deliberadamente flexible.

Si la deducción natural necesita recuperación:
- consolidación;
- corrección;
- nueva práctica.

Si el grupo posee suficiente autonomía:
- problema nuevo;
- selección autónoma de herramientas;
- preparación de la síntesis final.

Evidencia:
tarea de transferencia.

La sesión 10 NO debe rellenarse artificialmente ahora.


SESIÓN 11
Entonces, ¿puede razonar una máquina?

- Regreso explícito a la pregunta inicial.
- Síntesis de toda la investigación.
- Elaboración del dictamen filosófico.

Evidencia:
producto final.


15. ESTRUCTURA GLOBAL DE LAS 11 SESIONES
----------------------------------------

[DECIDIDO]

Cuatro movimientos:

I. DESESTABILIZACIÓN

Sesión 1.

Descubro que mi intuición no garantiza que razone bien.


II. CONSTRUCCIÓN DE HERRAMIENTAS

Sesiones 2-7.

formalizo
→ interpreto
→ evalúo validez
→ demuestro.


III. GIRO

Sesiones 8-9.

La máquina puede ejecutar determinadas operaciones formales.

El ser humano, en cambio, puede equivocarse al razonar.

Esto obliga a revisar qué significa "razonar".


IV. TRANSFERENCIA Y SÍNTESIS

Sesiones 10-11.

Aplico las herramientas fuera de sus ejercicios de entrenamiento y regreso
a la pregunta filosófica inicial.


16. EVIDENCIAS
--------------

[DECIDIDO EN SU ARQUITECTURA; PROVISIONAL EN DETALLES DE CALIFICACIÓN]

No deben existir once "productos" porque haya once sesiones.

Las evidencias se agrupan en cinco grandes piezas.


A. ANTES / DESPUÉS: WASON

E1:
respuesta inicial.

E6:
autodiagnóstico posterior.

Deben concebirse como una única evidencia longitudinal:

esto pensaba
→ estas herramientas adquirí
→ esto puedo diagnosticar ahora.


B. CUADERNO LÓGICO

Agrupa:

E2:
formalización y tablas.

E3:
validez y contraejemplo.

E4:
deducción natural.

No es necesario convertir cada ficha en una nota diferente.


C. MECANIZACIÓN

E5:

Explicación breve del puente lógica-máquina.

Puede ser una tarea muy pequeña o una pregunta de salida.

La sesión 8 no debe engordar artificialmente la evaluación.


D. TRANSFERENCIA

E7:

Problema nuevo en el que el alumno tenga que escoger qué herramienta lógica
utilizar.

Finalidad:

comprobar si ha aprendido lógica o simplemente tipos de ejercicios.


E. SÍNTESIS FILOSÓFICA

E8:

Dictamen "¿Puede razonar una máquina?"

No debe volver a demostrar exhaustivamente que sabe hacer tablas o
derivaciones.

Eso ya debe estar acreditado.

Aquí interesa la delimitación razonada de una conclusión filosófica.


17. PROGRESIÓN DE LOGRO
-----------------------

[DECIDIDO COMO ARQUITECTURA GENERAL]

SUELO / APROBADO

El alumno puede:

- formalizar;
- interpretar mediante tablas;
- distinguir verdad y validez;
- determinar validez;
- mostrar invalidez mediante contraejemplo;
- explicar las falacias formales trabajadas.


NIVEL MEDIO

Además:

- construye derivaciones mediante deducción natural;
- selecciona reglas con creciente autonomía;
- reconstruye razonamientos;
- distingue defecto formal del argumento y sesgo del razonador.


TECHO ORDINARIO

Además:

- relaciona formalización y mecanización;
- transfiere herramientas a situaciones nuevas;
- formula una respuesta filosóficamente matizada al problema inicial;
- distingue cuidadosamente evidencia y conclusión.


AMPLIACIÓN EXTRAORDINARIA

- construcción de fórmulas exclusivamente mediante NAND;
- situada fuera de la escala ordinaria, como en la práctica actual del
  profesor.


18. CONEXIÓN CURRICULAR
-----------------------

[PROVISIONAL: PROCEDE DE LA PROPUESTA DEL PROFESOR Y DEBE CONTRASTARSE
CON EL TEXTO LITERAL DEL DECRETO]

Conexión planteada:

Competencia específica 3.

Criterios:
3.1
3.2
3.3
3.4

Saber básico:
B.1, relativo al razonamiento y argumentación, lógica formal, falacias,
sesgos y pensamiento crítico.

Criterio 7.1:
posible conexión especialmente en la fase de mecanización, por abordar un
problema desde distintos campos del saber.

Observación del profesor:

la numeración de la competencia 3 no se ve afectada por el desajuste que
había detectado previamente en las competencias 1 y 2.

Correspondencia provisional de evidencias:

Sesión 1 / Wason:
3.2 como punto de partida/diagnóstico.

Formalización, tablas, validez, deducción:
3.1.

Mecanización:
3.1 y 7.1.

Autodiagnóstico:
3.2, 3.3 y quizá 3.4.

Transferencia:
3.1-3.3 según tarea definitiva.

Dictamen final:
3.1-3.4 y 7.1, pendiente de comprobación literal.

IMPORTANTE:

No fabricar correspondencias curriculares para rellenar una tabla.

Especialmente el criterio 3.4 debe revisarse contra su literal exacto.


19. CRITERIO 3.4 Y CONDUCTA ARGUMENTATIVA
-----------------------------------------

[IDEA VALIOSA, TODAVÍA PROVISIONAL]

Se planteó que determinadas dimensiones puedan evaluarse mediante conducta
argumentativa real, por ejemplo:

- aceptar un contraejemplo pertinente;
- revisar una posición;
- no mantener una conclusión más allá de lo que justifican las razones.

Esto puede ser más filosóficamente significativo que evaluar "valores"
declarados.

Pero NO debe fijarse todavía como uso del 3.4 hasta leer el criterio literal.


20. PLANTILLA MAESTRA DE SESIÓN
-------------------------------

[DECIDIDO COMO ESTRUCTURA DE TRABAJO, PENDIENTE DE PRUEBA CON SESIONES
REALES]

La plantilla debe separar:

A. Capa docente.
B. Capa del alumno.
C. Metadatos/recursos.

Objetivo:

que una misma sesión pueda posteriormente trasladarse a:

- eXeLearning;
- Moodle;
- web;
- PDF;
- otro LMS;
- documento impreso;

sin rehacer el diseño.


20.1 IDENTIFICACIÓN

Sesión:
Título/pregunta:
Duración prevista:
Posición en la secuencia:
Requisitos previos:


20.2 FUNCIÓN DE LA SESIÓN

Problema con el que entra el alumnado:

¿Qué cuestión está sin resolver al comenzar?

Aprendizaje nuclear:

¿Qué puede hacer o distinguir al terminar que antes no podía?

Intentar que exista un aprendizaje principal, aunque la sesión incluya
varias tareas.

Qué deja abierto:

¿Qué nuevo problema justifica la siguiente sesión?


20.3 PARTE VISIBLE PARA EL ALUMNADO

Pregunta de la sesión.

Situación o problema.

Actividad inicial.

Instrucciones.

Agrupamiento:

- individual;
- pareja;
- grupo;
- puesta en común.

Producción esperada.


20.4 HERRAMIENTAS NECESARIAS

Concepto/procedimiento.

Notación.

Ejemplo trabajado.

El ejemplo debe mostrar:

- procedimiento;
- justificación;

y no solo resultado.


20.5 PRÁCTICA

Tres escalones:

A. RECONOCER

La dificultad nueva aparece aislada.


B. APLICAR

Problemas completos próximos al ejemplo.


C. DECIDIR

El alumno elige qué herramienta necesita.

Esta tercera capa es especialmente importante en validez y deducción natural.


20.6 COMPROBACIÓN

Pequeña tarea para responder:

"¿Se ha producido el aprendizaje nuclear de esta sesión?"

No tiene por qué calificarse.

Debe distinguirse práctica de evidencia evaluativa.


20.7 EVIDENCIA

Código:
Producción:
¿Se conserva?
¿Es evaluable?
¿Está integrada en otra evidencia?
Criterio asociado:


20.8 INTERVENCIÓN DOCENTE

ANTES:

- materiales;
- preparación;
- recursos que deben funcionar.

DURANTE:

- qué presenta el profesor;
- qué no revela aún;
- preguntas clave;
- errores interesantes;
- momento de explicación/institucionalización.

DESPUÉS:

- qué recoge;
- qué observa;
- qué necesita saber antes de la sesión siguiente.


20.9 DIFICULTADES PREVISIBLES

Formato:

Dificultad observable
→ qué significa
→ respuesta docente.

No convertir este apartado en una lista genérica de "atención a la diversidad".

Deben ser dificultades reales del aprendizaje concreto.


20.10 AMPLIACIÓN

Solo cuando tenga sentido.

No todas las sesiones necesitan una ampliación.

Ejemplo claro:

sesión 8
→ construcción con NAND.


20.11 RECURSOS

Cada recurso debe tener identidad independiente de la plataforma.

Formato orientativo:

ID
Nombre
Tipo
Función

Ejemplo:

R08_calculadora_logica

La plataforma enlaza o inserta el recurso, pero el recurso no "pertenece"
a la plataforma.


20.12 REGISTRO DE REVISIÓN

Funcionó:
No funcionó:
Tiempo real:
Errores no previstos:
Cambiar para próxima aplicación:

Finalidad:

que la SdA pueda evolucionar después de usarse realmente.


21. ARQUITECTURA DOCUMENTAL / PORTABILIDAD
------------------------------------------

[DECIDIDO]

No construir primero la SdA dentro de una plataforma.

Debe existir una versión maestra independiente.

Separación:

DOCUMENTO MAESTRO
|
+-- CAPA DOCENTE
|   |
|   +-- función de la sesión
|   +-- currículo
|   +-- criterios
|   +-- intervención
|   +-- dificultades
|   +-- evaluación
|   +-- revisión
|
+-- CAPA ALUMNO
    |
    +-- pregunta
    +-- problema
    +-- explicación
    +-- ejemplo
    +-- práctica
    +-- comprobación
    +-- evidencia/entrega
    +-- ampliación
    +-- recursos

Principio:

la plataforma es una capa de publicación, no la propietaria del contenido.


22. ESTRUCTURA DE RECURSOS PROPUESTA
------------------------------------

[PROVISIONAL]

SDA_Puede_razonar_una_maquina/
|
+-- 00_SdA_docente/
|
+-- 01_Wason/
|
+-- 02_Formalizacion/
|
+-- 03_Tablas_validez/
|
+-- 04_Deduccion_natural/
|
+-- 05_Mecanizacion/
|   |
|   +-- calculadora_logica
|
+-- 06_Diagnostico/
|
+-- 07_Producto_final/
|
+-- evaluacion/

Principio:

la calculadora, las fichas, los textos y demás recursos deben existir
independientemente de eXeLearning, Google Sites, Moodle, etc.

La plataforma debe apuntar hacia ellos o integrarlos, no convertirse en
su única ubicación conceptual.


23. PROBLEMA DE DISPERSIÓN DE MATERIALES
----------------------------------------

[DECIDIDO COMO CRITERIO DE DISEÑO]

El profesor ya posee materiales de Filosofía distribuidos entre varios
lugares, entre ellos GitHub y páginas web.

Por tanto, introducir eXeLearning u otra plataforma NO debe generar otra
capa de dispersión.

La solución buscada es:

DOCUMENTO MAESTRO = mapa estable

RECURSOS = objetos identificables y reutilizables

PLATAFORMA = forma concreta de publicación/distribución


24. DECISIONES DESCARTADAS IMPORTANTES
---------------------------------------

[DESCARTADO]
Dedicar dos sesiones a mecanización/NAND.

Motivo:
en la práctica real del profesor NAND ocupa poco tiempo y funciona como
extensión conceptual/ampliación. La calculadora ya hace visible el puente.


[DESCARTADO]
Hacer NAND condición de aprobado.

Motivo:
actualmente está deliberadamente situada por encima del 10.


[DESCARTADO]
Convertir la SdA en una unidad de electrónica.

Motivo:
el circuito sirve para mostrar mecanización de operaciones lógicas, no para
cambiar el objeto disciplinar.


[DESCARTADO]
Catálogo de falacias.

Motivo:
favorece memorización de nombres y uso de "falacia" como carta retórica.


[DESCARTADO]
Tratar falacias y sesgos como si fueran fenómenos del mismo nivel.

Motivo:
las primeras caracterizan argumentos; los segundos caracterizan tendencias
del razonador.


[DESCARTADO]
Diagnosticar sesgos con contraejemplos.

Motivo:
el contraejemplo demuestra invalidez; no demuestra por sí mismo un sesgo
psicológico.


[DESCARTADO]
Usar ampliamente Walton en esta SdA.

Motivo:
es valioso, pero abre un bloque distinto de argumentación informal y haría
la unidad excesiva.


[DESCARTADO]
Que el producto final sea simplemente reconstruir un editorial o discurso.

Motivo:
esa tarea podría pertenecer a cualquier unidad de argumentación y no cierra
necesariamente la pregunta "¿Puede razonar una máquina?".


[DESCARTADO]
Una rúbrica/producto/notita por cada sesión.

Motivo:
actividad, práctica y evidencia evaluativa no son la misma cosa.


[DESCARTADO]
Fijar exactamente 10 sesiones y comprimir deducción natural para que encaje.

Motivo:
la temporalización debe responder al aprendizaje real, no a una cifra
estética.


[DESCARTADO]
Introducir primero el material directamente en eXeLearning/Moodle/web.

Motivo:
dificultaría reutilización, mantenimiento y eventual cambio de plataforma.


[DESCARTADO]
Convertir el dictamen final en otra prueba exhaustiva de tablas y
deducciones.

Motivo:
esas destrezas ya deben estar acreditadas; el producto final debe observar
transferencia y juicio filosófico.


25. ASPECTOS PENDIENTES
-----------------------

[PENDIENTE]

1. Notación exacta de los cinco conectores diádicos.

2. Reparto detallado de reglas de deducción natural entre sesiones 5, 6 y 7.

3. Diseño concreto de ejercicios y gradación.

4. Prueba de la plantilla con tres sesiones diferentes:
   - sesión 1: Wason;
   - sesión 4: validez/contraejemplo;
   - sesión 8: mecanización/calculadora.

5. Desarrollo completo de la sesión 1.

6. Función definitiva de la sesión 10 después de observar el desarrollo
   de 2-9.

7. Formato exacto del dictamen final.

8. Instrumentos de evaluación.

9. Ponderaciones/calificación.

10. Literal exacto del decreto.

11. Correspondencia final:
    competencia específica
    ↔ criterios
    ↔ saberes
    ↔ evidencias.

12. Resolución específica del criterio 3.4.

13. Medidas de acceso/apoyo y dificultades específicas por sesión.

14. Plataforma final.

15. Formatos de exportación.

16. Desarrollo de recursos para alumnado.

17. Versión específica para programación/oposiciones.


26. SIGUIENTE PASO ACORDADO ANTES DE LA INTERRUPCIÓN
----------------------------------------------------

No desarrollar todavía las once sesiones.

Primero probar la plantilla en tres sesiones de naturaleza muy diferente:

- sesión 1: problemática/diagnóstica;
- sesión 4: técnico-conceptual;
- sesión 8: interactiva/mecanización.

La primera en desarrollarse debe ser la SESIÓN 1.

Restricción esencial:

Wason se plantea, se responde y la respuesta se conserva.

NO se explica todavía completamente por qué E y 7 son la respuesta correcta.

La explicación debe ganarse mediante las herramientas que se desarrollan
en las sesiones posteriores.


27. PRINCIPIO DE CONSOLIDACIÓN PARA CONTINUAR EL TRABAJO
--------------------------------------------------------

A partir de este punto debe existir una fuente canónica.

Cada decisión nueva debe producir uno de estos efectos:

A. añade algo nuevo;

B. convierte algo PENDIENTE en PROVISIONAL o DECIDIDO;

C. sustituye una decisión provisional anterior;

D. registra explícitamente un camino como DESCARTADO.

No debe conservarse una propuesta antigua como si siguiera vigente cuando
una decisión posterior la haya reemplazado.

El objetivo final NO es que el profesor tenga que reconstruir la SdA
"pescando" fragmentos de una conversación.

El objetivo es terminar con:

1. Documento maestro.
2. Matriz de sesiones.
3. Plantilla de sesión.
4. Registro de decisiones.
5. Sesiones desarrolladas.
6. Recursos identificados.
7. Versión curricular/para oposición.
8. Versión publicable para alumnado/plataforma.


FIN DEL DOCUMENTO DE RESCATE
============================