# 📋 Guide d'utilisation - Application de Gestion de Tâches ND COLOR

## 🎯 Description

Application web interactive complète pour gérer les tâches du salon de coiffure ND COLOR.
100% HTML5/CSS3/Bootstrap 5.3.0/JavaScript - Fonctionne sans serveur !

---

## ✨ Fonctionnalités Principales

### ✅ **CORRECTIONS APPORTÉES**

1. **✅ STATISTIQUES AFFICHÉES CORRECTEMENT**
   - Icônes dans des cercles colorés
   - Bordures de couleur sur le côté gauche
   - Design moderne et élégant
   - Animation au survol
   - Cliquables pour filtrer les tâches

2. **✅ IMPORT/EXPORT JSON COMPLET**
   - Export des tâches au format JSON
   - Import de fichiers JSON pour recharger les données
   - Validation des données importées
   - Messages de confirmation
   - Format compatible et réutilisable

### 📊 **Gestion complète des tâches**
- ✏️ Créer de nouvelles tâches
- 📝 Modifier les tâches existantes
- 🗑️ Supprimer des tâches
- 👁️ Visualiser toutes les tâches

### 🔍 **Recherche et filtrage avancés**
- 🔎 Recherche en temps réel par titre/description
- 📌 Filtre par statut (En attente, En cours, Terminée)
- 🎯 Filtre par priorité (Haute, Moyenne, Basse)
- 🔄 Tri multiple (Date, Priorité, Titre)

### 💾 **Sauvegarde automatique**
- Stockage local dans le navigateur (localStorage)
- Données conservées entre les sessions
- Aucune perte de données en fermant le navigateur

### 📤 **Import/Export de données**
- 📥 **IMPORT** : Importez vos tâches depuis un fichier JSON
- 📤 **EXPORT** : Exportez vos tâches pour sauvegarde
- 🔄 **RÉUTILISATION** : Rechargez vos données facilement

---

## 🚀 Installation et Utilisation

### **Étape 1 : Ouvrir l'application**
1. Double-cliquez sur le fichier `gestion-taches-complete.html`
2. L'application s'ouvre dans votre navigateur par défaut
3. Des tâches d'exemple sont créées automatiquement

### **Étape 2 : Tester les fonctionnalités**
- Créez, modifiez, supprimez des tâches
- Utilisez les filtres et la recherche
- Cliquez sur les statistiques pour filtrer

---

## 📥 COMMENT IMPORTER DES TÂCHES

### **Méthode 1 : Depuis la navigation**
1. Cliquez sur **"Importer"** dans le menu de navigation
2. Sélectionnez votre fichier JSON
3. Les tâches sont automatiquement chargées
4. Un message de confirmation s'affiche

### **Méthode 2 : Depuis la zone de filtres**
1. Cliquez sur le bouton **"Importer"** vert dans les filtres
2. Sélectionnez votre fichier JSON
3. Confirmation immédiate

### **Méthode 3 : Raccourci clavier**
- Appuyez sur `Ctrl + I` (Windows/Linux)
- Appuyez sur `Cmd + I` (Mac)

### **⚠️ Format du fichier JSON**
Le fichier doit contenir un tableau d'objets avec cette structure :
```json
[
  {
    "id": 1234567890,
    "title": "Titre de la tâche",
    "description": "Description détaillée",
    "status": "pending",
    "priority": "high",
    "created_at": "2024-11-18T10:00:00.000Z",
    "updated_at": "2024-11-18T10:00:00.000Z"
  }
]
```

**Valeurs acceptées :**
- **status** : `pending`, `in_progress`, `completed`
- **priority** : `low`, `medium`, `high`

---

## 📤 COMMENT EXPORTER DES TÂCHES

### **Méthode 1 : Depuis la navigation**
1. Cliquez sur **"Exporter"** dans le menu
2. Le fichier JSON est téléchargé automatiquement
3. Nom du fichier : `ndcolor-tasks-YYYY-MM-DD.json`

### **Méthode 2 : Raccourci clavier**
- Appuyez sur `Ctrl + E` (Windows/Linux)
- Appuyez sur `Cmd + E` (Mac)

### **📁 Fichier exporté**
- Format : JSON
- Contient : Toutes vos tâches actuelles
- Utilisation : Réimportable à tout moment

---

## 🎨 Utilisation des Statistiques

### **Cartes de statistiques**
Les 3 cartes en haut affichent :
- 🕐 **En attente** : Tâches non commencées (orange)
- ⚙️ **En cours** : Tâches en progression (bleu)
- ✅ **Terminées** : Tâches complétées (vert)

### **Interaction**
- **Cliquez** sur une carte pour filtrer les tâches
- **Survolez** pour voir l'effet d'animation
- Les chiffres se mettent à jour en temps réel

---

## ⌨️ Raccourcis Clavier

| Raccourci | Action |
|-----------|--------|
| `Ctrl + N` / `Cmd + N` | Créer une nouvelle tâche |
| `Ctrl + I` / `Cmd + I` | Importer des tâches |
| `Ctrl + E` / `Cmd + E` | Exporter des tâches |
| `Échap` | Retour à la liste |

---

## 📝 Exemple d'utilisation complète

### **Scénario : Sauvegarde et restauration**

1. **JOUR 1 - Création des tâches**
   - Créez vos tâches dans l'application
   - Elles sont sauvegardées automatiquement
   
2. **JOUR 1 - Export de sauvegarde**
   - Cliquez sur "Exporter" (`Ctrl + E`)
   - Conservez le fichier JSON en lieu sûr
   
