# 🧾 Documentation du header d'un article

[Exemple Article](https://github.com/balades-parisiennes/code/blob/master/content/posts/mystere-cleopatre.md?plain=1)

Ce tableau décrit les champs utilisés dans l’en-tête (`+++`) d’un article

| Champ              | Type         | Description                                                                 |
|--------------------|--------------|-----------------------------------------------------------------------------|
| `title`            | *String*     | Titre de l’article affiché sur la page et dans les balises HTML            |
| `date`             | *DateTime*   | Date de publication. Sert à l’ordre chronologique et au calendrier RSS     |
| `draft`            | *Boolean*    | `true` si l’article est encore en brouillon, `false` s’il est publié       |
| `img`              | *URL/String* | URL d’une image d’en-tête, peut être une URL CDN (ex : Cloudinary)         |
| `author`           | *String*     | Nom de l’auteur ou de la contributrice                                     |
| `tags`             | *Liste*      | Liste de mots-clés pour le classement et les filtres thématiques           |

### 📌 Section `[info_pratiques]`

| Champ                 | Type       | Description                                                                 |
|-----------------------|------------|-----------------------------------------------------------------------------|
| `debut`               | *Date*     | Date de début de l’exposition ou événement                                 |
| `fin`                 | *Date*     | Date de fin de l’événement                                                 |
| `lieu`                | *String*   | Nom du lieu (ex : musée, salle, galerie)                                   |
| `map`                 | *URL*      | Lien vers une carte (ex : Google Maps)                                     |
| `tarif`               | *String*   | Tarif d’entrée (ex : "15 €", "Gratuit")                                    |
| `billetterie`         | *URL*      | Lien vers la billetterie en ligne                                          |

---
