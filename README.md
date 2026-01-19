## Wyniki zapytań SQL

### Zapytanie 4ii: Testy z więcej niż 30 pacjentami

**Zapytanie:**
```sql
SELECT t.test_type, COUNT(DISTINCT pt.patient_id) AS num_patients
FROM tests t
JOIN patient_test pt ON pt.test_id = t.test_id
GROUP BY t.test_type
HAVING COUNT(DISTINCT pt.patient_id) > 30
ORDER BY num_patients DESC;
```
**Wynik**
| test_type  | num_patients |
|------------|---------------|
| SNP Array  | 39            |
| NGS-panel  | 38            |


### Zapytanie 4iii: Średnia liczba wariantów dla każdego testu

**Zapytanie:**
```sql
SELECT t.test_type,
       AVG(r.cnt_variants) AS avg_variants_per_test
FROM tests t
JOIN (
  SELECT test_id, COUNT(*) AS cnt_variants
  FROM results
  GROUP BY test_id
) r ON r.test_id = t.test_id
GROUP BY t.test_type
ORDER BY avg_variants_per_test DESC;

```
**Wynik**
| test_type  | avg_variants_per_test |
|------------|------------------------|
| NGS-panel  | 3.6857                 |
| WGS        | 3.6071                 |
| WES        | 3.5294                 |
| SNP Array  | 3.0000                 |
