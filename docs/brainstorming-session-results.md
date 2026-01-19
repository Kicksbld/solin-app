# Brainstorming Session Results — Solin

**Session Date:** 2026-01-18
**Facilitator:** Business Analyst Mary (📊)
**Participant:** Killian

---

## Executive Summary

**Topic:** Valider et enrichir la vision globale de Solin — Application mobile d'aide à la lecture

**Session Goals:** Exploration large pour générer un maximum d'idées dans plusieurs directions, valider les hypothèses fondamentales, et prioriser pour un MVP de 2 semaines.

**Techniques Used:**
1. First Principles Thinking (~20 min)
2. Role Playing (~15 min)
3. SCAMPER (~25 min)
4. Resource Constraints (~10 min)

**Total Ideas Generated:** 35+

### Key Themes Identified:
- Le problème racine est la **perte de concentration** due à la dopamine instantanée des réseaux sociaux
- Solin n'est pas une app de notes — c'est un **rituel de fin de journée** qui utilise la lecture comme véhicule
- L'inversion fondamentale : **l'humain capture, l'IA travaille** (10% effort humain, 90% IA)
- Deux modes d'usage coexistent : **Mode Rituel (soir)** et **Mode Action (jour)**
- La gamification doit être **douce et non-agressive** pour rester apaisante

---

## Technique Sessions

### 1. First Principles Thinking

**Description:** Déconstruire Solin jusqu'à ses vérités fondamentales pour valider les hypothèses de base.

#### Ideas Generated:
1. Le problème racine n'est pas la lecture mais le **cerveau câblé pour la dopamine instantanée**
2. Les réseaux sociaux (TikTok, Instagram) sont conçus pour l'addiction — la lecture devient "ennuyeuse" en comparaison
3. La chaîne causale : Dopamine instantanée → Cerveau recâblé → Lecture ennuyeuse → Perte concentration → Procrastination → Mauvaise rétention
4. Solin doit offrir une **gratification immédiate** tout en gardant sa mission de lecture profonde
5. Idée du **rituel du soir** comme moment de confort personnel
6. Design **"Sunset"** — sombre, couleurs coucher de soleil, apaisant
7. **Gamification douce** avec micro-récompenses sans pression
8. Montrer visuellement le **sentiment de progrès** (pas abstrait, tangible)

#### Insights Discovered:
- La promesse d'un "meilleur futur" est trop abstraite pour gagner contre TikTok
- Solin doit gagner le **moment de décision** (les 3 secondes où Léo choisit entre TikTok et lire)
- Le rituel apaisant du soir peut être l'anti-TikTok par design

#### Notable Connections:
- Solin repositionné : pas une "app de lecture" mais un **"système de rituel du soir"**
- Le design lui-même (sunset, calme) décourage le scroll addictif

---

### 2. Role Playing — Thomas, 28 ans, Entrepreneur

**Description:** Explorer les besoins d'un utilisateur différent de Léo pour élargir la vision.

#### Ideas Generated:
1. Thomas lit en **mode "chasseur d'insights"** — lecture rapide, diagonale
2. Il cherche des **moments précis** qui valident ses décisions business
3. Besoin d'une **recherche IA ultra-rapide** (retrouver une pépite en 10 secondes)
4. Solin comme **"cerveau externe instantané"** accessible pendant une réunion

#### Insights Discovered:
- Deux modes d'usage complètement différents émergent :
  - **Léo (Mode Rituel)** : Soir, lecture lente, retenir, se sentir bien
  - **Thomas (Mode Action)** : N'importe quand, recherche rapide, retrouver, décider

#### Notable Connections:
- Les deux modes peuvent coexister dans une seule app
- **Cycle naturel** : Input le soir (lecture/capture) → Output le jour (recherche/action)

---

### 3. SCAMPER — Enrichissement Systématique

**Description:** Passer chaque lettre SCAMPER pour enrichir et différencier les fonctionnalités.

#### S — Substitute (Remplacer)
1. Remplacer le post-it/surligneur par un **pipeline automatique**
2. Trois modes de capture : **Photo + Voix + Texte**
3. Pipeline : Capture → Transcription → Résumé IA → Stockage DB → Flashcards auto → Rappels

#### C — Combine (Combiner)
1. **Evening Ritual System** : Lecture + Blocage apps + Journaling + Goal-setting
2. Journal de fin de session : "Qu'as-tu fait aujourd'hui ? Que veux-tu faire demain ? Qu'as-tu retenu ?"
3. **Analytics personnels** : Stats de concentration, évolution des sessions
4. **Social + Ego** : Leaderboard amis, compétition douce

#### A — Adapt (Adapter de Duolingo & Opal)
1. 🔥 **Streaks** — jours de lecture consécutifs
2. 🧊 **Gel/Bouclier** — gagné en étant régulier, permet de sauter 1 soir
3. 💎 **Récompenses** — points/badges pour sessions complétées
4. 📱 **Notifications motivantes**
5. 👥 **Liens amis** — social, leaderboard
6. 🔒 **Blocage apps** — bloquer TikTok/Instagram pendant session
7. 🎯 **Focus mode** — mode concentration activé
8. 📅 **Sessions programmées** — objectif pages planifié
9. 🔒 **Anti-abandon** — quitter la session = perd le streak du jour

