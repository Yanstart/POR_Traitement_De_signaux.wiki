# Classe Config

## Description
La classe `Config` gère les paramètres de configuration pour un système de suivi oculaire (eye tracking). Elle permet de configurer et vérifier tous les éléments nécessaires au traitement vidéo et à la visualisation du regard.

## Prérequis
```python
import os  # Requis pour la vérification des chemins de fichiers
```

## Structure des dossiers requise
```
projet/
│
└── assets/
    ├── Test Your Awareness.avi  # Vidéo source
    └── DataPOR.csv             # Données de suivi oculaire
```

## Constructeur

```python
def __init__(self):
```

### Description
Initialise une nouvelle configuration avec tous les paramètres nécessaires pour le suivi oculaire.

### Préconditions
- Aucune

### Postconditions
- Tous les attributs de configuration sont initialisés
- Les fichiers requis sont vérifiés

### Attributs initialisés

#### 1. Chemins des fichiers
```python
self.video_path = "assets/Test Your Awareness.avi"   # Vidéo source
self.data_path = "assets/DataPOR.csv"               # Données de suivi
self.output_path = "assets/EyeTrackingMVP2.avi"     # Vidéo résultante
```

#### 2. Configuration de la résolution
```python
self.source_resolution = (1600, 1050)  # Résolution de référence
```
- **Important**: Doit correspondre à la résolution utilisée lors de l'enregistrement

#### 3. Paramètres DPI et conversion
```python
self.dpi = 96                           # Densité de pixels
self.cm_to_pixels = self.dpi / 2.54     # Conversion cm -> pixels
```
- Permet de convertir les mesures physiques (cm) en pixels
- 2.54 représente la conversion pouce -> centimètres

#### 4. Configuration des points
```python
self.points_config = {
    'color': (0, 0, 255),    # Rouge en BGR
    'radius': int(1.2 * self.cm_to_pixels),  # Rayon de ~1.2cm
    'thickness': int(0.1 * self.cm_to_pixels)  # Épaisseur de ~0.1cm
}
```
- Définit l'apparence visuelle du point de regard
- Les dimensions sont converties de cm en pixels

#### 5. Configuration des décalages
```python
self.offset = {
    'vertical': int(1.0 * self.cm_to_pixels),    # 1cm vers le haut
    'horizontal': int(1.0 * self.cm_to_pixels)   # 1cm horizontal
}
```
- Permet d'ajuster la position du point pour une meilleure visibilité

#### 6. Paramètres de filtrage
```python
self.smoothing_factor = 0.8        # Facteur de lissage (0-1)
self.velocity_weight = 0.2         # Influence de la vitesse (0-1)
self.position_history_size = 3     # Nombre de positions mémorisées
```
- Contrôle la fluidité et la stabilité du suivi

## Méthodes

### `_verify_files(self)`

#### Description
Vérifie l'existence des fichiers nécessaires au fonctionnement du système.

#### Préconditions
- Les attributs `video_path` et `data_path` doivent être initialisés

#### Postconditions
- Aucune si les fichiers existent
- Exception levée si un fichier est manquant

#### Exceptions
```python
FileNotFoundError:
    - "Fichier vidéo manquant : {self.video_path}"
    - "Fichier de données manquant : {self.data_path}"
```

## Conseils d'utilisation

### Ajustement des paramètres
1. **Lissage**:
   - Augmenter `smoothing_factor` pour un suivi plus stable
   - Diminuer pour une réponse plus rapide

2. **Vélocité**:
   - Augmenter `velocity_weight` pour plus de réactivité
   - Diminuer pour plus de stabilité

3. **Historique**:
   - Augmenter `position_history_size` pour plus de lissage
   - Diminuer pour moins de latence

### Points importants
- Vérifier la correspondance des résolutions
- S'assurer que les fichiers sont dans le bon dossier
- Ajuster les paramètres selon la qualité de l'enregistrement