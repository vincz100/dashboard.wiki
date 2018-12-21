### Navigation

* **Page produit** : présentation de l'application, principales fonctionnalités, contact...

* **Page de connexion** : formulaire de connexion

* **Home** : page de présentation multithématiques du territoire à partir d'indicateurs clés. En haut de la page apparaît une bar de recherche pour 

* **Dashboard thématique** : dataviz liée à la thématique choisie

* **Navbar** : permet de revenir à la page produit et de changer de thématique : démographie > emploi > habitat >

* **Navbar scale** : permet de changer facilement l'échelle de l'analyse

***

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


