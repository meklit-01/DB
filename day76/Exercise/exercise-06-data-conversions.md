# Exercise 6 – Trace the conversions

Endpoint: `POST /api/v1/orders`

Purpose: receive a customer's order, validate it, process it and save it.

| Step | Stage | Format before → after | What can break if careless |
|---|---|---|---|
| 1 | Receive raw bytes | HTTP request → raw body bytes | Wrong encoding can corrupt text. |
| 2 | Deserialize | JSON text → C# request DTO | Malformed JSON or wrong types can fail parsing. |
| 3 | Validate | Parsed DTO → accepted/rejected request | Invalid quantity or area could be accepted. |
| 4 | Normalize | Accepted values → canonical values | Phone, money and timestamps can become inconsistent. |
| 5 | Map to domain type | Request DTO → `Order` | Copying unapproved fields could trust a client-supplied role. |
| 6 | Execute use case | Domain model → order result | Incorrect price/quantity calculation gives a wrong total. |
| 7 | Persist | Application data → database rows | Missing constraints can allow invalid data. |
| 8 | Serialize response | Response DTO → JSON bytes | Internal fields may leak or money format may be inconsistent. |

## Eight steps in order

1. Receive raw bytes.
2. Deserialize – is it well-formed?
3. Validate – does it match the schema?
4. Normalize – phone, money and time.
5. Map to a domain type – copy named, approved fields only.
6. Execute the use case.
7. Persist.
8. Serialize the response.

**Important:** Parsing is not validation. Successful JSON parsing only means the text is well-formed; it does not prove the values are acceptable.
