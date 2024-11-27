# Classe PointVisualizer

## Description
La classe `PointVisualizer` gère la visualisation des points de regard sur les images vidéo. Elle crée un effet visuel élégant composé d'un point principal et d'un halo lumineux pour une meilleure visibilité du point de regard.

## Prérequis
```python
import numpy as np   # Pour la manipulation des tableaux
import cv2          # Pour le traitement d'image
```

## Constructeur
```python
def __init__(self, config):
```

### Description
Initialise un visualiseur de points de regard.

### Paramètres
- `config` : Instance de la classe `Config` contenant les paramètres de visualisation

### Attributs initialisés
```python
self.config = config  # Configuration du système
```

## Méthodes

### `process_frame(self, frame, point)`

#### Description
Ajoute un point de regard stylisé sur une frame vidéo.

#### Paramètres
- `frame` : Image numpy array (format BGR)
- `point` : Tuple `(x, y)` des coordonnées du point à dessiner

#### Préconditions
- `frame` doit être un numpy array 3D (hauteur, largeur, canaux)
- `point` doit être un tuple de deux entiers ou None

#### Postconditions
- Retourne la frame modifiée avec le point de regard
- Retourne la frame originale si les coordonnées sont invalides

#### Processus de rendu
1. **Validation des coordonnées**
   ```python
   if not self._are_coordinates_valid(point, frame.shape):
       return frame
   ```

2. **Création de l'effet halo**
   ```python
   mask = np.zeros_like(frame)
   cv2.circle(
       mask,
       point,
       self.config.points_config['radius'] + 10,  # Rayon augmenté
       self.config.points_config['color'],
       -1  # Cercle plein
   )
   mask = cv2.GaussianBlur(mask, (35, 35), 0)  # Flou gaussien
   ```

3. **Création du point principal**
   ```python
   main_circle = np.zeros_like(frame)
   cv2.circle(
       main_circle,
       point,
       self.config.points_config['radius'],
       self.config.points_config['color'],
       self.config.points_config['thickness']
   )
   ```

4. **Fusion des éléments**
   ```python
   # Ajout du halo (30% d'opacité)
   result = cv2.addWeighted(frame, 1.0, mask, 0.3, 0)
   # Ajout du cercle principal (90% d'opacité)
   result = cv2.addWeighted(result, 1.0, main_circle, 0.9, 0)
   ```

#### Retour
- Frame modifiée avec le point de regard visualisé

### `_are_coordinates_valid(self, point, frame_shape)`

#### Description
Vérifie si les coordonnées du point sont valides pour la frame donnée.

#### Paramètres
- `point` : Tuple `(x, y)` à vérifier
- `frame_shape` : Tuple contenant les dimensions de la frame

#### Préconditions
- `frame_shape` doit contenir au moins 2 dimensions (hauteur, largeur)

#### Vérifications effectuées
```python
return (
    point and                       # Point non nul
    0 <= point[0] < frame_shape[1]  # X dans les limites
    and 
    0 <= point[1] < frame_shape[0]  # Y dans les limites
)
```

#### Retour
- `True` si les coordonnées sont valides
- `False` sinon

## Notes d'utilisation

### Paramètres de visualisation importants
1. **Rayon du point**
   - Défini dans `config.points_config['radius']`
   - Le halo est automatiquement 10 pixels plus grand

2. **Couleur du point**
   - Définie dans `config.points_config['color']`
   - Format BGR (ex: (0, 0, 255) pour rouge)

3. **Épaisseur du trait**
   - Définie dans `config.points_config['thickness']`
   - Affecte uniquement le cercle principal

### Effets visuels
1. **Halo lumineux**
   - Opacité : 30%
   - Flou gaussien : noyau 35x35
   - Crée un effet de lueur douce

2. **Point principal**
   - Opacité : 90%
   - Plus net et visible
   - Marque précisément la position du regard

### Exemple d'utilisation
```python
visualizer = PointVisualizer(config)
frame = ... # Obtenir une frame vidéo
point = (100, 100)  # Coordonnées exemple
processed_frame = visualizer.process_frame(frame, point)
```

### Conseils pratiques
- Ajuster la taille du flou gaussien (35x35) selon la résolution
- Les opacités (0.3 et 0.9) peuvent être modifiées pour plus ou moins de contraste
- La taille du halo (+10 pixels) peut être ajustée selon les besoins