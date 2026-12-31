# Exercise 5 – Translate a payment advice

## Converted JSON

```json
{
  "reference": "CBE-2026-0314-88214",
  "valueDate": "2026-03-14",
  "amountSantim": 125500,
  "currency": "ETB",
  "debtor": {
    "name": "Almaz Bekele",
    "account": "1000234567890"
  },
  "order": {
    "id": "ord_4192",
    "status": "settled"
  },
  "narrative": "Addis Eats order & delivery"
}
```

## Explanation

1. The XML `currency="ETB"` attribute becomes the JSON property `currency`.
2. The value date remains the ISO date string `2026-03-14`. No time or timezone is invented because the source only supplies a date.
3. Convert 1255.00 ETB to integer santim: 1255.00 × 100 = 125500.
4. The order identifier remains a string: `ord_4192`.
5. XML `&amp;` becomes the ordinary `&` character.
6. The nested `Debtor` element becomes a nested JSON object; the XML `status` attribute becomes a JSON property.
