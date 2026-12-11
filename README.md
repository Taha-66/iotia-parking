# IoTIA Parking — Reconnaissance de plaques tunisiennes & contrôle d'accès IoT-IA

Projet IoT-IA de bout en bout (**MP2L · 2026 — Taha Mabrouk**) : détection et lecture en temps réel des plaques d'immatriculation tunisiennes (22 catégories), transport chiffré MQTT/TLS via EMQX Cloud, worker Node.js avec validation et déduplication, base de données Supabase (PostgreSQL, Auth, Realtime, Storage privé, RLS) et tableau de bord opérateur Next.js.

## Contenu du dépôt

- `code/` : Application complète
  - `app/` : Tableau de bord opérateur Next.js 16 (caméra en direct, dernière détection, barrière simulée, historique, gestion dynamique de l'allowlist pour les 22 types de plaques)
  - `device/` : Script Python (`main.py`) d'inférence webcam/image (YOLOv8n + lecteur neuronal CRNN v7), vote temporel (`FrameVote`), porte de présence (`PresenceGate`) et simulateur de barrière MQTT
  - `worker/` : Passerelle Node.js (`index.mjs`) MQTT ↔ Supabase (validation, allowlist, accusés, expiration des commandes, flux vidéo cloud)
  - `lib/` : Catalogue des 22 catégories tunisiennes (`plates.mjs`), validation stricte (`protocol.mjs`)
  - `supabase/` : Schéma SQL, RLS, migrations et vérifications
  - `tests/` : Tests unitaires de protocole (`npm test`)
- `rapport/` :
  - `Taha_mabrouk_IoT.pdf` : Compte rendu complet du projet
  - `Presentation_Immatriculation_Tunisie_IoT.pdf` : Présentation thématique sur l'immatriculation en Tunisie, l'apport du projet et le travail réalisé
- `docs/` : Cahier des charges, étude des formats tunisiens et extraits de plaques (`docs/plates/`)
- `phone_plates/` & `phone_plates_hd/` : Planches et visuels HD (`1344×756`) des 27 formats tunisiens pour démonstration devant la webcam
- `scripts/` : Scripts PowerShell d'installation (`1_INSTALL.ps1`) et de lancement de la démonstration (`2_START_DEMO.ps1`)

## Lancement rapide (local)

1. Renseigner `code/.env.local` (d'après `.env.example`) et `code/.env.worker` (d'après `.env.worker.example`).
2. Installer les dépendances et vérifier les tests :
   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts\1_INSTALL.ps1
   ```
3. Démarrer la démonstration (Worker + Caméra IA + Dashboard `http://127.0.0.1:3000`) :
   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts\2_START_DEMO.ps1
   ```

> **Note :** Les fichiers `.env*`, l'environnement `.venv/` et les poids des modèles (`code/models/`) ne sont pas versionnés dans ce dépôt.
