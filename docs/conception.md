# Conception — Babil

## 1. Idée

Messagerie instantanée Web simple et rapide : on s'inscrit, on ajoute des contacts par leur pseudo,
puis on discute en privé ou dans des salons de groupe. Touche personnelle : **réactions emoji** sur les messages.

## 2. Arborescence du site

```
index.html (Accueil) ── aide.html (Aide, FAQ, à propos)
   ├── inscription.html ─┐
   └── connexion.html ───┤ connexion réussie
                         ▼
chat.html   (Messagerie) ── profil.html (pseudo, couleur, mot de passe)
   ├── Barre latérale
   │     ├── Onglet « Salons »    → liste des salons, bouton « Nouveau salon »
   │     └── Onglet « Contacts »  → ajout par pseudo, liste des contacts
   ├── Conversation
   │     ├── En-tête (nom, statut, bouton Membres)
   │     ├── Messages (horodatés, réactions, ✓/✓✓)
   │     ├── « X est en train d'écrire… »
   │     └── Zone de saisie (📎 image, texte, Envoyer)
   └── Boîtes de dialogue : Nouveau salon · Membres du salon
```

## 3. Maquettes (fil de fer)

### Ordinateur (≥ 768 px)

```
┌──────────────────────────┬─────────────────────────────────────────────┐
│ (A) Alice      🔔 🚪     │ (B) bob_2 · en ligne                    👥  │
│ [ Salons ② ][ Contacts ] ├─────────────────────────────────────────────┤
│ [ ＋ Nouveau salon      ] │                  ─ Aujourd'hui ─            │
│ ┌──────────────────────┐ │ ┌──────────────────┐                        │
│ │(B) bob_2       15:43 │ │ │ Salut !    15:40 │                        │
│ │    Tu as vu… ①       │ │ └──────────────────┘ 👍1                    │
│ ├──────────────────────┤ │                        ┌──────────────────┐ │
│ │(É) # Équipe    14:02 │ │                        │ Oui ! 15:41 ✓✓   │ │
│ │    Réunion à 14h     │ │                        └──────────────────┘ │
│ └──────────────────────┘ │ bob_2 est en train d'écrire…                │
│                          │ [📎][ Écrire un message…        ][Envoyer]  │
└──────────────────────────┴─────────────────────────────────────────────┘
```

### Téléphone (< 768 px) : un seul panneau à la fois

```
┌───────────────────┐        ┌───────────────────┐
│ (A) Alice   🔔 🚪 │  clic  │ ← (B) bob_2    👥 │
│ [Salons][Contacts]│ ─────► │   ─ Aujourd'hui ─ │
│ (B) bob_2         │        │ ┌─────────┐       │
│ (É) # Équipe      │ ◄───── │ │ Salut ! │       │
│                   │   ←    │ └─────────┘       │
│                   │        │ [📎][……][Envoyer] │
└───────────────────┘        └───────────────────┘
```

## 4. Modèle de données (Supabase / PostgreSQL)

```
auth.users ──1:1── profiles (id, username, avatar_color, last_seen)
                      │
        ┌─────────────┼───────────────────────────┐
        │             │                           │
    contacts      room_members                messages ──1:n── reactions
 (user_id,       (room_id, user_id,        (id, room_id,      (id, message_id,
  contact_id)     last_delivered_at,        user_id, content,   room_id, user_id,
                  last_read_at)             image_url,          emoji)
                      │                     created_at)
                    rooms (id, name, is_direct, direct_key, last_message_at)
```

- **Envoyé / reçu / lu** : un message est *reçu* quand `last_delivered_at` de chaque autre membre
  est postérieur à sa date, et *lu* quand `last_read_at` l'est.
- **Non-lus** : messages des autres postérieurs à mon `last_read_at` (calculés par `get_my_rooms()`).
- **Conversation privée** : `direct_key = "<uuid min>:<uuid max>"` (unique) garantit un seul salon par paire.

## 5. Choix techniques

| Besoin | Solution | Raison |
|---|---|---|
| Temps réel des messages | Realtime `postgres_changes` | Respecte la sécurité RLS, aucun serveur à écrire |
| « En train d'écrire » | Realtime Broadcast | Éphémère, inutile de l'enregistrer en base |
| En ligne / hors ligne | Realtime Presence | Détecte automatiquement la fermeture de l'onglet |
| Liste des salons | Fonction SQL `get_my_rooms()` | Aperçu + non-lus en une seule requête |
| Communication entre modules JS | Bus d'événements (`state.js`) | Évite les dépendances circulaires |
