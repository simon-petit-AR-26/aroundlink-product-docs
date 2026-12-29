# Suscripción de agenda

**Para qué sirve.** Recuperar las fechas de AroundLink — vencimientos de nominación,
campañas, semestres, eventos — en Outlook, Google Calendar o Apple Calendario,
actualizadas solas.

**Para quién.** <span class="al-audience">todo el equipo de movilidad, los estudiantes, y el departamento de TI que quiere saber qué circula</span>

**Cómo funciona.** AroundLink publica la agenda en formato iCalendar (`.ics`), el formato
abierto que leen todos los calendarios. Su calendario viene a leer una dirección personal
a intervalos regulares. **Nada que autorizar ni que configurar por parte del departamento
de TI**: no es una integración con Microsoft ni con Google. El funcionamiento del lado del
usuario se describe en
[Agenda](../etablissement/agenda.md#recuperar-sus-fechas-en-outlook).

## Autenticarse

La dirección **es** la autenticación: lleva un token personal de 64 caracteres.

```text
https://api.aroundlink.com/calendar/<token>.ics
```

- Cada uno obtiene la suya en **Ajustes ▸ Connectors ▸ Calendar**, o desde la página
  Agenda con los filtros aplicados.
- Solo se muestra una vez. Solicitar una nueva **corta la antigua**: nadie conserva dos
  direcciones válidas.
- También existe en `webcal://…`, que abre directamente la ventana de suscripción de
  Outlook o de Apple Calendario.

## Filtrar el flujo

Dos parámetros opcionales, que retoman los filtros de la página Agenda. Varios valores se
separan con una coma.

| Parámetro | Valores |
|---|---|
| `family` | `nomination`, `application`, `semester`, `campaign`, `onboarding`, `event` |
| `audience` | `partners`, `incoming`, `outgoing`, `team` |

Así, una misma dirección puede servir para varias suscripciones: `?family=nomination` en
un calendario, `?family=event` en otro.

## Ejemplo completo

```bash
curl "https://api.aroundlink.com/calendar/<token>.ics?family=nomination"
```

```text
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//AroundLink//Agenda//EN
CALSCALE:GREGORIAN
METHOD:PUBLISH
X-WR-CALNAME:AroundLink — EAIE International University
X-WR-TIMEZONE:Europe/Paris
REFRESH-INTERVAL;VALUE=DURATION:PT2H
X-PUBLISHED-TTL:PT2H
BEGIN:VEVENT
UID:nomination_spring-01a14a88-448e-7199-8d99-a7fb640e3e59-opens@api.aroundlink.com
DTSTAMP:20261229T165247Z
DTSTART;VALUE=DATE:20260901
DTEND;VALUE=DATE:20260902
SUMMARY:Utrecht International University — Nomination deadline — Spring
TRANSP:TRANSPARENT
DESCRIPTION:2026/2027
END:VEVENT
END:VCALENDAR
```

*Respuesta real de la institución de demostración, abreviada a un evento; las líneas largas, que el formato pliega, aparecen aquí desplegadas.*

## Lo que contiene el flujo

- **Fechas y su título**, nada más: ningún nombre de estudiante, ningún dato personal.
- Un coordinador recibe la agenda de su equipo; un estudiante recibe la suya. Nunca la de
  otra institución.
- La ventana abarca **los 3 últimos meses y los 18 próximos**.
- El flujo pide a los calendarios que vuelvan **cada 2 horas**. Cada calendario sigue
  siendo dueño de su ritmo: Outlook y Google pueden espaciar más.
- **La sincronización va en un solo sentido**: su calendario lee, no modifica nada.

## Los errores

| Código | Lo que significa | Qué hacer |
|---|---|---|
| `404` | el token es desconocido, o ha sido sustituido por una dirección nueva | solicitar de nuevo la dirección en AroundLink y volver a suscribir el calendario |
| `400` | un valor de `family` o de `audience` no existe; el mensaje da la lista | corregir el parámetro |

Un token desconocido y un token sustituido responden lo mismo, de forma deliberada.

!!! warning "La dirección es personal"
    Da acceso a la agenda de su titular. No la publique ni la comparta: cada uno crea la
    suya desde su propia cuenta.
