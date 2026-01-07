# Rapport d'Audit Technique - Application TaskWatch

## Table des Matieres

1. [Resume Executif](#1-resume-executif)
2. [Phase 1 - Identification des Flux](#2-phase-1---identification-des-flux)
3. [Phase 2 - Instrumentation et Metriques](#3-phase-2---instrumentation-et-metriques)
4. [Phase 3 - Analyse et Diagnostic](#4-phase-3---analyse-et-diagnostic)
5. [Phase 4 - Optimisations Recommandees](#5-phase-4---optimisations-recommandees)
6. [Resultats Avant/Apres](#6-resultats-avantapres)
7. [Annexes](#7-annexes)

---

## 1. Resume Executif

### Contexte

L'application **TaskWatch** est un gestionnaire de taches permettant aux utilisateurs de suivre leurs taches et le temps passe. L'audit revele des problemes de performance critiques avec un **score Lighthouse de 56/100** et un temps de chargement de **~3 secondes**.

### Metriques Cles Actuelles (Lighthouse)

| Metrique                       | Valeur      | Seuil Acceptable | Statut   |
| ------------------------------ | ----------- | ---------------- | -------- |
| Performance                    | **56**      | 90+              | CRITIQUE |
| First Contentful Paint (FCP)   | **0.4s**    | < 1.8s           | OK       |
| Largest Contentful Paint (LCP) | **2.5s**    | < 2.5s           | LIMITE   |
| Total Blocking Time (TBT)      | **3,900ms** | < 200ms          | CRITIQUE |
| Cumulative Layout Shift (CLS)  | **0.002**   | < 0.1            | OK       |
| Speed Index                    | **1.1s**    | < 3.4s           | OK       |

### Problemes Majeurs Identifies

1. **Temps de blocage excessif** : 3.9 secondes sur le thread principal
2. **JavaScript non optimise** : 3.5s d'execution, 399 KiB non utilises
3. **Requetes base de donnees inefficaces** : 5 requetes au lieu de 1-2
4. **Index de base de donnees desactives** : Scans complets sur 8000+ enregistrements
5. **Calculs inutiles cote frontend** : 10 millions d'iterations bloquantes

---

## 2. Phase 1 - Identification des Flux

### 2.1 Diagrammes de Flux

L'application suit une architecture **3-tiers classique**. Les diagrammes ci-dessous illustrent l'architecture macro ainsi que les flux detailles pour les pages `/tasks` et `/dashboard`.

![Diagrammes de flux applicatifs](screenshots/Flux.png)

### 2.2 Analyse des Flux

#### Flux 1 : Affichage des Taches (`/tasks`)

Le flux passe par les couches suivantes :

- **Frontend** (App.vue) → requete HTTP vers `/tasks`
- **Backend** (TaskService) → appel au repository
- **Repository** → execution de `SELECT * FROM tasks WHERE 1=1`
- **BDD** → retour des donnees

**Probleme identifie:** La requete `SELECT * FROM tasks WHERE 1=1` retourne TOUTES les taches (8000+) sans pagination ni limitation.

#### Flux 2 : Dashboard (`/dashboard`)

Le flux du dashboard effectue **5 requetes sequentielles** :

1. `countByStatus("todo")`
2. `countByStatus("in_progress")`
3. `countByStatus("done")`
4. `getTotalTimeLogged()`
5. `SELECT * ... LIMIT 5` (taches recentes)

**Probleme identifie:** 5 requetes sequentielles au lieu d'une seule requete agregee.

### 2.3 Cartographie des Fichiers Cles

| Couche   | Fichier                                      | Responsabilite             |
| -------- | -------------------------------------------- | -------------------------- |
| Frontend | `frontend/src/views/TaskListView.vue`        | Affichage liste des taches |
| Frontend | `frontend/src/views/DashboardView.vue`       | Affichage tableau de bord  |
| Frontend | `frontend/src/api.ts`                        | Client HTTP Axios          |
| Backend  | `backend/src/controllers/TaskController.ts`  | Routes API taches          |
| Backend  | `backend/src/services/TaskService.ts`        | Logique metier taches      |
| Backend  | `backend/src/services/DashboardService.ts`   | Logique metier dashboard   |
| Backend  | `backend/src/repositories/TaskRepository.ts` | Acces donnees              |
| Database | `database/init.sql`                          | Schema et seed             |

---

## 3. Phase 2 - Instrumentation et Metriques

### 3.1 Metriques Lighthouse Detaillees

#### Screenshot Performance Panel

![Performance Lighthouse](screenshots/lighthouse.png)

#### Metriques Core Web Vitals

| Metrique                           | Valeur Mesuree | Objectif | Ecart          |
| ---------------------------------- | -------------- | -------- | -------------- |
| **FCP** (First Contentful Paint)   | 0.4s           | < 1.8s   | +1.4s de marge |
| **LCP** (Largest Contentful Paint) | 2.5s           | < 2.5s   | A la limite    |
| **TBT** (Total Blocking Time)      | 3,900ms        | < 200ms  | **+3,700ms**   |
| **CLS** (Cumulative Layout Shift)  | 0.002          | < 0.1    | OK             |
| **Speed Index**                    | 1.1s           | < 3.4s   | +2.3s de marge |

### 3.2 Analyse du Thread Principal (DevTools)

![DevTools Performance](screenshots/lighthouse.png)

**Decomposition du temps main-thread (5.28s total):**

| Categorie     | Temps   | Pourcentage | Details               |
| ------------- | ------- | ----------- | --------------------- |
| **Scripting** | 3,981ms | 75.4%       | JavaScript execution  |
| **Rendering** | 1,137ms | 21.5%       | Layout et paint       |
| **System**    | 216ms   | 4.1%        | Operations systeme    |
| **Painting**  | 11ms    | 0.2%        | Rendu pixels          |
| **Loading**   | 9ms     | 0.2%        | Chargement ressources |
| **Total**     | 5,277ms | 100%        | -                     |

### 3.3 Problemes Identifies par Lighthouse

#### Diagnostics Critiques

| Probleme                         | Impact  | Economies Potentielles  |
| -------------------------------- | ------- | ----------------------- |
| Minimize main-thread work        | 5.7s    | Reduction significative |
| Reduce JavaScript execution time | 3.5s    | ~70% du temps           |
| Reduce unused JavaScript         | 399 KiB | Taille bundle           |
| Minify JavaScript                | 202 KiB | Transfert reseau        |
| Use efficient cache lifetimes    | 143 KiB | Requetes repetees       |

#### Long Tasks Detectees

**6 long tasks identifiees** depassant 50ms, bloquant l'interactivite utilisateur.

### 3.4 Analyse Reseau (Extensions)

| Extension                     | Temps   | Taille  | Impact               |
| ----------------------------- | ------- | ------- | -------------------- |
| Extension indeterminee        | 3,501ms | 0.04 kB | Main thread: 2,051ms |
| Constructeur de mots de passe | 0ms     | 0.02 kB | Main thread: 1,170ms |
| localhost (3rd party)         | -       | 543 kB  | Main thread: 1,511ms |
| Coupon Alt Extension          | -       | 0 kB    | Main thread: 31ms    |
| Video-Downloader Extension    | -       | 0 kB    | Main thread: 17ms    |

### 3.5 Dashboard Grafana - Metriques Base de Donnees (Avant Optimisation)

![Dashboard Grafana - Etat avant optimisation](screenshots/grafana-avant-optimisation.png)

#### Interpretation des donnees

Le dashboard Grafana revele les problemes de performance suivants :

**1. Volume de donnees sans pagination : 8 000 taches**

- Chaque appel a l'endpoint `/tasks` retourne **8 000 enregistrements**
- Sans pagination, cela represente un transfert de **2-5 MB** de donnees JSON par requete
- Impact direct sur le temps de chargement et la consommation memoire du navigateur

**2. Percentiles de temps logue (P95/P99)**

| Percentile | Valeur   | Interpretation                                    |
| ---------- | -------- | ------------------------------------------------- |
| **P50**    | 14.3 s   | La moitie des taches ont plus de 14s de temps logue |
| **P90**    | 26.0 s   | 90% des taches sont sous 26 secondes              |
| **P95**    | 27.4 s   | 95% des taches sont sous 27.4 secondes            |
| **P99**    | 28.5 s   | 99% des taches sont sous 28.5 secondes            |
| **Max**    | 28.8 s   | Temps maximum enregistre                          |

> **Analyse :** L'ecart faible entre P90 (26s) et P99 (28.5s) indique une distribution relativement homogene du temps logue. Cependant, ces valeurs representent le temps passe sur les taches, pas les temps de reponse API.

**3. P95/P99 par statut de tache**

| Statut        | P95     | P99     | Observation                    |
| ------------- | ------- | ------- | ------------------------------ |
| **done**      | 27.3 s  | 28.5 s  | Taches terminees bien trackees |
| **in_progress** | 27.4 s | 28.6 s | Temps similaire aux terminees |
| **todo**      | 27.5 s  | 28.4 s  | Meme pattern sur les 3 statuts |

> **Analyse :** Les percentiles sont quasi identiques entre les statuts, ce qui suggere que le seed de donnees a genere des valeurs `time_logged` uniformement distribuees sur les 8 000 taches.

**4. Impact sur les performances**

Ces metriques confirment les problemes identifies :

- **Full table scan** : Chaque requete COUNT scanne les 8 000 lignes (pas d'index sur `status`)
- **5 requetes sequentielles** : Le dashboard effectue 5 COUNT/SUM separees au lieu d'une requete agregee
- **Transfert massif** : 8 000 taches × ~500 octets = ~4 MB par chargement de page

---

## 4. Phase 3 - Analyse et Diagnostic

### 4.1 Causes Racines Identifiees

#### CRITIQUE : Index Base de Donnees Desactives

**Fichier:** `database/init.sql` (lignes 24-27)

```sql
-- CREATE INDEX idx_tasks_user_id ON tasks(user_id);
-- CREATE INDEX idx_tasks_status ON tasks(status);
-- CREATE INDEX idx_tasks_name ON tasks(name);
-- CREATE INDEX idx_tasks_created_at ON tasks(created_at);
```

**Impact:** Avec 8000+ taches, chaque requete effectue un **full table scan** au lieu d'utiliser un index.

**Estimation EXPLAIN ANALYZE:**

- Sans index: ~100-500ms par requete COUNT
- Avec index: ~1-5ms par requete COUNT
- **Gain potentiel: 95-99%**

#### CRITIQUE : Requetes N+1 dans DashboardService

**Fichier:** `backend/src/services/DashboardService.ts` (lignes 5-13)

```typescript
async getSummary() {
    const todoCount = await taskRepository.countByStatus("todo");
    const inProgressCount = await taskRepository.countByStatus("in_progress");
    const doneCount = await taskRepository.countByStatus("done");
    const totalTimeLogged = await taskRepository.getTotalTimeLogged();
    // ... requete 5 pour recentTasks
}
```

**Impact:** 5 allers-retours base de donnees sequentiels.

**Solution optimale (1 requete):**

```sql
SELECT
  COUNT(*) FILTER (WHERE status = 'todo') as todo_count,
  COUNT(*) FILTER (WHERE status = 'in_progress') as in_progress_count,
  COUNT(*) FILTER (WHERE status = 'done') as done_count,
  COALESCE(SUM(time_logged), 0) as total_time_logged
FROM tasks;
```

#### CRITIQUE : Calcul Bloquant Frontend

**Fichier:** `frontend/src/views/TaskListView.vue` (lignes 71-82)

```typescript
const heavyComputation = () => {
  let result = 0;
  // Simulation de calcul intensif - 10 MILLIONS d'iterations!
  for (let i = 0; i < 10000000; i++) {
    result += Math.sqrt(i) * Math.random();
  }
};

onMounted(() => {
  heavyComputation(); // Execute a chaque navigation!
  loadTasks();
});
```

**Impact:** Bloque le thread principal pendant 50-200ms a chaque visite de la page.

#### HAUTE : Tri Redondant des Donnees

**Fichier:** `frontend/src/views/TaskListView.vue` (lignes 97-103)

```typescript
tasks.value.forEach(task => {
  const _ = JSON.parse(JSON.stringify(task)) // Clone inutile!
})
tasks.value.sort((a, b) => a.id - b.id)           // Tri 1
tasks.value.reverse()                              // Inverse Tri 1
tasks.value.sort((a, b) => /* par date */)        // Tri 2 (le seul utile)
```

**Impact:** 3 operations de tri sur 8000 elements au lieu d'une seule, plus des clones JSON inutiles.

#### HAUTE : Deep Watcher Inefficace

**Fichier:** `frontend/src/views/DashboardView.vue` (lignes 78-82)

```typescript
watch(
  summary,
  () => {
    // Recalcul inutile a chaque changement
    const _ = JSON.parse(JSON.stringify(summary.value));
  },
  { deep: true }
);
```

**Impact:** Serialisation/deserialisation JSON a chaque mise a jour du dashboard.

#### HAUTE : Absence de Pagination

**Fichier:** `backend/src/repositories/TaskRepository.ts`

```typescript
async findAll(filters?: TaskFilters): Promise<Task[]> {
  let query = "SELECT * FROM tasks WHERE 1=1";
  // Pas de LIMIT!
  return result.rows;  // Retourne les 8000+ enregistrements
}
```

**Impact:** Transfert de 2-5 MB de donnees JSON pour chaque chargement de page.

### 4.2 Matrice de Priorisation (Impact vs Effort)

```
                    IMPACT ELEVE
                         │
    ┌────────────────────┼────────────────────┐
    │                    │                    │
    │   QUICK WINS       │   PROJETS MAJEURS  │
    │                    │                    │
    │ • Index DB (1)     │ • Pagination (5)   │
    │ • Suppr. heavy     │ • Caching (6)      │
    │   computation (3)  │                    │
    │ • Requete agregee  │                    │
    │   dashboard (2)    │                    │
    │                    │                    │
EFFORT──────────────────┼────────────────────── EFFORT
FAIBLE                  │                    ELEVE
    │                    │                    │
    │   GAINS FACILES    │   A EVITER         │
    │                    │                    │
    │ • Suppr. tri       │ • Refonte complete │
    │   redondant (4)    │   architecture     │
    │ • Suppr. deep      │                    │
    │   watcher (7)      │                    │
    │                    │                    │
    └────────────────────┼────────────────────┘
                         │
                    IMPACT FAIBLE
```

### 4.3 Analyse des Problemes d'Accessibilite

Le rapport Lighthouse identifie de nombreux problemes d'accessibilite (**score non affiche**):

| Categorie            | Problemes                                              |
| -------------------- | ------------------------------------------------------ |
| ARIA                 | Attributs manquants, roles incorrects, IDs non uniques |
| Labels               | Boutons sans noms accessibles, images sans alt         |
| Navigation           | Pas de skip links, ordre des titres incorrect          |
| Contraste            | Ratio de couleurs insuffisant                          |
| Internationalisation | Attribut `lang` manquant sur `<html>`                  |

### 4.4 Analyse des Best Practices

| Probleme                             | Severite |
| ------------------------------------ | -------- |
| Erreurs console navigateur           | HAUTE    |
| Champs de saisie sans paste autorise | MOYENNE  |
| CSP non configure (XSS)              | HAUTE    |
| HSTS non configure                   | MOYENNE  |
| robots.txt invalide (14 erreurs)     | MOYENNE  |

---

## 5. Phase 4 - Optimisations Recommandees

### 5.1 Optimisations Priorite CRITIQUE

#### 1. Activer les Index de Base de Donnees

**Fichier:** `database/init.sql`

**Avant:**

```sql
-- CREATE INDEX idx_tasks_user_id ON tasks(user_id);
-- CREATE INDEX idx_tasks_status ON tasks(status);
-- CREATE INDEX idx_tasks_name ON tasks(name);
-- CREATE INDEX idx_tasks_created_at ON tasks(created_at);
```

**Apres:**

```sql
CREATE INDEX idx_tasks_user_id ON tasks(user_id);
CREATE INDEX idx_tasks_status ON tasks(status);
CREATE INDEX idx_tasks_name ON tasks(name);
CREATE INDEX idx_tasks_created_at ON tasks(created_at);
```

**Gain estime:** Requetes 10-100x plus rapides

---

#### 2. Consolider les Requetes Dashboard

**Fichier:** `backend/src/services/DashboardService.ts`

**Avant (5 requetes):**

```typescript
async getSummary() {
    const todoCount = await taskRepository.countByStatus("todo");
    const inProgressCount = await taskRepository.countByStatus("in_progress");
    const doneCount = await taskRepository.countByStatus("done");
    const totalTimeLogged = await taskRepository.getTotalTimeLogged();
    const recentTasksResult = await pool.query(
      "SELECT * FROM tasks ORDER BY created_at DESC LIMIT 5"
    );
}
```

**Apres (2 requetes):**

```typescript
async getSummary() {
    // Requete 1: Toutes les aggregations en une fois
    const statsResult = await pool.query(`
      SELECT
        COUNT(*) FILTER (WHERE status = 'todo') as todo_count,
        COUNT(*) FILTER (WHERE status = 'in_progress') as in_progress_count,
        COUNT(*) FILTER (WHERE status = 'done') as done_count,
        COALESCE(SUM(time_logged), 0) as total_time_logged
      FROM tasks
    `);

    // Requete 2: Taches recentes
    const recentTasksResult = await pool.query(
      "SELECT id, name, status, created_at FROM tasks ORDER BY created_at DESC LIMIT 5"
    );

    const stats = statsResult.rows[0];
    return {
      todoCount: parseInt(stats.todo_count),
      inProgressCount: parseInt(stats.in_progress_count),
      doneCount: parseInt(stats.done_count),
      totalTimeLogged: parseInt(stats.total_time_logged),
      recentTasks: recentTasksResult.rows
    };
}
```

**Gain estime:** 60-80% reduction du temps de reponse API

---

#### 3. Supprimer le Calcul Bloquant

**Fichier:** `frontend/src/views/TaskListView.vue`

**Avant:**

```typescript
const heavyComputation = () => {
  const start = performance.now();
  let result = 0;
  for (let i = 0; i < 10000000; i++) {
    result += Math.sqrt(i) * Math.random();
  }
  const end = performance.now();
  console.log(`Heavy computation took ${end - start}ms, result: ${result}`);
};

onMounted(() => {
  heavyComputation();
  loadTasks();
});
```

**Apres:**

```typescript
// Suppression complete du heavyComputation

onMounted(() => {
  loadTasks();
});
```

**Gain estime:** 50-200ms par navigation

---

### 5.2 Optimisations Priorite HAUTE

#### 4. Supprimer le Tri Redondant

**Fichier:** `frontend/src/views/TaskListView.vue`

**Avant:**

```typescript
const loadTasks = async () => {
  // ...
  tasks.value = response.data;

  tasks.value.forEach((task) => {
    const _ = JSON.parse(JSON.stringify(task));
  });
  tasks.value.sort((a, b) => a.id - b.id);
  tasks.value.reverse();
  tasks.value.sort(
    (a, b) =>
      new Date(b.created_at).getTime() - new Date(a.created_at).getTime()
  );
};
```

**Apres:**

```typescript
const loadTasks = async () => {
  // ...
  tasks.value = response.data;
  // Les donnees sont deja triees par le backend (ORDER BY created_at DESC)
};
```

**Gain estime:** 20-50ms par chargement + moins de pression memoire

---

#### 5. Implementer la Pagination

**Fichier:** `backend/src/repositories/TaskRepository.ts`

**Avant:**

```typescript
async findAll(filters?: TaskFilters): Promise<Task[]> {
  let query = "SELECT * FROM tasks WHERE 1=1";
  // ...
  query += " ORDER BY created_at DESC";
  const result = await pool.query(query, params);
  return result.rows;
}
```

**Apres:**

```typescript
async findAll(filters?: TaskFilters & { page?: number; limit?: number }): Promise<{
  tasks: Task[];
  total: number;
  page: number;
  totalPages: number;
}> {
  const page = filters?.page || 1;
  const limit = filters?.limit || 20;
  const offset = (page - 1) * limit;

  // Compter le total
  let countQuery = "SELECT COUNT(*) FROM tasks WHERE 1=1";
  // ... filtres

  // Recuperer la page
  let query = "SELECT id, name, status, created_at, updated_at FROM tasks WHERE 1=1";
  // ... filtres
  query += ` ORDER BY created_at DESC LIMIT ${limit} OFFSET ${offset}`;

  const [countResult, dataResult] = await Promise.all([
    pool.query(countQuery, countParams),
    pool.query(query, params)
  ]);

  const total = parseInt(countResult.rows[0].count);

  return {
    tasks: dataResult.rows,
    total,
    page,
    totalPages: Math.ceil(total / limit)
  };
}
```

**Gain estime:** Transfert de 2-5 MB -> 50-100 KB (reduction 95%+)

---

#### 6. Supprimer le Deep Watcher Inutile

**Fichier:** `frontend/src/views/DashboardView.vue`

**Avant:**

```typescript
watch(
  summary,
  () => {
    // Recalcul inutile a chaque changement
    const _ = JSON.parse(JSON.stringify(summary.value));
  },
  { deep: true }
);
```

**Apres:**

```typescript
// Suppression complete - le watcher n'a aucune utilite
```

**Gain estime:** Moins de pression CPU et memoire a chaque mise a jour

---

### 5.3 Optimisations Priorite MOYENNE

#### 7. Utiliser SELECT Specifique au lieu de SELECT \*

**Fichier:** `backend/src/repositories/TaskRepository.ts`

**Avant:**

```typescript
const result = await pool.query("SELECT * FROM tasks WHERE id = $1", [id]);
```

**Apres:**

```typescript
const result = await pool.query(
  "SELECT id, name, description, status, user_id, time_logged, timer_started_at, created_at, updated_at FROM tasks WHERE id = $1",
  [id]
);
```

---

#### 8. Supprimer le Delai Artificiel d'Authentification

**Fichier:** `backend/src/services/AuthService.ts`

**Avant:**

```typescript
async login(email: string, password: string) {
  await new Promise((resolve) => setTimeout(resolve, 1500));  // 1.5s!
  // ...
}
```

**Apres:**

```typescript
async login(email: string, password: string) {
  // Delai supprime - authentification immediate
  // ...
}
```

**Gain estime:** 1.5s par connexion

---

#### 9. Configurer le Mode Production Docker

**Fichier:** `docker-compose.yml`

**Avant:**

```yaml
backend:
  command: npm run dev
```

**Apres:**

```yaml
backend:
  command: npm run start
  # Ou mieux, avec un build prealable:
  # command: node dist/index.js
```

---

## 6. Resultats Avant/Apres

### 6.1 Metriques Attendues Apres Optimisation

| Metrique                    | Avant   | Apres (estime) | Gain       |
| --------------------------- | ------- | -------------- | ---------- |
| **Performance Score**       | 56      | 85-95          | +30-40 pts |
| **LCP**                     | 2.5s    | < 1.5s         | -40%       |
| **TBT**                     | 3,900ms | < 300ms        | -92%       |
| **Temps Dashboard API**     | ~500ms  | < 50ms         | -90%       |
| **Taille transfert /tasks** | 2-5 MB  | 50-100 KB      | -95%       |
| **Temps login**             | 1.5s+   | < 100ms        | -93%       |

### 6.2 Tableau Recapitulatif des Optimisations

| #   | Optimisation                  | Priorite | Impact     | Effort      |
| --- | ----------------------------- | -------- | ---------- | ----------- |
| 1   | Activer index DB              | CRITIQUE | TRES ELEVE | FAIBLE      |
| 2   | Consolider requetes dashboard | CRITIQUE | ELEVE      | MOYEN       |
| 3   | Supprimer heavyComputation    | CRITIQUE | ELEVE      | TRES FAIBLE |
| 4   | Supprimer tri redondant       | HAUTE    | MOYEN      | TRES FAIBLE |
| 5   | Implementer pagination        | HAUTE    | TRES ELEVE | MOYEN       |
| 6   | Supprimer deep watcher        | HAUTE    | FAIBLE     | TRES FAIBLE |
| 7   | SELECT specifique             | MOYENNE  | FAIBLE     | FAIBLE      |
| 8   | Supprimer delai auth          | MOYENNE  | MOYEN      | TRES FAIBLE |
| 9   | Mode production Docker        | MOYENNE  | MOYEN      | FAIBLE      |

### 6.3 Plan d'Implementation Recommande

**Sprint 1 - Quick Wins (Gains immediats):**

- [ ] Optimisation 1: Activer les index
- [ ] Optimisation 3: Supprimer heavyComputation
- [ ] Optimisation 4: Supprimer tri redondant
- [ ] Optimisation 6: Supprimer deep watcher
- [ ] Optimisation 8: Supprimer delai auth

**Sprint 2 - Optimisations Backend:**

- [ ] Optimisation 2: Consolider requetes dashboard
- [ ] Optimisation 7: SELECT specifique
- [ ] Optimisation 9: Mode production Docker

**Sprint 3 - Pagination:**

- [ ] Optimisation 5: Implementer pagination complete (API + Frontend)

---

## 7. Annexes

### 7.1 Schemas d'Architecture

Les diagrammes de flux sont integres dans la section 2.1 du rapport (voir [Diagrammes de Flux](#21-diagrammes-de-flux)).

### 7.2 Captures d'Ecran Lighthouse

- **Performance Panel:** `screenshots/lighthouse.png`
- **Rapport complet:** `screenshots/Audit-technique.pdf`

### 7.3 Commandes EXPLAIN ANALYZE Recommandees

```sql
-- Analyser la requete de comptage avant index
EXPLAIN ANALYZE SELECT COUNT(*) FROM tasks WHERE status = 'todo';

-- Apres creation des index, re-executer pour comparer
CREATE INDEX idx_tasks_status ON tasks(status);
EXPLAIN ANALYZE SELECT COUNT(*) FROM tasks WHERE status = 'todo';

-- Analyser la requete agregee optimisee
EXPLAIN ANALYZE
SELECT
  COUNT(*) FILTER (WHERE status = 'todo') as todo_count,
  COUNT(*) FILTER (WHERE status = 'in_progress') as in_progress_count,
  COUNT(*) FILTER (WHERE status = 'done') as done_count,
  COALESCE(SUM(time_logged), 0) as total_time_logged
FROM tasks;
```
