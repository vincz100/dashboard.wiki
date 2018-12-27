Lorsque l'on renvoie des données depuis la vue il est possible de le safficher directement au sein de son html et de modifier cette donnée à l'aide de filtres.

```
# ---VUE---
def get(request, user_input):
		form = TerritoryForm()
		stats = DataBase.objects.get(codgeo=user_input)
		data = {
			"libgeo": stats.libgeo,
			"codgeo" : stats.codgeo,
			"p15_pop" : stats.p15_pop,
			"txevopopan_1015": stats.txevopopan_1015,
			"form": form
		}
		return render(request, template_name, data)
# ---TEMPLATE---
<h1>{{txevopopan_1015|floatformat:1}}</h1>
```

