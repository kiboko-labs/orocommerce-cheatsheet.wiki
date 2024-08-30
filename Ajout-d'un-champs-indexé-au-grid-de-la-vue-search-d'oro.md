### Pour ajouter un champs déjà présent dans l'indexation au grid de la vue search :

### 1. Ajouter le(s) champs à la configuration du datagrid dans datagrids.yml :

```
    frontend-product-search-grid:
        source:
            query:
                select:
                    - integer.test_field as test_field
        properties:
            test_field: ~
```
