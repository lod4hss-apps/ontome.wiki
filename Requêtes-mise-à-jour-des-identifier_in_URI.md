Ces requêtes permettent l'update des classes et propriétés en concaténant l'identifier_in_namespace avec le label standard, liés par des underscores (y compris pour les espaces).
Ces requêtes ont été faites le 07/04/2023.

```sql
UPDATE che.class cl SET identifier_in_uri = REPLACE(identifier_in_namespace || '_' || lb.label, ' ', '_')
FROM che.label lb
WHERE lb.fk_class = cl.pk_class 
AND lb.pk_label = (SELECT pk_label FROM che.label WHERE fk_class = cl.pk_class
ORDER BY
CASE 
    -- Ordre de priorité
    -- D'abord la langue recherchée et label standard
    WHEN language_iso_code = 'en' AND is_standard_label_for_language THEN 0
    -- Sinon la langue anglaise et label standard
    WHEN language_iso_code = 'en' AND is_standard_label_for_language THEN 1
    -- Sinon la langue recherchée et label non standard (sauf la ligne vide à exclure, elle doit être en dernière position)
    WHEN language_iso_code = 'en' THEN 2
    -- Sinon le premier label standard
    ELSE 3
END
LIMIT 1 OFFSET 0)
AND pk_class IN (SELECT DISTINCT fk_class FROM che.class_version WHERE fk_namespace_for_version IN (
114, --CRMba 1.4
208, --CRMdig v 4.0 ongoing
211, --CRMdig version 4.0
47, --CRMdig version 3.2.1
42, --CRMinf version 0.7
193, --CRMsci version 1.7
18, --CRMsci version 1.2.3
213 --CRMSurv 1.0.1
));
```
```sql
UPDATE che.property py SET identifier_in_uri = REPLACE(identifier_in_namespace || '_' || lb.label, ' ', '_')
FROM che.label lb
WHERE lb.fk_property = py.pk_property 
AND lb.pk_label = (SELECT pk_label FROM che.label WHERE fk_property = py.pk_property
ORDER BY
CASE 
    -- Ordre de priorité
    -- D'abord la langue recherchée et label standard
    WHEN language_iso_code = 'en' AND is_standard_label_for_language THEN 0
    -- Sinon la langue anglaise et label standard
    WHEN language_iso_code = 'en' AND is_standard_label_for_language THEN 1
    -- Sinon la langue recherchée et label non standard (sauf la ligne vide à exclure, elle doit être en dernière position)
    WHEN language_iso_code = 'en' THEN 2
    -- Sinon le premier label standard
    ELSE 3
END
LIMIT 1 OFFSET 0)
AND pk_property IN (SELECT DISTINCT fk_property FROM che.property_version WHERE fk_namespace_for_version IN (
114, --CRMba 1.4
208, --CRMdig v 4.0 ongoing
211, --CRMdig version 4.0
47, --CRMdig version 3.2.1
42, --CRMinf version 0.7
193, --CRMsci version 1.7
18, --CRMsci version 1.2.3
213 --CRMSurv 1.0.1
));
```