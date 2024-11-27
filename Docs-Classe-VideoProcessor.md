# Classe VideoProcessor

## Description
La classe `VideoProcessor` gère toutes les opérations d'entrée/sortie vidéo, incluant la lecture de la vidéo source, l'écriture des frames modifiées et la fusion avec l'audio original.

## Prérequis
```python
import cv2          # Pour le traitement vidéo
import os           # Pour la gestion des fichiers
import subprocess   # Pour l'utilisation de ffmpeg
```

### Dépendances externes
- **ffmpeg** doit être installé sur le système et accessible dans le PATH

## Constructeur
```python
def __init__(self, config):
```

### Description
Initialise un processeur vidéo avec la configuration spécifiée.

### Paramètres
- `config` : Instance de la classe `Config`

### Attributs initialisés
```python
self.config = config                    # Configuration
self.cap = None                         # Capture vidéo
self.out = None                         # Sortie vidéo
self.temp_video_path = "temp_output.mp4"  # Fichier temporaire
self.frame_size = None                  # Dimensions des frames
self.fps = None                         # Images par seconde
self.frame_count = None                 # Nombre total de frames
```

## Méthodes

### `open_video(self)`

#### Description
Ouvre la vidéo source et initialise l'enregistreur vidéo.

#### Préconditions
- Le fichier vidéo spécifié dans `config.video_path` doit exister
- Le codec H.264 doit être disponible dans OpenCV

#### Processus
1. **Ouverture de la vidéo source**
   ```python
   self.cap = cv2.VideoCapture(self.config.video_path)
   ```

2. **Récupération des propriétés**
   ```python
   self.frame_size = (
       int(self.cap.get(cv2.CAP_PROP_FRAME_WIDTH)),
       int(self.cap.get(cv2.CAP_PROP_FRAME_HEIGHT))
   )
   self.fps = int(self.cap.get(cv2.CAP_PROP_FPS))
   self.frame_count = int(self.cap.get(cv2.CAP_PROP_FRAME_COUNT))
   ```

3. **Initialisation de l'enregistreur**
   ```python
   fourcc = cv2.VideoWriter_fourcc(*'mp4v')
   self.out = cv2.VideoWriter(
       self.temp_video_path,
       fourcc,
       self.fps,
       self.frame_size,
       True  # Mode couleur
   )
   ```

#### Retour
- Nombre total de frames dans la vidéo

### `read_frame(self)`

#### Description
Lit la frame suivante de la vidéo source.

#### Préconditions
- La vidéo doit être ouverte (`open_video` appelé)

#### Retour
- Tuple `(ret, frame)`
  - `ret` : `True` si la lecture a réussi
  - `frame` : Image numpy array ou None

### `write_frame(self, frame)`

#### Description
Écrit une frame dans la vidéo de sortie.

#### Paramètres
- `frame` : Image numpy array à écrire

#### Préconditions
- L'enregistreur doit être initialisé
- La frame doit avoir les mêmes dimensions que `frame_size`

### `release(self)`

#### Description
Libère les ressources et finalise la vidéo avec l'audio original.

#### Processus
1. **Libération des ressources OpenCV**
   ```python
   if self.cap:
       self.cap.release()
   if self.out:
       self.out.release()
   cv2.destroyAllWindows()
   ```

2. **Fusion audio/vidéo avec ffmpeg**
   ```python
   command = [
       'ffmpeg',
       '-y',                         # Écraser si existe
       '-i', self.temp_video_path,   # Vidéo traitée
       '-i', self.config.video_path, # Vidéo originale (audio)
       '-c:v', 'libx264',           # Codec H.264
       '-preset', 'slower',         # Haute qualité
       '-crf', '17',               # Qualité quasi sans perte
       '-c:a', 'copy',             # Copie audio
       '-movflags', '+faststart',   # Streaming optimisé
       '-pix_fmt', 'yuv420p',      # Format compatible
       self.config.output_path
   ]
   ```

3. **Nettoyage**
   - Suppression du fichier temporaire

#### Gestion des erreurs
- En cas d'échec de la fusion audio/vidéo :
  - Conservation de la vidéo sans audio
  - Message d'erreur explicite

## Notes d'utilisation

### Exemple d'utilisation typique
```python
processor = VideoProcessor(config)
frame_count = processor.open_video()

while True:
    ret, frame = processor.read_frame()
    if not ret:
        break
    
    # Traitement de la frame
    processed_frame = ...
    
    processor.write_frame(processed_frame)

processor.release()
```

### Points importants
1. **Qualité vidéo**
   - CRF 17 pour une qualité quasi sans perte
   - Preset "slower" pour une meilleure compression

2. **Compatibilité**
   - Format YUV420p pour une large compatibilité
   - H.264 pour une compression efficace

3. **Gestion de la mémoire**
   - Libération explicite des ressources
   - Nettoyage des fichiers temporaires

### Conseils pratiques
- Vérifier l'installation de ffmpeg avant utilisation
- S'assurer d'avoir les droits d'écriture dans le dossier de sortie
- Prévoir de l'espace disque pour le fichier temporaire