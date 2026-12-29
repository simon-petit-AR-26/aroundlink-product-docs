# Difusión de ofertas

**Para qué sirve.** Mostrar en un sitio web las ofertas de servicios a los estudiantes
publicadas por AroundLink — alojamiento, seguro, banco, telefonía… — y colocar las ofertas
adecuadas en la página adecuada: las que valen en España en la página de España, las de
Barcelona en la página de Barcelona.

**Para quién.** <span class="al-audience">el equipo web de un sitio socio</span>

**Cómo funciona.** El servidor de su sitio llama a una sola operación, con su clave.
Recibe las ofertas que valen para el destino solicitado. **Ningún dato de institución ni
de estudiante pasa por esta puerta**: solo conoce el catálogo de ofertas.

## Autenticarse

Cada sitio tiene **su propia clave de sitio**, emitida por AroundLink previa solicitud a
support@aroundlink.com. Empieza por `als_` y se muestra una sola vez. Una clave se revoca
sin cortar los demás sitios.

La clave viaja en la cabecera `X-Site-Key`, desde **su servidor**: no la coloque nunca en
el código de una página, donde cualquier visitante podría leerla.

## La operación

`GET /api/public/offers/`

| Parámetro | Obligatorio | Lo que hace |
|---|---|---|
| `country` | no | código de país ISO de dos letras (`ES`, `JP`…). Añade las ofertas dirigidas a ese país o a su zona |
| `city` | no, y solo con `country` | la ciudad tal como la escribe su sitio (`barcelona`, `Barcelona`); se ignoran mayúsculas y acentos. Añade las ofertas dirigidas a esa ciudad |

**Lo que recibe según la solicitud:**

| Solicitud | Ofertas devueltas |
|---|---|
| sin parámetro | las ofertas válidas en todas partes |
| `country` | las ofertas válidas en todas partes, y las dirigidas a ese país o a su zona |
| `country` y `city` | las mismas, y las dirigidas a esa ciudad |

Es AroundLink quien decide dónde vale una oferta: su sitio no necesita conocer esas reglas.

## Ejemplo completo

```bash
curl "https://api.aroundlink.com/api/public/offers/?country=ES" \
  -H "X-Site-Key: als_…"
```

```json
{
  "country": "ES",
  "city": null,
  "offers": [
    {
      "id": "1f197b1e-448a-6c26-949e-b19d9cc20b08",
      "title": "Erasmus health insurance",
      "description": "EU-wide health cover accepted by clinics and hospitals, English support.",
      "priceLabel": "From €12/month",
      "url": "https://example.com/globecover/health",
      "promoCode": "ERASMUS15",
      "promoAdvantage": "15% student discount",
      "categories": ["insurance", "health"],
      "provider": "GlobeCover",
      "sponsored": false
    },
    {
      "id": "1f197b1e-449c-6d40-9ec6-b19d9cc20b08",
      "title": "Unlimited data SIM",
      "description": "Unlimited 5G data with EU roaming, no commitment.",
      "priceLabel": "€19.99/month",
      "url": "https://example.com/flowmobile/unlimited",
      "promoCode": "DATA5",
      "promoAdvantage": "€5 off for 6 months",
      "categories": ["mobile_internet"],
      "provider": "FlowMobile",
      "sponsored": false
    }
  ]
}
```

*Respuesta real del catálogo de demostración.*

## Los campos de una oferta

| Campo | Contenido |
|---|---|
| `id` | identificador estable de la oferta |
| `title` | título de la oferta |
| `description` | texto de presentación, o `null` |
| `priceLabel` | precio tal como se muestra, o `null` |
| `url` | el enlace a la oferta, que debe usarse tal cual |
| `promoCode` | código promocional, o `null` |
| `promoAdvantage` | lo que aporta el código, o `null` |
| `categories` | temas de la oferta (`housing`, `insurance`, `banking`, `mobile_internet`…) |
| `provider` | nombre del proveedor |
| `sponsored` | `true` para una oferta patrocinada, que debe señalarse como tal en su sitio |

Las ofertas llegan ordenadas por título. Una lista vacía no es un error: ninguna oferta
publicada vale para ese destino.

## Los errores

| Código | Respuesta | Qué hacer |
|---|---|---|
| `401` | `{"error":"A valid site key is required."}` | clave ausente, desconocida o revocada: comprobar la cabecera `X-Site-Key` |
| `400` | `{"error":"country must be an ISO-2 code."}` | enviar un código de dos letras (`ES`), no un nombre de país |
| `400` | `{"error":"city requires country."}` | una ciudad se envía con su país |

## Los límites

- **Solo lectura**, y solo las ofertas que AroundLink ha hecho públicas.
- **Sin paginación**: la respuesta contiene todas las ofertas del destino.
- Las ofertas cambian: llame a la operación en el momento de mostrar la página, o guarde
  la respuesta en caché unas pocas horas como máximo.
