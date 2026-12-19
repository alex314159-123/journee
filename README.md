# Journée

Planning + habitudes + temps d'écran. Une seule page, aucune dépendance, données stockées sur ton téléphone (localStorage).

## Utilisation

**Planning** : icône calendrier pour sauter à un jour, bouton *Aujourd'hui* pour revenir. Tape ta tâche avec l'heure où tu veux dans la phrase.
- `14h sport` → 14:00
- `réunion 18:30` → 18:30
- `demain 9h30 anglais` → demain, 09:30
- `courses` → sans heure, en bas de la liste

Les tâches sont rangées par heure (sans heure tout en bas) ; glisse la poignée ⠿ pour changer l'ordre, touche l'heure pour la modifier.

**Habitudes** : un seul champ. Un nom seul (`Sport`) = à cocher ; un nom d'app + des minutes (`Instagram 45`) = limite d'écran. Onglet *Statistiques* : % d'habitudes tenues cette semaine, ce mois-ci, cette année, avec graphe et détail par habitude.
- *À cocher* : Sport, Anglais, Devoirs, Sortir… Coche chaque jour, la série 🔥 s'affiche.
- *Limite d'écran* : `Instagram 45`, `Clash Royale 30` (minutes, ou `1h`). Validée automatiquement si tu restes en dessous, **barrée en rouge** si tu dépasses, avec un message qui te remonte les bretelles (plus le dépassement est grand, plus c'est sévère).

## Mettre en ligne sur GitHub Pages

1. Crée un dépôt sur GitHub (ex. `journee`).
2. Envoie les fichiers `index.html`, `manifest.json`, `sw.js`, `icon.svg`, `README.md`.
3. *Settings → Pages → Source : Deploy from a branch → main / root*.
4. Ouvre `https://alex314159-123.github.io/journee/` sur ton téléphone → *Partager → Sur l'écran d'accueil*. Elle s'ouvre alors comme une vraie app, et marche hors-ligne.

## Récupérer le temps d'écran du téléphone

L'app accepte un lien de ce format, qui remplit le temps d'écran du jour :

```
https://alex314159-123.github.io/journee/#ecran=instagram:52,clash royale:30
```

(Le bouton *Copier le lien d'import* dans l'onglet Habitudes te le génère avec tes apps.)

### Android : automatique avec Automate
Le protocole complet, pas à pas, est **dans l'app** : onglet *Habitudes* → *Comment connecter mon téléphone*.
Il est généré avec tes propres limites d'écran (identifiants des apps, noms de variables, lien à coller), avec un bouton *Copier* pour chaque valeur.
