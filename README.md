# 🧠 Quizzler - Application de Quiz Flutter

Une application de quiz interactive développée avec Flutter qui teste vos connaissances avec une série de questions Vrai/Faux.

## 📱 Aperçu

Quizzler est une application mobile simple et élégante qui présente aux utilisateurs une série de questions auxquelles ils doivent répondre par Vrai ou Faux. L'application suit le score de l'utilisateur et affiche une alerte à la fin du quiz.

## ✨ Fonctionnalités

- ✅ 13 questions de culture générale variées
- 🎯 Interface utilisateur intuitive avec boutons Vrai/Faux
- 📊 Système de suivi des scores avec icônes visuelles (✓ pour correct, ✗ pour incorrect)
- 🔄 Réinitialisation automatique du quiz à la fin
- 🎨 Design moderne avec thème sombre
- 📱 Interface responsive et adaptative

## 🛠️ Technologies utilisées

- **Flutter** - Framework de développement
- **Dart** - Langage de programmation
- **rflutter_alert** - Package pour les alertes

## 📋 Prérequis

Avant de commencer, assurez-vous d'avoir installé :

- Flutter SDK (version 2.0 ou supérieure)
- Dart SDK
- Un éditeur de code (VS Code, Android Studio, etc.)
- Un émulateur Android/iOS ou un appareil physique

## 🚀 Installation

1. **Clonez le dépôt**
```bash
git clone https://github.com/votre-username/quizzler.git
cd quizzler
```

2. **Installez les dépendances**
```bash
flutter pub get
```

3. **Lancez l'application**
```bash
flutter run
```

## 📦 Dépendances

Ajoutez cette dépendance dans votre fichier `pubspec.yaml` :

```yaml
dependencies:
  flutter:
    sdk: flutter
  rflutter_alert: ^2.0.7
```

## 📂 Structure du projet

```
quizzler/
│
├── lib/
│   ├── main.dart           # Point d'entrée de l'application
│   ├── quiz_brain.dart     # Logique du quiz et gestion des questions
│   └── question.dart       # Modèle de données pour les questions
│
├── pubspec.yaml            # Configuration et dépendances
└── README.md               # Documentation
```

## 🎮 Comment jouer

1. Lancez l'application
2. Lisez la question affichée à l'écran
3. Appuyez sur le bouton **True** (Vert) ou **False** (Rouge)
4. Observez votre score en bas de l'écran :
   - ✓ vert = bonne réponse
   - ✗ rouge = mauvaise réponse
5. Continuez jusqu'à la fin du quiz
6. Une alerte vous informera que vous avez terminé
7. Le quiz se réinitialise automatiquement

## 💡 Exemples de questions

- "Some cats are actually allergic to humans" (Vrai)
- "Google was originally called 'Backrub'" (Vrai)
- "You can lead a cow down stairs but not up stairs" (Faux)
- Et 10 autres questions passionnantes !

## 🔧 Personnalisation

### Ajouter de nouvelles questions

Modifiez le fichier `quiz_brain.dart` et ajoutez vos questions dans `_questionBank` :

```dart
Question('Votre question ici', true), // ou false
```

### Modifier les couleurs

Dans `main.dart`, personnalisez les couleurs :

```dart
backgroundColor: Colors.grey.shade900,  // Couleur de fond
color: Colors.green,                    // Bouton True
color: Colors.red,                      // Bouton False
```

## 🐛 Résolution des problèmes

**Problème : FlatButton déprécié**
- Solution : Le code utilise maintenant `TextButton` à la place

**Problème : Erreur de type privé**
- Solution : Les propriétés de la classe `Question` sont publiques

## 📱 Compatibilité

- ✅ Android
- ✅ iOS
- ✅ Web (avec quelques ajustements)

## 🤝 Contribution

Les contributions sont les bienvenues ! N'hésitez pas à :

1. Fork le projet
2. Créer une branche pour votre fonctionnalité (`git checkout -b feature/NouvelleFonctionnalite`)
3. Commit vos changements (`git commit -m 'Ajout d'une nouvelle fonctionnalité'`)
4. Push vers la branche (`git push origin feature/NouvelleFonctionnalite`)
5. Ouvrir une Pull Request

## 📄 Licence

Ce projet est sous licence MIT. Voir le fichier `LICENSE` pour plus de détails.

## 👨‍💻 Auteur

Créé avec ❤️ par Giuseppe Dev

## 🙏 Remerciements

- Flutter team pour le framework incroyable
- Package rflutter_alert pour les alertes élégantes
- Tous les contributeurs qui ont aidé à améliorer ce projet

## 📧 Contact

Pour toute question ou suggestion :
- Email : ngonojosephcyrille@gmail.com

---

⭐ N'oubliez pas de mettre une étoile si ce projet vous a aidé !# Quizzler-Apps-questions
