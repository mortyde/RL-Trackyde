<p align="center"><img src="images/logo.png" width="120" alt="Logo RL Trackyde"></p>

# RL Trackyde

Application Windows gratuite pour Rocket League, par **Mortyde** : tes stats de session, le rang des joueurs de ta partie et ceux que tu as déjà croisés, directement en jeu.

## [⬇️ Télécharger RL Trackyde 1.0.1](https://github.com/mortyde/RL-Trackyde/raw/main/RLTrackyde_Installation_1.0.1.exe)

Pour Windows, 9 Mo. Le téléchargement démarre dès que tu cliques. C'est le même fichier que sur le [Discord](https://discord.gg/w9BPGzyuyC).

![Une partie suivie dans RL Trackyde, avec des joueurs d'exemple](images/suivi.png)

## Installer

1. Ouvre le fichier téléchargé. **Windows va sans doute afficher une alerte** : clique sur « Informations complémentaires », puis « Exécuter quand même ».
2. Clique sur « Installer ». Pas besoin d'être administrateur.
3. Dans Réglages, onglet Général : entre ton pseudo, puis « Détecter automatiquement » et « Enregistrer ».
4. Facultatif, pour voir les rangs : dans Réglages, onglet Navigateur, choisis Edge, Chrome, Brave, Opera, Opera GX ou Vivaldi, puis suis les étapes. Firefox ne peut pas les lire. Sans les rangs, tout le reste marche.
5. Dans Rocket League : Paramètres, Vidéo, puis « Sans bordure ». En plein écran, rien ne peut s'afficher par-dessus le jeu.

<details>
<summary>Voir les étapes en images</summary>

![Étape 1, l'alerte Windows](images/guide-1.png)
![Étape 2, l'installation](images/guide-2.png)
![Étape 3, ton pseudo](images/guide-3.png)
![Étape 4, le navigateur](images/guide-4.png)

</details>

## Pourquoi Windows affiche une alerte

L'application n'est pas signée : un certificat est payant, et RL Trackyde est gratuit. Windows prévient donc que l'éditeur est inconnu. Cela ne veut pas dire qu'il a trouvé un virus.

Si Windows ou ton antivirus bloque le fichier sans proposer « Exécuter quand même », ne désactive pas ta protection : écris-moi sur le [Discord](https://discord.gg/w9BPGzyuyC).

## Vérifier le fichier avant de l'ouvrir

- **Avec des antivirus :** [l'analyse VirusTotal de la version 1.0.1](https://www.virustotal.com/gui/file/ee48f5e3594e750b277226c2f8f86fe8ad3ff2d1e3616b97c2f62715b85d90f3) montre le résultat de 67 antivirus. Le 28 décembre 2026, 65 n'ont rien détecté, dont Microsoft, Kaspersky, ESET et Malwarebytes. Deux l'ont signalée, Trapmine et Zillya, sans doute à tort : l'application est récente et n'est pas signée.
- **Avec son empreinte :** dans PowerShell, `Get-FileHash` suivi du chemin du fichier doit donner cette empreinte SHA-256 : `ee48f5e3594e750b277226c2f8f86fe8ad3ff2d1e3616b97c2f62715b85d90f3`.

## Ce que l'application fait, et ne fait pas

- Tes réglages et tes stats restent sur ton PC.
- Elle ne te demande jamais de mot de passe.
- Elle n'injecte rien dans le jeu : elle active seulement l'envoi des stats, prévu par Rocket League.
- Pour les rangs, une extension de navigateur, facultative, lit les profils publics sur Tracker Network.
- Elle se désinstalle comme n'importe quelle application Windows.

Le code source n'est pas publié.

## Aide et idées

Tout se passe sur le [Discord RL Trackyde](https://discord.gg/w9BPGzyuyC).

---

© 2026 Mortyde, tous droits réservés, voir [LICENCE.txt](LICENCE.txt). Projet de fan gratuit, non affilié à Psyonix, Epic Games ou Tracker Network, ni approuvé par eux. Rocket League et les logos des rangs appartiennent à Epic Games, Inc.
