# Acuerdos y distribución de plazas

**International ▸ Institutions ▸ Agreements**: todo lo que su institución puede ofrecer a sus
estudiantes, en cuatro familias de acuerdos — **IIA** (Erasmus+), **Bilateral**, **Double Degree**
y **Paying** (movilidad de pago). Cada acuerdo lleva sus plazas, repartidas por año, nivel,
periodo y ámbito: son ellas las que sus estudiantes ven y solicitan.

## La lista de sus acuerdos

**Para qué sirve.** Todos sus acuerdos, con todos los socios juntos, en una sola tabla.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Bajo el título, el recuento: cuántos acuerdos y cuántos por familia.
Una fila por acuerdo: socio, familia (**Source**), estado, inicio de validez, documento
firmado, y **Places** — la suma de las plazas de la fila, fijada a la derecha, totalizada al pie
de la tabla. Una veintena de columnas se añaden a petición: fin de validez, firmado o no,
país, región, nivel, idioma exigido, pruebas aceptadas, plazas de estudiantes / docentes /
personal, y las cuatro dimensiones del reparto — especialidad, etiqueta de nivel, periodo,
año. Cada columna se ordena y se filtra, y el pie de la tabla cuenta lo que usted ve.

- **Abrir una fila** despliega las condiciones de cooperación del acuerdo, con un enlace al
  acuerdo en sí.
- La columna **Document** permite subir el convenio firmado.
- Un valor de reparto — un periodo, una etiqueta de nivel — lleva al reparto de las plazas
  de ese acuerdo.

![Lista consolidada de los acuerdos](../assets/screenshots/accords-liste.png)

*Sus acuerdos, con el recuento por familia bajo el título y el total de plazas al pie.*

**Actuar sobre varios acuerdos.** Marque filas: **Change status** los desactiva — ya no
ofrecen plazas y salen de la búsqueda de los estudiantes, no se borra nada — o los reactiva.
**Delete** los envía a la papelera, con sus archivos y sus condiciones; un acuerdo cuyas
plazas siguen repartidas se rechaza, y la pantalla dice cuál. La papelera se abre desde el
menú «…».

Un **IIA** no se modifica desde aquí: se negocia en la red EWP. Un acuerdo redactado por su
socio tampoco: solo él puede cambiarlo. La pantalla se lo indica antes de confirmar.

**Caso de uso.**
> A final de año, la oficina filtra el fin de validez por 2026, marca los acuerdos bilaterales
> que no se renovarán y los desactiva de una sola vez.


## Crear un acuerdo

**Cómo funciona.** El **+** de la barra de herramientas pregunta primero con qué socio, luego
la familia de acuerdo — **IIA**, **Bilateral**, **Double Degree** o **Paying mobility** — y
abre el formulario que le corresponde. El mismo botón existe en la ficha del socio, que
ya conoce la institución.


## Acuerdos Erasmus+ (IIA)

**Para qué sirve.** El acuerdo interinstitucional Erasmus+, intercambiado con su socio por
la red [EWP](../ewp/ewp.md).

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Un IIA se crea o se importa, y luego lleva uno o varios bloques de
movilidad — estudios, prácticas, personal — cada uno con sus idiomas esperados, sus ámbitos,
sus requisitos previos y su cupo de plazas. Sus pantallas muestran sus condiciones, su estado
de aprobación en las dos instituciones, el historial de sus intercambios con la red, y
sus plazas.

**Caso de uso.**
> La oficina registra un intercambio Erasmus+ con TU Munich: 3 plazas de Máster en ingeniería,
> inglés B2 exigido, intercambiado con el socio por EWP.


## Distribución de plazas (matriz de reparto)

**Para qué sirve.** En lugar de una cifra global, la institución reparte las plazas
negociadas en una tabla precisa: año académico, nivel de estudios, periodo de
movilidad y ámbito (ISCED). Es ese reparto el que alimenta la tabla de las
plazas mostrada al estudiante y el que garantiza que se respete el tope anual de cada
acuerdo.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** En la página de distribución de plazas de un intercambio, el
coordinador rellena una matriz (año × ámbito × nivel × periodo). El sistema
controla el tope anual de cada bloque de movilidad antes de guardar, actualiza
las celdas afectadas y agrupa los niveles por marco EQF para que los programas
emparentados permanezcan juntos. El resultado se ve de inmediato del lado del estudiante.

