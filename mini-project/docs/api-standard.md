# Addis Eats API – Data Contract

## 1. General rules
All request and response bodies use UTF-8 JSON.

## 2. Canonical forms

| Concept | Canonical form | Addis Eats example |
|---|---|---|
| Money | Integer santim | `32000` means 320 ETB |
| Currency | ISO 4217 string | `"ETB"` |
| Timestamp | ISO-8601 UTC ending in `Z` | `"2026-12-31T07:00:00Z"` |
| Local time | `Africa/Addis_Ababa` (UTC+03:00) | Display only |
| Phone | Normalized string | `"+251911234567"` |
| Identifier | String | `"ord_4192"` |

Money is never sent or stored as a floating-point decimal. Clients divide integer santim by 100 for display. Every amount returned also identifies its currency. Accept Ethiopian phone input in `09...` or `+2519...` form and normalize to `+2519...`. Identifiers are strings, never JSON numbers.

## 3. Order request
The create-order request is defined in [`schemas/order.schema.json`](../schemas/order.schema.json). `customerPhone`, `area` and `items` are required. Areas are Bole, Kazanchis, Piassa and Megenagna. An order contains 1–20 items. Each SKU has at least two characters and each quantity is from 1 to 10. Unknown properties are rejected at request and item levels.

## 4. Validation error response
Invalid requests return HTTP `422 Unprocessable Content`.

```json
{
  "code": "VALIDATION_ERROR",
  "message": "One or more fields are invalid.",
  "fieldErrors": [
    {
      "pointer": "/items/0/qty",
      "rule": "maximum",
      "message": "Quantity must not exceed 10."
    }
  ]
}
```

`code` is machine-readable; `message` is a human-readable summary; `fieldErrors` identifies invalid fields; `pointer` is a JSON Pointer; `rule` names the failed rule; and the field message explains how to fix the value.

## 5. One menu item in three formats

### JSON
```json
{
  "sku": "doro-wat",
  "name": "Doro Wat",
  "unitSantim": 32000,
  "currency": "ETB",
  "isAvailable": true
}
```

### XML
```xml
<?xml version="1.0" encoding="UTF-8"?>
<MenuItem>
  <Sku>doro-wat</Sku>
  <Name>Doro Wat</Name>
  <UnitSantim>32000</UnitSantim>
  <Currency>ETB</Currency>
  <IsAvailable>true</IsAvailable>
</MenuItem>
```

### CSV
```csv
sku,name,unitSantim,currency,isAvailable
doro-wat,Doro Wat,32000,ETB,true
```

## 6. Storage choices
- PostgreSQL: structured orders, order items, payments and menu records.
- MongoDB: semi-structured delivery events and courier telemetry.
- Object storage: unstructured dish photos and scanned payment slips. The database stores the file path.

## 7. Request-handling sequence
1. Receive raw bytes.
2. Deserialize.
3. Validate.
4. Normalize phone, money and time.
5. Map approved named fields to a domain type.
6. Execute the use case.
7. Persist.
8. Serialize the response.

Parsing and validation are separate. A successful parse does not mean the request is valid.

## 8. Security and database integrity
Validate untrusted input at the API boundary. Reject unexpected properties. Map only explicitly approved fields into domain models; do not spread the whole request object into a domain model.

The database adds independent protection with `NOT NULL`, `CHECK`, `UNIQUE` and foreign-key constraints. Application validation gives useful errors; database constraints protect stored data.

## 9. Encoding and CSV
Use UTF-8 for API data, file writes and database text. CSV readers must handle a possible UTF-8 BOM, CRLF or LF line endings, quoted fields and doubled quotation marks. Treat imported fields as text first and convert deliberately. An empty CSV field is not the same as `null`.
