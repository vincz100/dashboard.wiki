### RESSOURCES
* [documentation officielle](https://docs.djangoproject.com/en/2.1/ref/templates/builtins/)
* [djangobook](https://djangobook.com/builtin-template-tags-filters/)

***

### PRINCIPES
Lorsque l'on renvoie des données depuis la vue il est possible de l'afficher directement au sein de son html et de modifier cette donnée en utilisant des filtres ou des conditions.
* Je veux n'afficher que les 2 décimales de mon nombre  : `{{txevopopan_1015|floatformat:1}}`
* Je veux intégrer une condition, données positives ou négatives, pour afficher un picto particulier :

```
{% if txevopopan_1015|floatformat:1 >= '0' %}
    <i class='material-icons md-48' style='color: green'>trending_up</i>
{% else %}
    <i class='material-icons md-48'style='color: red'>trending_down</i>
{% endif %}
```

***

### LIMITES
Afin de ne pas alourdir le HTML, on préférera définir le picto au sein de la vue dans une variable.

***

### EXEMPLE COMPLET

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
<div class='card'>
    <div class='card-body'>
        <h1 class='card-title'>
               {% if txevopopan_1015|floatformat:1 >= '0' %}
                    <i class='material-icons md-48' style='color: green'>trending_up</i>
                {% else %}
                     <i class='material-icons md-48'style='color: red'>trending_down</i>
                 {% endif %}
                 {{txevopopan_1015|floatformat:1}} %
         </h1>
    </div>
</div>
```