![Matriz de distribución de plazas de un acuerdo](../assets/screenshots/places-matrice.png)

*La tabla de reparto: en columnas los años divididos por periodo, en filas sus niveles de estudios agrupados por marco europeo. El balance del pie señala en rojo que se supera el tope anual negociado.*

**Caso de uso.**
> Un socio concede 4 plazas: la oficina asigna 2 en Máster / Semestre 1 y
> 2 en Máster / Semestre 2 para 2026/2027; el estudiante ve exactamente ese
> reparto en la ficha del socio.

### Las plazas de personal no se reparten

**Por qué.** La matriz es una tabla **nivel de estudios × periodo**. Un docente
no pertenece a ninguna promoción: ninguna casilla puede acogerlo. La tabla se
rellenaba, pues, por defecto, a falta de decir que no servía para nada.

**Cómo funciona.** Un acuerdo que **solo** lleva movilidad de personal
ya no muestra matriz, y la pantalla lo explica. Un acuerdo sin ninguna condición
conserva la suya: el límite es «hay condiciones, pero ninguna para los
estudiantes».

**La dotación negociada sigue siendo legible.** Es un dato real del acuerdo, negociado
por público, y las tablas **Agreements** e **Institutions** la muestran ahora en
**tres columnas** donde una sola las sumaba:

| Columna | Lo que cuenta |
|---|---|
| **estudiantes** | estudios y prácticas juntos — un solo público desde el punto de vista del coordinador |
| **docentes** | movilidad de docencia |
| **personal** | formación del personal |

Un guion, y no un cero, cuando no hay acuerdo para ese público: un cero se
leería como una dotación negociada a cero.

!!! warning "Dos cifras vecinas, dos sentidos"
    Estas tres columnas dicen lo que se ha **firmado**. La columna **Places / year**, justo
    al lado, cuenta lo que se ha **repartido** en las matrices. Un acuerdo podía mostrar
    28 plazas, de las cuales 24 de formación del personal, sin que nada lo dijera.

### Una plaza lleva el lugar al que está destinada