#### M — Modify (Amplifier / Réduire)
| Amplifier | Réduire |
|-----------|---------|
| Sentiment de progrès | Effort de capture |
| Présence IA comme compagnon | Distractions dans l'app |
| Feedback positif | Friction cognitive |

**Principe de design :** "Solin est puissant en arrière-plan, invisible en surface."

#### P — Put to Other Uses
1. MVP = Livres uniquement (niche first)
2. V2+ = Podcasts, articles (même logique)
3. **Onboarding intelligent** — timing personnalisé selon la vie de l'utilisateur

#### E — Eliminate (Supprimer)
1. La **page blanche** — trop de liberté = chaos
2. L'**effort manuel** d'organisation
3. L'**absence de tracking** des sessions de lecture

**Principe :** "Solin élimine la liberté paralysante."

#### R — Reverse (Inverser)
1. **Inversion fondamentale** : L'humain capture (10%), l'IA travaille (90%)
2. Avant : Humain écrit, organise, crée flashcards, planifie révisions, cherche
3. Après : Humain capture rapidement, IA fait tout le reste

**Tagline potentielle :** "Tu lis. Solin fait le reste."

---

### 4. Resource Constraints — Priorisation MVP

**Description:** Prioriser impitoyablement pour un MVP réalisable en 2 semaines.

#### Contraintes Réelles:
- ⏱️ ~2 semaines, quelques heures/jour
- 👤 Développeur solo
- 💰 Budget minimal (serveur + IA)
- 🛠️ React Native/Expo, Next.js/NestJS

#### MVP Final — 4 Fonctionnalités Core:
1. **Capture notes** — Texte + Photo + Voix (Voix = différenciateur clé, effort minimal)
2. **Résumés IA** — Par session uniquement
3. **Flashcards** — Génération basique (pas de SRS complexe)
4. **Recherche IA** — RAG sur la base de données (recherche sémantique)

---

## Idea Categorization

### Immediate Opportunities
*Ideas ready to implement now (MVP)*

1. **Capture Multi-Format (Texte + Photo + Voix)**
   - Description: Permettre à l'utilisateur de capturer ses notes rapidement via 3 méthodes
   - Why immediate: Core de l'expérience, sans ça rien n'existe
   - Resources needed: Expo Camera, Audio recording, Whisper API pour transcription

2. **Résumés IA par Session**
   - Description: Générer automatiquement un résumé de chaque session de lecture
   - Why immediate: Prouve la valeur de l'IA, différenciateur clé
   - Resources needed: GPT-4 ou Claude API

3. **Flashcards Générées Automatiquement**
   - Description: Extraire les concepts clés et générer des flashcards
   - Why immediate: Prouve la rétention, valeur tangible immédiate
   - Resources needed: LLM API, interface simple de révision

4. **Recherche RAG**
   - Description: Recherche sémantique augmentée sur toutes les notes
   - Why immediate: Cas d'usage "Thomas" — retrouver en 2 secondes
   - Resources needed: Vector DB (Pinecone/Supabase pgvector), Embeddings API

### Future Innovations (V2)
*Ideas requiring development after MVP*

1. **Gamification Complète (Streaks + Gel + Badges)**
   - Description: Système de motivation style Duolingo
   - Development needed: Logique de streaks, système de récompenses, UI engageante
   - Timeline: V2 (semaines 3-4)

2. **Design "Sunset" Apaisant**
   - Description: Interface sombre, couleurs coucher de soleil, ambiance calme
   - Development needed: Design system complet, animations douces
   - Timeline: V2 (semaines 3-4)

3. **Journal de Fin de Session**
   - Description: Réflexion guidée après chaque session
   - Development needed: Interface de journaling, prompts IA
   - Timeline: V2

4. **Analytics Personnels**
   - Description: Visualisation de progression, stats de concentration
   - Development needed: Tracking, graphiques, insights
   - Timeline: V2-V3

### Moonshots (V3+)
*Ambitious, transformative concepts*

1. **Blocage Apps Intégré (Style Opal)**
   - Description: Bloquer TikTok/Instagram pendant les sessions de lecture
   - Transformative potential: Solin devient le gardien de l'attention, pas juste une app de notes
   - Challenges to overcome: Permissions OS, complexité technique sur iOS/Android

2. **Social & Leaderboard**
   - Description: Compétition douce entre amis, partage de progrès
   - Transformative potential: Effet réseau, viralité, motivation sociale
   - Challenges to overcome: Features sociales complexes, modération

3. **Extension Podcasts & Articles**
   - Description: Même expérience pour d'autres contenus de développement personnel
   - Transformative potential: Plateforme complète de "knowledge capture"
   - Challenges to overcome: Intégrations API, transcription audio longue

### Insights & Learnings
*Key realizations from the session*

