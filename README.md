## Modifiez la fonctionnalité de téléchargement de l'application

```typescript
// Importer les modules nécessaires
import axios from 'axios';

// Définir la fonction pour télécharger l'application
async function téléchargerApplication(appUrl: string) {
  try {
    // Utiliser l'axios pour télécharger l'application
    const response = await axios.get(appUrl, { responseType: 'arraybuffer' });
    // Rendre le contenu de la réponse
    return response.data;
  } catch (error) {
    // Afficher un message d'erreur si l'erreur se produit
    console.error('Erreur lors du téléchargement de l\'application:', error);
    return null;
  }
}
```

## Ajouter une fonctionnalité de téléchargement pour l'application Slay the Spire

```typescript
// Importer les modules nécessaires
import axios from 'axios';

// Définir la fonction pour télécharger l'application
async function téléchargerApplicationSlayTheSpire() {
  try {
    // Utiliser l'axios pour télécharger l'application
    const response = await axios.get('https://github.com/com.humble.SlayTheSpire/releases/latest', { responseType: 'arraybuffer' });
    // Rendre le contenu de la réponse
    return response.data;
  } catch (error) {
    // Afficher un message d'erreur si l'erreur se produit
    console.error('Erreur lors du téléchargement de l\'application Slay the Spire:', error);
    return null;
  }
}
```

## Utiliser la fonctionnalité de téléchargement pour l'application Slay the Spire

```typescript
// Appeler la fonction pour télécharger l'application Slay the Spire
const téléchargement = téléchargerApplicationSlayTheSpire();

// Afficher le contenu téléchargé
console.log(téléchargement);
```