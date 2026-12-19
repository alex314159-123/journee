# Journée

Planning + habitudes + temps d'écran. Une seule page, aucune dépendance, données stockées sur ton téléphone (localStorage).

## Utilisation

**Planning** : tape ta tâche avec l'heure où tu veux dans la phrase.
- `14h sport` → 14:00
- `réunion 18:30` → 18:30
- `demain 9h30 anglais` → demain, 09:30
- `courses` → sans heure, en bas de la liste

La prochaine tâche à venir est mise en gras. `‹ • ›` pour changer de jour.

**Habitudes** : deux types.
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
Préalable : ouvre l'app une fois dans Chrome, puis *⋮ → Ajouter à l'écran d'accueil*.

Installe **Automate** (LlamaLab, gratuit sur le Play Store), puis crée un flow :

1. **Flow beginning**
2. **Time await** : heure du jour `22:00`.
3. **App usage** : package `com.instagram.android`, période = aujourd'hui depuis minuit jusqu'à maintenant. Range la durée d'utilisation dans la variable `insta`.
4. **App usage** : package `com.supercell.clashroyale`, même période, variable `clash`.
5. **App start** (action VIEW), ou **Browser** : URL =
   ```
   "https://alex314159-123.github.io/journee/#ecran=instagram:" ++ insta ++ "s,clash royale:" ++ clash ++ "s"
   ```
   Le `s` signifie « secondes » : l'app convertit elle-même en minutes.
6. Relie la sortie de 5 à l'entrée de 2 (boucle chaque jour), puis lance le flow.

Au premier lancement, Android te demande d'autoriser **l'accès aux données d'utilisation** pour Automate : accepte.

Pour ajouter une app (TikTok, YouTube…) : un bloc App usage de plus, avec son package. Le package se trouve dans l'adresse de sa page Play Store (`?id=…`). Il faut aussi créer l'habitude « Limite d'écran » du même nom dans l'app.

Pour tester : clique sur ▶ dans Automate en mettant temporairement l'heure du Time await juste après l'heure actuelle.

Pour être grondé dans la journée, remplace le Time await par un **Delay** d'une heure.

### iPhone : semi-automatique
Apple **ne permet à aucune app web ni à aucun raccourci de lire Temps d'écran**. Le plus rapide :
1. App **Raccourcis** → nouveau raccourci :
   - *Demander une entrée* (nombre) : « Minutes Instagram ? »
   - *Demander une entrée* (nombre) : « Minutes Clash Royale ? »
   - *Ouvrir les URL* : `https://…/journee/#ecran=instagram:[Entrée 1],clash royale:[Entrée 2]`
2. *Automatisation* → tous les soirs à 22h → lancer ce raccourci.

Tu lis les chiffres dans Réglages → Temps d'écran, tu les tapes, 10 secondes. Sinon, bouton *+ min* directement dans l'app.