- **Problème racine identifié** : Ce n'est pas la lecture le problème, c'est le cerveau câblé pour la dopamine instantanée
- **Repositionnement stratégique** : Solin n'est pas une app de notes mais un rituel de fin de journée
- **Deux personas, un produit** : Mode Rituel (Léo) + Mode Action (Thomas) peuvent coexister
- **Inversion de l'effort** : 10% humain / 90% IA — "Tu lis, Solin fait le reste"
- **Gamification intelligente** : Douce et non-agressive pour rester cohérent avec l'ambiance apaisante
- **MVP focalisé** : 4 features suffisent pour valider la proposition de valeur

---

## Action Planning

### Top 3 Priority Ideas

#### #1 Priority: Capture Multi-Format avec Transcription IA
- **Rationale:** C'est l'entrée du système — sans capture, rien n'existe. La voix est le différenciateur clé (effort minimal).
- **Next steps:**
  1. Setup Expo avec permissions camera/audio
  2. Intégrer Whisper API pour transcription voix
  3. Créer UI de capture simple et rapide
- **Resources needed:** Expo SDK, Whisper API (OpenAI), stockage cloud
- **Timeline:** Jours 1-5

#### #2 Priority: Pipeline IA (Résumés + Flashcards)
- **Rationale:** C'est la "magie" — ce qui différencie Solin d'une simple app de notes
- **Next steps:**
  1. Créer prompts pour génération résumés
  2. Créer prompts pour extraction flashcards
  3. Intégrer LLM API (GPT-4/Claude)
  4. Stocker résultats en DB
- **Resources needed:** LLM API, base de données (Supabase?)
- **Timeline:** Jours 4-9

#### #3 Priority: Recherche RAG
- **Rationale:** Valide le cas d'usage "Thomas" — accès instantané aux connaissances
- **Next steps:**
  1. Setup vector database
  2. Générer embeddings pour chaque note
  3. Implémenter recherche sémantique
  4. UI de recherche simple
- **Resources needed:** Pinecone ou Supabase pgvector, Embeddings API
- **Timeline:** Jours 8-12

---

## Reflection & Follow-up

### What Worked Well
- First Principles a révélé le vrai problème (dopamine, pas la lecture)
- Role Playing a découvert un second persona crucial (Thomas)
- SCAMPER a systématiquement enrichi les features
- Resource Constraints a forcé une priorisation claire

### Areas for Further Exploration
- **Monétisation** : Freemium ? Abonnement ? One-time purchase ?
- **Acquisition utilisateurs** : Comment atteindre les "Léo" ?
- **Rétention** : Comment s'assurer qu'ils reviennent chaque soir ?
- **Différenciation** : Positionnement vs Readwise, Notion, etc.

### Recommended Follow-up Techniques
- **Competitor Analysis** : Analyser Readwise, Notion, Kindle notes, Blinkist
- **User Interviews** : Parler à 5-10 "Léo" réels avant de coder
- **Prototypage Figma** : Visualiser le flow avant de développer

### Questions That Emerged
- Comment gérer les livres physiques vs e-books vs audiobooks ?
- Faut-il un partenariat avec des éditeurs/bibliothèques ?
- Comment la voix fonctionne dans un lieu public (café, transport) ?
- Quel pricing serait acceptable pour Léo (étudiant) vs Thomas (entrepreneur) ?

### Next Session Planning
- **Suggested topics:** Competitor Analysis + Market Research
- **Recommended timeframe:** Avant de commencer le développement
- **Preparation needed:** Liste des concurrents directs et indirects

---

## Architecture Technique MVP

```
┌─────────────────────────────────────────┐
│            MOBILE (Expo/RN)             │
│  • Capture texte/photo/voix             │
│  • Affichage résumés & flashcards       │
│  • Interface recherche                  │
│  • UI minimale, apaisante               │
└─────────────────────────────────────────┘
                    ↓ API
┌─────────────────────────────────────────┐
│         BACKEND (Next.js/NestJS)        │
│  • Transcription voix (Whisper)         │
│  • Génération résumés (GPT/Claude)      │
│  • Génération flashcards (GPT/Claude)   │
│  • RAG search engine                    │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│       DATABASE (Supabase/PostgreSQL)    │
│  • Notes (texte, transcriptions)        │
│  • Résumés par session                  │
│  • Flashcards                           │
│  • Embeddings pour RAG (pgvector)       │
└─────────────────────────────────────────┘
```

---

## Roadmap Suggérée

| Phase | Durée | Focus |
|-------|-------|-------|
| **MVP** | Semaines 1-2 | Capture + Résumés IA + Flashcards + Recherche RAG |
| **V2** | Semaines 3-4 | Gamification (Streaks, Gel) + Design Sunset + Journal |
| **V3** | Mois 2 | Analytics + Social/Leaderboard |
| **V4** | Mois 3+ | Blocage apps + Podcasts + Expansion |

---

*Session facilitated using the BMAD-METHOD brainstorming framework*

**Document generated:** 2026-01-18
**Facilitator:** Mary, Business Analyst 📊
