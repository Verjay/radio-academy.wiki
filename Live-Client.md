# 🎙️ 5. Le Client de Direct (Live)

Félicitations, tu es arrivé à la dernière étape du projet ! Ta radio tourne en boucle avec sa musique et son IA, et ton visualiseur danse sur l'écran. 

Mais que serait une vraie radio sans un animateur en direct ? Le dossier `3_live_client` contient les outils nécessaires pour que tu puisses interrompre la playlist automatique depuis ton ordinateur Windows, et parler directement à tes auditeurs avec ton microphone.

Voici comment nous allons pirater... pardon, *prendre le contrôle* de notre propre antenne !

---

## 📞 1. Le concept : Les Sockets Réseau

Rappelle-toi la page du *Core Radio*. Nous avons un module `live.c` qui agit comme un "garde du corps" à l'entrée du studio (notre programme C sous Linux). 

Ce garde du corps écoute sur ce qu'on appelle une **Socket TCP** (sur le port 12345). Une socket, c'est ni plus ni moins qu'une prise téléphonique. 
Pour prendre le direct, notre ordinateur Windows doit :
1. Appeler le port 12345.
2. Donner le mot de passe secret au garde du corps (`ANTENNE`).
3. Envoyer le son du microphone dans le tuyau.

## 🎤 2. Le couteau suisse Windows : FFmpeg

Sous Linux, nous avons utilisé les bibliothèques C de FFmpeg. Sous Windows, nous allons utiliser le programme FFmpeg directement en ligne de commande (c'est le fichier `ffmpeg.exe` que tu dois placer dans ce dossier si ce n'est pas déjà fait).

C'est un outil incroyablement puissant. Dans notre cas, on va lui demander de :
1. Se connecter à ton microphone Windows (via le système `dshow`).
2. Transformer ta voix en données audio brutes (du PCM 16-bit, le format que notre radio C attend).

## 📜 3. Le chef d'orchestre : Le script PowerShell

Pour éviter de taper de longues commandes incompréhensibles à chaque fois que tu veux parler, nous avons créé le script `live_radio.ps1`. 
*C'est un script PowerShell, le langage natif de Windows.*

**Que fait ce script quand tu double-cliques dessus ?**
1. Il lit le mot de passe dans le fichier `Securite_radio.txt`.
2. Il crée un "tuyau réseau" (TCP Client) vers ton serveur Linux (WSL).
3. Il envoie le mot de passe (`ANTENNE`) dans le tuyau.
4. Si le serveur C accepte (le fameux Mutex !), le script lance FFmpeg pour capturer ton micro et envoie ta voix en temps réel dans le tuyau !

Dès que tu fermes la fenêtre du script, le tuyau se coupe. Le serveur C détecte la fin de l'appel, et relance automatiquement la playlist musicale. Magique, non ?

---

## 🛠️ Comment prendre l'antenne ?

Assure-toi que ta radio (le `Core`) tourne sous Linux avant de faire ça.

**Étape 1 : Trouver le nom de ton microphone**
Windows donne parfois des noms bizarres aux micros. Ouvre un terminal PowerShell dans ton dossier `3_live_client` et tape :
```powershell
.\ffmpeg.exe -list_devices true -f dshow -i dummy
```
Cherche la ligne avec `(audio)`. Note le nom exact de ton micro (par exemple `"Microphone (Realtek Audio)"`).

**Étape 2 : Configurer le script (une seule fois)**
Ouvre le fichier `live_radio.ps1` avec le Bloc-notes (ou VS Code). Trouve la ligne où le microphone est défini, et remplace le nom par le tien.
*Si le mot de passe dans `Securite_radio.txt` n'est pas `ANTENNE`, modifie-le pour qu'il corresponde !*

**Étape 3 : 3, 2, 1... Antenne !**
Fais un clic droit sur `live_radio.ps1` et choisis **"Exécuter avec PowerShell"**.

Dès que le message de confirmation apparaît à l'écran, la musique de la radio s'arrête (ou se met en pause), et tout ce que tu dis dans ton micro est diffusé en direct à tes auditeurs (et fait bouger le visualiseur) !

Ferme simplement la fenêtre noire PowerShell pour rendre l'antenne.

---

## 🏆 Conclusion de l'Academy

**Tu as réussi !** 🎉 
Tu as survécu à l'installation de Linux sous Windows, tu as compilé du C, manipulé la mémoire avec des pointeurs, dompté la Fast Fourier Transform, et envoyé des flux audio sur le réseau.

Prends le temps d'explorer le code, de changer les couleurs du visualiseur, d'ajouter de nouveaux jingles, ou même d'écrire de nouvelles annonces pour l'IA. 

Le code est maintenant à toi. Amuse-toi bien !