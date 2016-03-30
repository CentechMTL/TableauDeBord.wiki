## Configuration de Celery

>**AVERTISSEMENT** Cette étape permet d'exécuter un rafraîchissement sur le plan d'étage à intervalle régulier.
Il n'est donc pas obligatoire de suivre ces étapes en version locale.
 
 1 - Démarrage de **celery worker**

```
celery -A centech2 worker
```

 Ce service s'occupe de l'exécution des tâches

 2 - Démarrage de **celery beat**
 
```
celery -A centech2 beat
```
 
 Ce service s'occupe de la planification des tâches
 
 3 - Rendez-vous à l'adresse ```http://localhost:8000/admin/djcelery/periodictask/``` avec votre navigateur.
 
 4 - Ajouter une nouvelle tâche periodique.
 
 5 - Entrer vos informations avec comme tâche ```app.floorMap.tasks.update_floor_map```.
 
 6 - Choisir entre une exécution à intervalle ou une *crontab* (à un temps précis).
 
 7 - Enregistrer les informations.
 
### Version alternative

>**AVERTISSEMENT** Pas disponible sous Windows.

Il est possible d'intégrer celery beat au worker en utilisant l'option ```-B```.

>**AVERTISSEMENT** Cette alternative n'est convenable que si vous utilisez un seul travailleur.
L'utilisation est donc déconseillée en production.

```
celery -A centech2 worker -B
```

### Lancement des services comme daemon

Lire le manuel à [cette adresse](http://docs.celeryproject.org/en/latest/tutorials/daemonizing.html#daemonizing).