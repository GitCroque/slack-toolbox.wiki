# 🚀 Slack Toolbox

> **Suite professionnelle pour gérer votre espace de travail Slack**

Gérez facilement vos utilisateurs, canaux, sauvegardes et audits avec des outils CLI puissants.

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Tests](https://img.shields.io/badge/tests-213%20passent-success)](./tests/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## ⚡ Démarrage Rapide

```bash
# Installation
git clone https://github.com/GitCroque/slack-toolbox.git
cd slack-toolbox
python3 setup_wizard.py

# Utilisation
python slack-manager.py
```

C'est tout ! L'assistant configure automatiquement votre environnement.

---

## ✨ Fonctionnalités

| Catégorie | Fonctionnalités |
|-----------|----------------|
| **👥 Utilisateurs** | Lister, inviter, exporter, désactiver, statistiques |
| **💬 Canaux** | Créer, archiver, gérer membres, détecter inactifs |
| **🔍 Audit** | Permissions, activité, doublons, conformité |
| **💾 Sauvegarde** | Backup complet, comparaison, export historique |
| **📊 Rapports** | Stats, dashboards, PDF, alertes intelligentes |

---

## 📚 Documentation

Toute la documentation est disponible dans le Wiki :

- **[Installation](INSTALLATION.md)** - Guide d'installation complet
- **[Configuration](CONFIGURATION.md)** - Configuration détaillée
- **[Utilisation](UTILISATION.md)** - Guide utilisateur
- **[Architecture](ARCHITECTURE.md)** - Architecture technique
- **[Développement](DEVELOPPEMENT.md)** - Guide développeur
- **[FAQ](FAQ.md)** - Questions fréquentes
- **[Sécurité](SECURITE.md)** - Bonnes pratiques sécurité

---

## 🎯 Exemples

```bash
# Lister les utilisateurs
make list-users

# Inviter depuis CSV
make invite-users

# Audit de permissions
make audit-permissions

# Sauvegarde complète
make backup

# Alertes intelligentes
make smart-alerts
```

Plus de 60 commandes disponibles via `make help`

---

## 🔐 Sécurité

- ✅ Validation complète des entrées
- ✅ Mode dry-run pour tester sans risque
- ✅ Tokens jamais loggés
- ✅ Scan sécurité automatique (Bandit, Safety)
- ✅ Pre-commit hooks

Voir [Guide de sécurité](SECURITE.md) pour plus de détails.

---

## 🧪 Tests

```bash
make test              # Lancer tous les tests
make test-coverage     # Tests avec couverture
```

**213 tests** | **98.6% de succès** | **~45% de couverture**

---

## 🤝 Contribution

Les contributions sont bienvenues ! Consultez le [Guide développeur](DEVELOPPEMENT.md)

```bash
git checkout -b feature/ma-fonctionnalite
make test && make lint
git commit -m "Add: Ma fonctionnalité"
```

---

## 📄 Licence

MIT - Voir [LICENSE](LICENSE)

---

## 🌟 Support

- **Documentation** : [Wiki complet](./wiki/)
- **Issues** : [GitHub Issues](https://github.com/GitCroque/slack-toolbox/issues)
- **Email** : gitcroque@example.com

---

**⭐ Si ce projet vous aide, donnez-lui une étoile !**
