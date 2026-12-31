# Payload 1 – Trailing comma


{
  "customerPhone": "+251911234567",
  "area": "Bole",
  "items": [],
}

# Payload 2 – Single quotes


{
  'customerPhone': '+251911234567',
  "area": "Bole",
  "items": []
}
# Payload 3 – Money as a float


{
  "customerPhone": "+251911234567",
  "area": "Bole",
  "items": [
    {
      "sku": "doro-wat",
      "qty": 2,
      "unitPrice": 320.00
    }
  ]
}


# Payload 4 – Out-of-range quantity


{
  "customerPhone": "+251911234567",
  "area": "Bole",
  "items": [
    {
      "sku": "doro-wat",
      "qty": 11
    }
  ]
}

# Payload 5 – Unexpected property


{
  "customerPhone": "+251911234567",
  "area": "Bole",
  "items": [],
  "role": "admin"
}
