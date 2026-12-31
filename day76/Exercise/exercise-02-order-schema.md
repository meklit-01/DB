# Valid payload


{
  "customerPhone": "+251911234567",
  "area": "Bole",
  "note": "Please call when you arrive",
  "items": [
    {
      "sku": "doro-wat",
      "qty": 2
    }
  ],
  "deliveryWindow": {
    "startsAt": "2026-12-31T10:00:00Z",
    "endsAt": "2026-12-31T11:00:00Z",
    "instructions": "Please deliver to the main gate"
  }
}

# Invalid payload


{
  "customerPhone": "+251911234567",
  "area": "Bole",
  "items": [
    {
      "sku": "doro-wat",
      "qty": 2
    }
  ],
  "deliveryWindow": {
    "startsAt": "2026-12-31T10:00:00Z",
    "instructions": "Please deliver to the main gate"
  }
}

# Schema addition 


"deliveryWindow": {
  "type": "object",
  "required": ["startsAt", "endsAt"],
  "additionalProperties": false,
  "properties": {
    "startsAt": {
      "type": "string",
      "format": "date-time"
    },
    "endsAt": {
      "type": "string",
      "format": "date-time"
    },
    "instructions": {
      "type": "string",
      "maxLength": 140
    }
  }
}



