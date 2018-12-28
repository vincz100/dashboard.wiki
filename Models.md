### Génération automatique des modèles
Django propose un utilitaire nommé inspectdb qui sait comment créer des modèles en introspectant une base de données existante. Vous pouvez visualiser le résultat en lançant cette commande :
`python manage.py inspectdb`

***

### Utiliser le shell pour affiner ses requêtes
```
>python manage.py shell

>>> from dataviz.models import DataBase
>>> stats = DataBase.objects.get(codgeo='39154')
>>> print(stats, stats.codgeo, stats.p15_pop)
Clairvaux-les-Lacs ( 39154 ) 1438
```
[Balise des filtres intégrés](https://docs.djangoproject.com/fr/2.1/ref/templates/builtins/#ref-templates-builtins-filters)

***
