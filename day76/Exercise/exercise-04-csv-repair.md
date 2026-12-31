# Exercise 4 – Repair three CSV rows

Expected columns: `sku,name,unit_santim,area,note`

## Row 1 – Kitfo

Given: `Kitfo, "Leb Leb",41000,Bole`

Problem: The intended name contains a comma and quotation marks. Quote the whole name field and double its internal quotes. The SKU and name must be separate fields.

Corrected:

```csv
kitfo-leb,"Kitfo, ""Leb Leb""",41000,Bole,
```

Naive split result:

```text
["Kitfo", " \"Leb Leb\"", "41000", "Bole"]
```

It splits the name at the comma and does not understand quoted CSV fields.

## Row 2 – Shiro

Given: `shiro,Shiro "no butter",18000,Piassa`

Problem: Internal quotation marks must be doubled in a quoted field.

Corrected:

```csv
shiro,"Shiro ""no butter""",18000,Piassa,
```

Naive split result:

```text
["shiro", "Shiro \"no butter\"", "18000", "Piassa"]
```

It does not apply CSV quoting/escaping rules.

## Row 3 – Tibs

Given: `tibs,Tibsspecial,28500,,Bole`

Problem: The extra comma creates an empty area field and shifts `Bole` into the note column. Correct the name and place Bole in the area column.

Corrected:

```csv
tibs,Tibs special,28500,Bole,
```

Naive split result:

```text
["tibs", "Tibsspecial", "28500", "", "Bole"]
```

The fourth field is empty and Bole is in the fifth field.

CSV reminders: quote fields containing commas, double internal quotation marks, and remember that an empty field is not `null`.
