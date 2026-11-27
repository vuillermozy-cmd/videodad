# Vidéodad

**En ligne :** https://vuillermozy-cmd.github.io/videodad/ (GitHub Pages, branche `main`, dossier racine). Chaque push sur `main` republie le site en environ une minute.

Transcrire et traduire en français les interviews de voyage. Tout tient dans un seul fichier : `index.html`.

## Mise en route (une seule fois)

1. Créer une clé gratuite sur https://console.groq.com/keys (compte gratuit, sans carte bancaire).
2. Ouvrir Vidéodad, cliquer sur ⚙️ Réglages, coller la clé, puis cliquer sur « Tester la clé ».
3. Facultatif, pour reconnaître automatiquement qui parle : créer un compte gratuit sur https://app.gladia.io, puis coller la clé Gladia dans ⚙️ Réglages. Sans cette clé, on indique qui parle à la main.

## Trois façons de l'utiliser (toutes gratuites)

- **Le plus simple :** copier `index.html` sur le PC et l'ouvrir par double-clic dans Chrome ou Edge.
- **En ligne, avec une adresse fixe :** déposer le dossier sur https://app.netlify.com/drop (compte gratuit),
  ou le publier avec GitHub Pages. On obtient alors une adresse du type `videodad.netlify.app`.

## Utilisation

1. Glisser le fichier son ou vidéo de l'interview.
2. Choisir la langue principale de l'interview. Les passages en français, comme les questions de papa, sont reconnus automatiquement : la langue est détectée pour chaque passage.
3. Cliquer sur « Transcrire et traduire ».
4. Indiquer qui parle : la pastille sous chaque temps passe d'une voix à l'autre à chaque clic. On renomme les voix une fois (« Papa », « Ahmed »…) dans « Qui parle », et le nom change partout.
5. Relire et corriger : un clic sur le temps rejoue le passage. L'étiquette de langue (FR, ES…) se corrige d'un clic. Colonne de gauche : le texte exact, dans la langue parlée. Colonne de droite : tout en français, les passages déjà en français étant recopiés tels quels. Les phrases d'une même personne sont groupées en paragraphes. ✂ coupe une ligne à l'endroit du curseur, ⤓ la joint à la suivante. Les lignes surlignées en jaune sont celles où la machine a douté.
6. Exporter : en haut ou en bas de chaque colonne, les sous-titres `.srt` de cette langue (pour VideoPad). Ils sont recoupés automatiquement en sous-titres de deux lignes au plus. Le texte bilingue `.txt` sert à écrire la trame.

## Limites connues

- Les interviews sont enregistrées **dans le navigateur de ce PC** : elles ne sont pas partagées entre plusieurs ordinateurs, et vider le cache du navigateur les efface. Exporter le `.txt` en sauvegarde.
- Les vidéos très lourdes (plus de 1,5 Go) peuvent saturer la mémoire. Dans ce cas, exporter d'abord le son depuis VideoPad en `.mp3`.
- Le service gratuit de Groq a des quotas horaires et quotidiens. L'app attend et reprend toute seule. Si le quota du jour est épuisé, il faut réessayer le lendemain.
- La voix et le texte passent par les serveurs de Groq (aux États-Unis), et par ceux de Gladia si sa clé est enregistrée.
- La reconnaissance des voix de Gladia se trompe parfois, surtout s'il y a du vent ou si deux personnes parlent en même temps. On corrige d'un clic sur la pastille.
