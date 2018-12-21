### Rest API
Construction d'un JSON endpoint pour chaque page / thème du dashboard. 

```
urlpatterns = [
path('api/population/data/', APIPopulationView.as_view()),
path('api/menages/data/', APIMenagesView.as_view()),
path('api/eco/data/', APIEcoView.as_view()),
]
```

Pour générer la donnée pour chaque endpoint, on crée une classe générique qui va récupérer la donnée puis des classes spécifiques qui vont la structurer : 



### Ressources
https://medium.com/crowdbotics/how-to-write-an-api-in-3-lines-of-code-with-django-rest-framework-59b0971edfa4


