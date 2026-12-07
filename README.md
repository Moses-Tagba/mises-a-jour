# Mises à jour – Gestion Smart Keys Prod TBC

Ce dépôt distribue les mises à jour du logiciel PC **Gestion Smart Keys Prod TBC** (ETS. Smart Keys Prod TBC, Goma).

- Chaque version est une **Release** (onglet *Releases*), publiée automatiquement par
  `installateur\construire_installateur.bat` sur le serveur :
  - `Setup_GestionSmartKeysProdTBC.exe` : l'installateur ;
  - `derniere.properties` : version, horodatage de compilation, taille et empreinte SHA-256.
- Le logiciel vérifie la dernière Release à son ouverture (et par le menu du compte › *Rechercher une mise à jour*),
  télécharge le Setup, contrôle son empreinte, l'installe en silencieux puis se rouvre.
  La configuration de chaque poste est conservée.

Installation manuelle : télécharger `Setup_GestionSmartKeysProdTBC.exe` de la dernière Release et l'exécuter.
