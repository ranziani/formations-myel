# Formations MYEL – mise en ligne

La base de données est prête. Elle est hébergée sur Supabase (projet « formations-myel », serveurs à Paris) et contient tout l'historique de Chrono de 2025 à 2027 : 475 lignes et un catalogue de 84 cours. Il reste deux étapes, environ 10 minutes au total.

## 1. Publier l'application (gratuit)

**Le plus simple : Netlify Drop**

1. Va sur **https://app.netlify.com/drop** et crée un compte gratuit (avec GitHub ou un e-mail).
2. Glisse le **dossier** décompressé `formations-app` dans la zone prévue.
3. Netlify te donne une adresse du type `https://xxxx.netlify.app`. Dans **Site configuration → Change site name**, tu peux la renommer, par exemple `formations-myel.netlify.app`.

GitHub Pages fonctionne aussi. Si tu préfères cette solution, dépose les fichiers dans un dépôt, puis va dans Settings → Pages.

## 2. Autoriser la connexion par e-mail depuis cette adresse

1. Va sur **https://supabase.com/dashboard**, ouvre le projet **formations-myel**, puis **Authentication → URL Configuration**.
2. Dans **Site URL**, colle l'adresse de l'étape 1 (par exemple `https://formations-myel.netlify.app`).
3. Dans **Redirect URLs**, ajoute la même adresse suivie de `/**`.
4. Clique sur **Save**.

## 3. Utiliser l'application

- Ouvre l'adresse, saisis ton e-mail **ranziani@myel.com** (ou romain@myel.com) et clique sur le lien reçu par mail.
- Sur téléphone : avec Safari, bouton **Partager → Sur l'écran d'accueil** ; avec Chrome, menu **⋮ → Installer l'application**.
- **Pascal** (priviere@myel.com) est déjà autorisé : il lui suffit de recevoir l'adresse.
- Pour ajouter quelqu'un, demande à Claude d'ajouter son adresse aux membres. Toute autre adresse peut se connecter, mais ne voit aucune donnée.

## Ce que fait l'app

- **Planning** : sessions groupées par mois et par semaine. Un clic sur le statut le change, le PAX se modifie directement dans la ligne, et un interrupteur indique « facturé ».
- **Kanban** : une colonne par statut ; on change le statut d'une carte en la glissant d'une colonne à l'autre.
- **Calendrier** : vue par mois.
- **À facturer** : sessions confirmées, terminées et pas encore facturées, avec le total. Le numéro de facture se saisit directement dans la liste.
- **+ Nouvelle session** : le catalogue de cours remplit le code et la durée, et le tarif se calcule automatiquement (Intra 890 €, Prépa/TTT 650 €, sinon selon le PAX : 680, 850 ou 1020 €). Un tarif particulier peut être saisi pour remplacer le tarif automatique.
- Les modifications de Romain et de Pascal apparaissent chez l'autre en direct, et chaque changement est enregistré (qui, quand).

## Bon à savoir

- **Gratuit** : l'offre gratuite de Supabase suffit largement. Un projet gratuit se met en pause après 7 jours sans aucune activité, mais la tâche quotidienne de Claude le garde actif.
- **Claude** lit et modifie la base directement (via le connecteur Supabase), depuis le chat comme dans la tâche du matin.
- **Chrono.xlsx** continue d'être mis à jour chaque jour à partir de l'app.
