# Comment obtenir un retour exploitable pendant un test fermé Android ?

« Ça ne marche pas » peut décrire trois problèmes très différents. L’invitation ne s’ouvre pas, l’installation échoue ou la personne arrive dans l’application sans réussir à terminer sa tâche. Commencez par demander **quel écran elle a vu en dernier**.

## Une mission de trois minutes

Prenons une application de recettes. Vous voulez savoir si les favoris résistent à un changement de langue. Le message suivant suffit pour commencer.

> Pouvez-vous ajouter une recette aux favoris, changer la langue de l’application, puis revenir aux favoris ? Dites-moi si vous retrouvez la recette et dans quelle langue son titre apparaît. Un court message privé suffit. Utilisez une recette de démonstration.

Donnez ensuite à une deuxième personne une variante très précise. Cette fois, elle ferme et rouvre l’application après le changement de langue. Vous saurez ainsi si le problème dépend du redémarrage.

## Une fiche de retour à copier

- **Appareil et version** — modèle, version d’Android et version de l’application.
- **Point de départ** — langue choisie et état initial des favoris.
- **Dernière action réussie** — ce qui s’est passé juste avant le problème.
- **Résultat attendu et résultat observé** — une phrase pour chacun.
- **Fréquence** — par exemple deux essais sur trois.
- **Nouvel essai** — numéro de la version corrigée et résultat de la même manipulation.

Demandez une capture uniquement si elle apporte une information utile. Masquez les noms, adresses et notifications. Répondez à la personne pour lui indiquer la suite donnée à son signalement.

## Si le testeur reste bloqué avant l’installation

Vérifiez l’adresse du groupe autorisé dans la piste fermée et la disponibilité de la version. Pour tester avec la communauté Orbit, l’adresse à ajouter dans la Play Console est `testaorbit@googlegroups.com`. Le testeur rejoint [le groupe Google](https://groups.google.com/g/testaorbit) avec son compte Play Store, puis accepte l’invitation propre à l’application.

Dans TestersOrbit, vous pouvez proposer une mission ponctuelle sur l’accueil ou travailler en groupe. La page en français propose aussi des consignes à copier dans votre assistant IA pour préparer la configuration et le scénario de test.

[Découvrir TestersOrbit](https://testers.melhor.ia.br/fr/?utm_campaign=github) · [Rejoindre la communauté](https://groups.google.com/g/testaorbit) · [Configurer un test selon Google](https://support.google.com/googleplay/android-developer/answer/9845334?hl=fr)

TestersOrbit · Melhor.ia.br
