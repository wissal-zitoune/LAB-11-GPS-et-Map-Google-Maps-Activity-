# LAB-11-GPS-et-Map-Google-Maps-Activity-

<img width="286" height="511" alt="image" src="https://github.com/user-attachments/assets/a399b758-6865-41b0-ac09-75fe8e1b7d1b" />

### (1) LocationManager
### Service Android qui permet d’écouter des sources de localisation (“providers”) : GPS, réseau.
### (4) NETWORK_PROVIDER vs GPS_PROVIDER
### NETWORK_PROVIDER : plus rapide, marche souvent en intérieur, moins précis.
### GPS_PROVIDER : plus précis, lent, nécessite ciel ouvert.
### (6) Marker à chaque update
### Problème possible : trop de markers (pollution).
### Solution : garder un seul marker et le déplacer.
### (7) Zoom & camera
### Sans moveCamera(newLatLngZoom), on ajoute un marker mais la carte peut rester ailleurs.