**Cómo funciona.** Una plaza pertenece a su acuerdo y designa **el lugar** donde
se espera al estudiante. Cuando un socio tiene varias
[ciudades](partenaires.md#las-ciudades-de-un-socio), las matrices de esas ciudades
**se apilan en la misma página**, anunciando cada una lo que ya lleva —
la propia institución cuenta entre los lugares, etiquetada **Main**.

Tres campus no añaden, pues, tres acuerdos, y un acuerdo rescindido deja de
distribuir sus plazas, sea cual sea su familia.

## Acuerdos bilaterales

**Para qué sirve.** Gestiona las colaboraciones fuera de Erasmus que se basan en una
verdadera negociación entre dos instituciones, con su propia distribución de plazas. Cubre las
cooperaciones fuera de la red EWP/Erasmus.

**Para quién.** <span class="al-audience">responsable de RI / socio</span>

**Cómo funciona.** Usted redacta el acuerdo y luego lo **publica**: está activo
de inmediato. No espera la aprobación del socio — un acuerdo bloqueado porque el otro
lado no se conecta sería un acuerdo que no existe. Se rellena una matriz de distribución de
plazas para las movilidades de estudiantes. Hay disponible una importación con vista previa.

Un acuerdo se **desactiva** cuando ya no debe servir, y se reactiva: es reversible.

**Caso de uso.**
> Una escuela francesa firma un intercambio bilateral con un socio brasileño fuera de
> Erasmus; el lado francés lo publica y luego reparte 2 plazas de Máster en Semestre 1.


## Dobles titulaciones

**Para qué sirve.** Gestiona las colaboraciones de doble titulación, donde el estudiante
obtiene un título en las dos instituciones a lo largo de varios años: fases anuales, plan de
estudios común, condiciones de titulación y tribunal común. Un marco distinto del de un simple
intercambio.

**Para quién.** <span class="al-audience">responsable de RI / socio</span>

**Cómo funciona.** Como un acuerdo bilateral, está **activo desde su publicación**,
con una invitación dirigida al firmante del socio. El acuerdo lleva la información de plan de
estudios, de titulación, de tribunal, de nivel EQF y de duración, así como fases anuales
(Año 1 / Año 2). Las plazas se reparten mediante una matriz específica. Hay disponible una
importación con vista previa.

**Caso de uso.**
> Una doble titulación de Máster con Georgia Tech de 2 años: el estudiante parte en 2.º año;
> la oficina sigue cada fase y distribuye las plazas anuales.


## Movilidad de pago (study abroad)

**Para qué sirve.** Gestiona las colocaciones de pago tipo «study abroad», donde el estudiante
abona tasas de matrícula a la institución de acogida y donde la institución de origen
controla el acuerdo de principio a fin. Distingue la movilidad que genera gastos
del intercambio Erasmus gratuito.

**Para quién.** <span class="al-audience">responsable de RI (creación) · estudiante (consulta del precio)</span>

**Cómo funciona.** El coordinador redacta y luego publica el acuerdo (un solo propietario,
sin fase de negociación entre dos): importe de las tasas, divisa, subtipo (colocación
individual o gran flujo), duración y tipo de movilidad. A continuación reparte las plazas
mediante la matriz de distribución. Cuando una institución ofrece movilidad de pago, esas
ofertas son visibles del lado del estudiante (en «Find your exchange») con su precio orientativo, para
que el estudiante conozca el coste antes de presentar su candidatura. Hay disponible una importación con vista previa.

**Caso de uso.**
> Un socio en Estados Unidos donde el estudiante paga 12 000 $ de tasas: la oficina
> lo registra como acuerdo de pago «study abroad» y publica 5 plazas para el año.


## Justificantes de las condiciones de un acuerdo

**Para qué sirve.** Conservar, en el propio acuerdo, los documentos que
acreditan sus condiciones: el convenio firmado, una adenda, un intercambio de
cartas, un baremo de tasas.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Cada acuerdo — bilateral, doble titulación o movilidad
de pago — dispone de un espacio para subir archivos en su pantalla de condiciones. Los documentos
quedan ahí vinculados al acuerdo, con independencia de los expedientes de los estudiantes, y siguen
consultables incluso cuando el acuerdo llega a su vencimiento.

**Caso de uso.**
> El coordinador sube el convenio firmado al acuerdo de doble titulación;
> dos años más tarde, su sucesor encuentra el documento sin tener que rebuscar en
> los archivos del servicio.

## Importaciones CSV de los acuerdos

**Para qué sirve.** Cargar acuerdos en masa desde una hoja de cálculo en lugar de uno por uno, con una
vista previa antes de escribir.

**Para quién.** <span class="al-audience">responsable de RI</span>

**Cómo funciona.** **Settings ▸ Imports** (véase [Importar un archivo](parametres.md#importar-un-archivo)) importa cada familia de acuerdos; la antigua página **Settings ▸ Integrations** ofrece también una importación por familia: IIA,
bilateral, doble titulación y movilidad de pago, cada una con su plantilla de archivo. El archivo
se controla fila por fila en una vista previa, donde cada fila se corrige, antes de la validación
que guarda el conjunto.

**Caso de uso.**
> Una oficina carga 80 acuerdos bilaterales desde una antigua hoja de cálculo, corrige 3 filas señaladas
> en la vista previa y luego valida.


## Revisión de las actualizaciones de acuerdo (IIA)

**Para qué sirve.** Cuando una institución socia envía modificaciones sobre un
acuerdo interinstitucional (IIA) a través de la red EWP, esta revisión muestra una comparación
campo por campo y permite aceptar o rechazar de forma selectiva los cambios antes
de que modifiquen los datos locales.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** El coordinador abre la actualización pendiente y ve la
comparación entre su versión y la del socio. Marca los campos que acepta y
aplica — se muestra un recuento de los campos aplicados/ignorados — o rechaza la
actualización, en cuyo caso sus datos quedan sin cambios.

**Caso de uso.**
> El socio modifica los ECTS y los idiomas del acuerdo; el coordinador acepta el
> cambio de idioma pero rechaza el de los ECTS — solo el campo aceptado se escribe
> localmente.