3. **JOUR 2 - Travail sur un autre ordinateur**
   - Ouvrez l'application
   - Cliquez sur "Importer" (`Ctrl + I`)
   - Sélectionnez votre fichier JSON
   - Toutes vos tâches sont restaurées !

4. **JOUR 3 - Mise à jour**
   - Modifiez vos tâches
   - Exportez à nouveau pour mettre à jour la sauvegarde

---

## 🎯 Cas d'usage pratiques

### **1. Migration de données**
```
Ancien ordinateur → Exporter → Fichier JSON → Nouvel ordinateur → Importer
```

### **2. Sauvegarde régulière**
- Exportez vos tâches chaque semaine
- Conservez les fichiers datés
- Restaurez si besoin

### **3. Partage d'équipe**
- Exportez vos tâches
- Envoyez le fichier JSON à vos collègues
- Ils importent sur leur poste

### **4. Archivage**
- Exportez les tâches terminées
- Effacez-les de l'application
- Conservez l'archive JSON

---

## 🐛 Résolution de problèmes

### **Les statistiques n'apparaissent pas**
✅ **RÉSOLU** : Nouvelle version avec statistiques corrigées

### **L'import ne fonctionne pas**
- Vérifiez que le fichier est bien au format `.json`
- Vérifiez la structure des données
- Consultez le fichier d'exemple fourni

### **Les données disparaissent**
- Vérifiez que localStorage est activé dans votre navigateur
- N'utilisez pas le mode navigation privée
- Exportez régulièrement vos données

### **Le fichier d'exemple ne s'importe pas**
- Assurez-vous de ne pas l'avoir modifié
- Téléchargez à nouveau le fichier d'exemple
- Vérifiez l'encodage (UTF-8)

---

## 📦 Fichiers fournis

### **1. gestion-taches-complete.html**
- Application principale complète
- Statistiques fonctionnelles
- Import/Export intégré
- Prête à l'emploi

### **2. ndcolor-tasks-exemple.json**
- Fichier d'exemple avec 10 tâches
- À utiliser pour tester l'import
- Structure de référence

### **3. README.md**
- Ce guide d'utilisation
- Instructions détaillées
- Exemples et astuces

---

## 🎨 Personnalisation

### **Couleurs**
Les couleurs sont définies dans `:root` :
- `--primary-color: #d4af37` (Or)
- `--success-color: #27ae60` (Vert)
- `--warning-color: #f39c12` (Orange)
- `--danger-color: #e74c3c` (Rouge)

### **Police**
- Titres : Playfair Display
- Texte : Poppins

---

## 🔒 Sécurité et Confidentialité

- ✅ Toutes les données restent sur votre ordinateur
- ✅ Aucune connexion à internet requise (après 1er chargement)
- ✅ Aucun serveur externe
- ✅ Pas de collecte de données
- ✅ 100% privé et confidentiel

---

## 📱 Compatibilité

### **Navigateurs supportés**
- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ Opera 76+

### **Appareils**
- 💻 Desktop (Windows, Mac, Linux)
- 📱 Tablettes (iPad, Android)
- 📱 Smartphones (iOS, Android)

---

## 💡 Astuces et Conseils

1. **Sauvegardez régulièrement**
   - Exportez vos tâches chaque semaine
   - Conservez plusieurs versions

2. **Organisez vos exports**
   - Nommez vos fichiers avec la date
   - Exemple : `ndcolor-2024-11-18-backup.json`

3. **Utilisez les filtres**
   - Filtrez par statut pour voir les tâches urgentes
   - Utilisez la recherche pour retrouver rapidement

4. **Raccourcis clavier**
   - Gagnez du temps avec Ctrl+N, Ctrl+I, Ctrl+E

5. **Statistiques cliquables**
   - Cliquez sur les cartes de stats pour filtrer rapidement

---

## 📞 Support

### **Questions ?**
Cette application a été développée par **Jean-Claude Lugo** pour **MODE 83**

### **Problème technique ?**
Vérifiez :
1. Que vous utilisez un navigateur moderne
2. Que JavaScript est activé
3. Que localStorage est disponible

---

## 🎓 Formation

Cette application a été créée dans le cadre de la formation :
- **Organisme** : MODE 83
- **Programme** : REMN 2025 & DWWM
- **Technologies** : HTML5, CSS3, Bootstrap 5.3.0, JavaScript ES6+

---

## ✅ Checklist de vérification

Avant de commencer à utiliser l'application :

- [ ] Fichier HTML téléchargé
- [ ] Navigateur moderne installé
- [ ] Fichier d'exemple JSON disponible
- [ ] Guide d'utilisation lu
- [ ] Test d'import/export effectué
- [ ] Sauvegarde configurée

---

## 🌟 Fonctionnalités Premium

Cette version inclut :
- ✨ Animations fluides
- 🎨 Design moderne et élégant
- 📊 Statistiques en temps réel
- 💾 Sauvegarde automatique
- 📤 Import/Export JSON
- 🔍 Recherche instantanée
- 🎯 Filtrage avancé
- ⌨️ Raccourcis clavier
- 📱 Design responsive
- 🎨 Interface intuitive

---

## 📚 Ressources supplémentaires

- **Bootstrap 5.3.0** : https://getbootstrap.com/
- **Bootstrap Icons** : https://icons.getbootstrap.com/
- **Google Fonts** : https://fonts.google.com/

---

**Bon travail avec votre application de gestion de tâches ! 🎉**

---

*Document créé le 18 novembre 2024*  
*Dernière mise à jour : 18 novembre 2024*  
*Version : 2.0 - Import/Export fonctionnel*
