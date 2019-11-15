# Introduction
Le but de cette application est de s'affranchir des fiches papiers lors de parties de minigolf.
Dans un second temps l'application sera capable de garder une trace des différentes parties de minigolf effectuées afin de ressortir des statistiques.
# Description technique
* L'application sera ecrite en Kotlin.
* Elle utilisera les fonctions GPS et Bluetooth.
* Elle utilisera une base de donnée interne.
# Fonctionnalités
## Principales
* L'application sera capable de détecter sur quelle minigolf l'utilisateur se trouve grâce au GPS.
* Un smartphone master pourra créer une partie et les autres smartphones pourront se connecter à la partie via Bluetooth.
* Les smartphones connectés pourront inscrire leurs scores et l'affichage sera actualisé sur les autres smartphones.
## Secondaires
* Une fois la partie terminée, les données sont ajoutées à une base de données internes (SQLite ou autres).
* Des statistiques pourront être affichées grâce à la base de donnée.
## Maquette