### **Objectif du projet :**

Le but de ce projet est de visualiser l'attention visuelle d'un utilisateur à travers une vidéo en incrustant un tag représentant le Point de Regard (POR). L'idée est de positionner dynamiquement un marqueur dans la vidéo, correspondant aux coordonnées visuelles fournies par un fichier de données. Un lissage des mouvements sera appliqué pour atténuer les saccades naturelles des yeux. En bonus, une heatmap sera générée à la fin pour montrer les zones les plus regardées.

_____________________________________________

### **Limites du projet :**

- Le projet se concentre exclusivement sur la vidéo fournie et les coordonnées du POR. Il n'inclut pas l'enregistrement de nouveaux mouvements oculaires.
- Le fichier de données doit correspondre directement à la vidéo en termes de durée et de timestamps.
- Le filtrage du mouvement se limitera à un simple adoucissement des saccades par des techniques comme un filtre de Kalman ou un filtre passe-bas.
- La génération de la heatmap est un bonus et ne fait pas partie du MVP (Minimum Viable Product).


### **Contraintes pour l'utilisateur :**

- L'utilisateur doit fournir un fichier vidéo et un fichier de données contenant les coordonnées du POR. Le fichier vidéo doit être au format compatible avec OpenCV (par exemple, MP4).
- Les données du POR doivent être précises, c'est-à-dire contenir les coordonnées en pixels (x, y) correspondant aux positions du regard à différents timestamps de la vidéo.
- Le système doit être capable de fonctionner sur un ordinateur standard avec les bibliothèques Python appropriées installées (OpenCV, Pandas, etc. à voir avec le prof).

### **Technologies utilisées :**

- **Python** pour l'ensemble du traitement.
- **OpenCV** pour la manipulation vidéo et l'incrustation du point de regard.
- **Pandas** pour la gestion des fichiers de données contenant les coordonnées du POR.
- **Matplotlib** pour générer la heatmap.
- **Filtres** : Utilisation d'un filtre de Kalman ou d'un filtre passe-bas pour lisser les mouvements du POR.


### 3. **Stratégie de validation et robustesse**

### **Nombre de tests réalisés :**

1. **Test de synchronisation** :
    
    Vérifier que le fichier de données POR est correctement synchronisé avec la vidéo. Pour cela, un premier test visuel sera réalisé pour voir si les points de regard sont bien placés dans les premiers instants de la vidéo.
    
2. **Test de filtrage des saccades** :
    
    Implémenter le filtre pour adoucir les mouvements. Plusieurs configurations du filtre seront testées, en comparant le résultat avec et sans filtrage.
    
    - Critère de validation : L'utilisateur doit percevoir une transition plus douce des mouvements du POR dans la vidéo finale.
3. **Test d'incrustation** :
    
    Effectuer des tests pour vérifier que le point de regard est bien incrusté sur chaque frame de la vidéo. Des points aléatoires dans le fichier POR seront vérifiés visuellement pour garantir que leur position correspond aux événements visuels de la vidéo.
    
4. **Test de génération de la heatmap (bonus)** :
    
    Après incrustation, la heatmap doit refléter les zones les plus regardées. Un ensemble de tests sera réalisé avec des vidéos de durées différentes et des fichiers POR avec des tailles variées pour garantir que la génération de la heatmap fonctionne sur différents jeux de données.

### **Contexte des tests :**

- **Environnement de développement :**
    
    Tests effectués sur un ordinateur standard sous Python, avec une résolution d’écran adaptée à la vidéo fournie.
    
- **Durée des tests :**
    
    Tester sur des vidéos courtes (30 secondes à 2 minutes) pour valider rapidement le MVP. Si les résultats sont positifs, le système sera testé sur des vidéos plus longues.
    
- **Échantillons pour tests :**
    
    Différentes résolutions vidéo (par exemple, 720p, 1080p) et différents types de données (données de regard stables vs saccadiques) seront utilisés pour évaluer la robustesse du système.
    

### **Robustesse du projet :**

Pour évaluer la robustesse :

- **Performance** : Vérifier que l’incrustation se fait en temps réel (ou avec un décalage minimal).
- **Tolérance aux erreurs** : S'assurer que le système ne plante pas même si certaines données sont manquantes ou mal formatées. Des solutions de gestion d'erreurs doivent être implémentées pour gérer les cas où des coordonnées du POR ne sont pas disponibles.
- **Scalabilité** : Tester le système avec des vidéos de différentes durées et résolutions pour s'assurer qu'il peut fonctionner sur divers jeux de données.

