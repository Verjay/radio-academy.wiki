# 👁️ 4. Le Visualiseur Graphique

Faire de la radio, c'est génial. Mais *voir* la musique, c'est encore mieux ! 

Jusqu'à présent, notre projet tournait en arrière-plan dans un terminal noir. Avec le dossier `2_visualizer`, nous allons donner des yeux à notre radio en créant une véritable fenêtre graphique animée à 60 images par seconde (FPS).

Voici comment nous allons transformer du son invisible en un spectacle de couleurs.

---

## 🎨 1. La baguette magique : Raylib

Dessiner un simple carré à l'écran en langage C pur est un cauchemar qui demande des centaines de lignes de code complexes (en utilisant OpenGL ou DirectX). 

Pour ne pas devenir fous, nous utilisons **Raylib**. C'est une bibliothèque (une boîte à outils) spécialement conçue pour les créateurs de jeux vidéo et les étudiants. Grâce à elle, dessiner un cercle rouge au milieu de l'écran prend exactement une ligne de code :
`DrawCircle(400, 300, 50, RED);`

C'est Raylib qui va s'occuper d'ouvrir la fenêtre, de gérer la carte graphique, et de lire les clics de ta souris.

---

## 📂 2. L'architecture de notre Visualiseur

Notre code graphique est découpé en trois fichiers principaux :

### 🖼️ Le Metteur en scène : `main.c`
C'est lui qui gère la "boucle de jeu" (Game Loop). À l'intérieur de ce fichier, le code tourne en rond 60 fois par seconde. À chaque tour :
1. Il efface l'écran (met un fond noir).
2. Il écoute un tout petit morceau (un échantillon) de la musique qui est en train de passer.
3. Il demande aux autres fichiers de dessiner les barres ou les cercles.
4. Il affiche l'image finale à l'écran.

### 🔊 Le Visualiseur de Volume : `visu_db.c` (Niveau Débutant)
C'est la visualisation la plus simple. Ce module calcule l'**Amplitude** globale du son (le volume en décibels, ou dB). 
* **Le rendu :** On utilise ce chiffre pour faire grossir ou rétrécir une forme géométrique. S'il y a un gros "BOUUM" dans la musique, le cercle à l'écran explose de taille. Lors d'un silence, il devient tout petit.

### 🌈 Le Visualiseur de Fréquences : `visu_dynamique.c` (Niveau Avancé)
As-tu déjà vu ces barres graphiques qui sautent indépendamment les unes des autres sur les vieilles chaînes hi-fi ? C'est ce que fait ce module.
Il est capable de séparer les **Basses** (à gauche), les **Médiums** (au centre), et les **Aigus** (à droite). Mais comment fait-il pour séparer ces sons alors qu'ils sont tous mélangés dans la musique ?

---

## 🍓 3. Le secret mathématique : La FFT

C'est LE concept clé du traitement audio : la **Fast Fourier Transform** (Transformée de Fourier Rapide).

**L'analogie du Smoothie :**
Imagine qu'on te donne un verre de smoothie mixé et qu'on te demande : *"Combien y a-t-il de fraises, de bananes et de kiwis là-dedans ?"* C'est impossible à l'œil nu ! Tout est mélangé.
Le son de ton ordinateur, c'est un smoothie. La batterie, la guitare et la voix sont mixées en une seule onde compliquée (le signal temporel).

La **FFT**, c'est une machine mathématique magique. Tu y verses ton smoothie (l'onde sonore), et elle te recrache les ingrédients séparés :
* 10% de Fraise (Basses fréquences - de 20 Hz à 250 Hz)
* 50% de Banane (Médiums - la voix humaine - de 250 Hz à 4000 Hz)
* 40% de Kiwi (Aigus - les cymbales - de 4000 Hz à 20000 Hz)

Dans notre code `visu_dynamique.c`, nous utilisons cette "machine mathématique" pour calculer la hauteur de chaque petite barre graphique indépendamment !

---

## 🛠️ Comment lancer le Visualiseur ?

Pendant que ta radio (le `Core`) tourne déjà dans un premier terminal, nous allons ouvrir le visualiseur.

1. Ouvre **un nouveau terminal Linux** (garde l'autre ouvert pour la radio).
2. Place-toi dans le dossier du visualiseur :
```bash
cd ~/projet-radio/2_visualizer
```
3. Compile le code (grâce à notre super Makefile) :
```bash
make
```
4. Lance l'application graphique :
```bash
./visualizer
```

*(Note pour WSL : Si tu es sur Windows 11, la fenêtre graphique devrait s'ouvrir toute seule comme par magie grâce à WSLg. Si tu es sur une vieille version de Windows 10, il faudra peut-être configurer un serveur X11 comme VcXsrv).*

**Profite du spectacle !** 🎧

👉 Pour finir en beauté, découvrons comment interrompre la musique pour parler au micro avec le **[5. Client de Direct](Live-Client)** !