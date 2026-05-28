# 🏋️ WOD Designer

> Générateur intelligent de Workout of the Day · Smart Workout of the Day generator
> Bilingue FR/EN · 100 % côté client · zéro dépendance · hébergeable partout

---

## 🇫🇷 Français

**WOD Designer** est un outil web autonome (un seul fichier `index.html`) qui génère des WOD CrossFit adaptés à la fois aux **objectifs du jour** et à une **logique de progression long terme**.

### Fonctionnalités

- **Filtres du jour** : objectif principal (force, métcon, gymnastique, hypertrophie, technique haltéro, endurance, récupération active), niveau (débutant / intermédiaire / RX), durée disponible (6–45 min) et matériel disponible.
- **Formats CrossFit standards** : AMRAP, For Time, EMOM, Tabata, Chipper, Rounds For Time, blocs de Force.
- **Équilibrage des filières & patterns moteurs** : l'algorithme suit les 7 derniers WOD générés (stockés localement) et **pénalise les patterns moteurs récemment sollicités** (squat, hinge, push, pull, core, locomotion, olympic) pour éviter la surcharge. Une barre de fatigue visualise l'équilibre.
- **Périodisation long terme** : 5 phases (Base/Accumulation, Construction, Affûtage/Peak, Décharge/Deload) qui modulent automatiquement le **volume** et l'**intensité** des schémas de répétitions.
- **Scaling automatique** : conseils adaptés au niveau choisi.
- **Bilingue** : bascule FR/EN instantanée de toute l'interface et des WOD générés.
- **Export** : copie du WOD en texte brut en un clic.

### Utilisation

Ouvrez simplement `index.html` dans un navigateur, ou hébergez le fichier (GitHub Pages, WordPress, OVH…). Aucune installation, aucun backend, aucune donnée envoyée à un serveur (l'historique d'équilibrage reste dans le `localStorage` du navigateur).

### Intégration blog / WordPress

Le fichier étant autonome, il s'intègre via une `<iframe>` ou directement dans une page HTML personnalisée.

---

## 🇬🇧 English

**WOD Designer** is a standalone web tool (single `index.html` file) that generates CrossFit WODs tuned to both your **daily goals** and a **long-term progression logic**.

### Features

- **Daily filters**: main goal (strength, metcon, gymnastics, hypertrophy, oly technique, endurance, active recovery), level (beginner / intermediate / RX), available time (6–45 min) and available equipment.
- **Standard CrossFit formats**: AMRAP, For Time, EMOM, Tabata, Chipper, Rounds For Time, Strength blocks.
- **Energy-system & movement-pattern balancing**: the engine tracks the last 7 generated WODs (stored locally) and **penalizes recently used movement patterns** (squat, hinge, push, pull, core, locomotion, olympic) to avoid overload. A fatigue bar visualizes the balance.
- **Long-term periodization**: 5 phases (Base/Accumulation, Build, Peak/Taper, Deload) that automatically modulate **volume** and **intensity** of rep schemes.
- **Automatic scaling**: advice tailored to the chosen level.
- **Bilingual**: instant FR/EN switch for the whole UI and generated WODs.
- **Export**: copy the WOD as plain text in one click.

### Usage

Just open `index.html` in a browser, or host the file (GitHub Pages, WordPress, OVH…). No install, no backend, no data sent to any server (balancing history stays in the browser `localStorage`).

---

## ⚙️ Algorithme / How it works

1. **Sélection des mouvements** — chaque mouvement est catégorisé par *pattern moteur* et *filière énergétique* (phosphagène / glycolytique / aérobie). Un score combine : alignement avec l'objectif, filière prioritaire, et **pénalité de fatigue** issue de l'historique.
2. **Schéma de répétitions** — calculé selon le type d'unité (reps, mètres, calories, secondes), modulé par le niveau et la phase de périodisation.
3. **Choix du format** — automatique selon l'objectif et la durée, ou imposé manuellement.

## ⚠️ Avertissement / Disclaimer

Outil éducatif. Adaptez les charges et mouvements à votre niveau réel. En cas de doute médical, consultez un professionnel. / Educational tool. Adapt loads and movements to your actual level. Consult a professional if in doubt.

## 📄 Licence / License

MIT
