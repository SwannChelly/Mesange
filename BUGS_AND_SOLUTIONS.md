# Bugs et Solutions - Projet Mésange

Ce document répertorie les bugs et problèmes identifiés dans le projet Mésange, ainsi que les solutions proposées pour les corriger.

---

## Table des matières

1. [Extension de fichiers incorrecte](#1-extension-de-fichiers-incorrecte)
2. [Répertoires requis manquants](#2-répertoires-requis-manquants)
3. [Incohérence de casse dans les chemins](#3-incohérence-de-casse-dans-les-chemins)
4. [Définition dupliquée de variable](#4-définition-dupliquée-de-variable)
5. [URLs externes inaccessibles](#5-urls-externes-inaccessibles)
6. [Bloc de code mal commenté](#6-bloc-de-code-mal-commenté)

---

## 1. Extension de fichiers incorrecte

### Priorité : **CRITIQUE**

### Description du bug

Les fichiers du projet sont stockés avec l'extension `.txt`, mais le script d'exécution `RunMes.txt` référence des fichiers avec les extensions `.inp` et `.src`.

**Fichiers concernés :**
- `/code/RunMes.txt` (lignes 6-27)
- Tous les fichiers dans `/code/` et `/outils/`

**Exemple du problème :**
```troll
// Dans RunMes.txt, le code attend :
INPUT ./code/Mes1a.inp;
INPUT ./code/Mes2a.inp;

// Mais les fichiers actuels sont :
Mes1a.txt
Mes2a.txt
```

### Impact

Le code ne pourra pas s'exécuter car les fichiers référencés n'existent pas avec les bonnes extensions.

### Solution

Renommer les fichiers selon leur fonction :

**Pour les fichiers du dossier `/code/` :**
```bash
cd /code
for file in *.txt; do
    mv "$file" "${file%.txt}.inp"
done
```

**Pour les fichiers du dossier `/outils/` :**
```bash
cd /outils
for file in *.txt; do
    mv "$file" "${file%.txt}.src"
done
```

**Liste complète des renommages :**

| Fichier actuel | Nouveau nom |
|----------------|-------------|
| `code/Mes1a.txt` | `code/Mes1a.inp` |
| `code/Mes1b.txt` | `code/Mes1b.inp` |
| `code/Mes1c.txt` | `code/Mes1c.inp` |
| `code/Mes1d.txt` | `code/Mes1d.inp` |
| `code/Mes2a.txt` | `code/Mes2a.inp` |
| `code/Mes2b.txt` | `code/Mes2b.inp` |
| `code/Mes3a.txt` | `code/Mes3a.inp` |
| `code/Mes3b.txt` | `code/Mes3b.inp` |
| `code/Mes4.txt` | `code/Mes4.inp` |
| `code/Mes5.txt` | `code/Mes5.inp` |
| `code/Resultvar2L.txt` | `code/Resultvar2L.inp` |
| `code/RunMes.txt` | `code/RunMes.inp` |
| `outils/check2.txt` | `outils/check2.src` |
| `outils/extrapsd.txt` | `outils/extrapsd.src` |
| `outils/pxbasevolch.txt` | `outils/pxbasevolch.src` |
| `outils/pxbasevolvo.txt` | `outils/pxbasevolvo.src` |

---

## 2. Répertoires requis manquants

### Priorité : **CRITIQUE**

### Description du bug

Le code fait référence à deux répertoires de données (`BDD/` et `CTrim/`) qui ne sont pas inclus dans le dépôt.

**Fichiers concernés :**
- Tous les fichiers de `Mes1a.txt` à `Mes5.txt`

**Exemples de références :**
```troll
// Dans Mes1a.txt et autres :
ACCESS ct id .\BDD\RD2016T1.frm
&tbl2ts file "./BDD/ipc.wk1"
&tbl2ts file "./CTrim/recalage.wk1"
```

### Impact

Le code ne peut pas fonctionner sans les données externes. Aucun fichier de données n'est fourni.

### Solution

1. **Créer la structure de répertoires requise :**
```bash
mkdir -p BDD
mkdir -p CTrim
```

2. **Documenter les fichiers requis dans chaque répertoire :**

**Répertoire `BDD/` (Base de Données) :**
- Fichiers `.frm` (format formdata TROLL)
- Fichiers `.wk1` (format Excel/WK1)
- Données IPC, taux de change, prix du pétrole, taux d'intérêt, etc.

**Répertoire `CTrim/` (Comptes Trimestriels) :**
- Fichiers `.wk1` contenant les données trimestrielles
- Fichiers de recalage et de correction

3. **Ajouter un fichier README dans chaque répertoire documentant les fichiers attendus et leur format.**

---

## 3. Incohérence de casse dans les chemins

### Priorité : **MOYENNE**

### Description du bug

Le nom du répertoire `CTrim` est référencé avec différentes casses à travers le code, ce qui pose problème sur les systèmes sensibles à la casse (Linux/Unix).

**Fichiers et lignes concernés :**

| Fichier | Ligne | Chemin utilisé |
|---------|-------|----------------|
| `Mes1a.txt` | 25 | `./Ctrim/recalage.wk1` (t minuscule) |
| `Mes1a.txt` | 171 | `.\\CTrim\\d319vol.wk1` (T majuscule + backslash Windows) |
| `Mes1b.txt` | 149 | `./CTrim/teivolcor.wk1` (T majuscule) |
| `Mes1d.txt` | 24 | `./Ctrim/tvamargestd.wk1` (t minuscule) |

### Impact

Sur les systèmes Linux/Unix (sensibles à la casse), seule une variante du nom de répertoire fonctionnera. Les autres références échoueront.

### Solution

Standardiser tous les chemins avec la même casse. Remplacer toutes les occurrences par `./CTrim/` (avec T majuscule) :

**Dans `Mes1a.txt` ligne 25 :**
```troll
// Avant
&tbl2ts file "./Ctrim/recalage.wk1"

// Après
&tbl2ts file "./CTrim/recalage.wk1"
```

**Dans `Mes1a.txt` ligne 171 :**
```troll
// Avant (chemin Windows)
&tbl2ts file ".\\CTrim\\d319vol.wk1"

// Après (chemin Unix unifié)
&tbl2ts file "./CTrim/d319vol.wk1"
```

**Dans `Mes1d.txt` ligne 24 :**
```troll
// Avant
&tbl2ts file "./Ctrim/tvamargestd.wk1"

// Après
&tbl2ts file "./CTrim/tvamargestd.wk1"
```

---

## 4. Définition dupliquée de variable

### Priorité : **HAUTE**

### Description du bug

La variable `pcvar_wnetreel` est définie deux fois dans le même fichier avec des calculs différents.

**Fichier concerné :** `code/Resultvar2L.txt`

**Ligne 6 :**
```troll
DOSAVE pcvar_wnetreel=100*(((temp_tc_d11_q3+temp_tc_d11_nq3)/(temp_tc_emps_nq7+temp_tc_emps_q7)/temp_td_p3m_d9_ch)/((proj_tc_d11_q3+proj_tc_d11_nq3)/(proj_tc_emps_nq7+proj_tc_emps_q7)/proj_td_p3m_d9_ch)-1);
```

**Ligne 8 :**
```troll
DOSAVE pcvar_wnetreel=100*(((temp_tc_d11_q3*(1-temp_tcs_q-temp_csgcrds)+temp_tc_d11_nq3*(1-temp_tcs_nq-temp_csgcrds))/(temp_tc_emps_nq7+temp_tc_emps_q7)/temp_td_p3m_d9_ch)/((proj_tc_d11_q3*(1-proj_tcs_q-proj_csgcrds)+proj_tc_d11_nq3*(1-proj_tcs_nq-proj_csgcrds))/(proj_tc_emps_nq7+proj_tc_emps_q7)/proj_td_p3m_d9_ch)-1);
```

### Impact

- La première définition (ligne 6) est immédiatement écrasée par la seconde (ligne 8)
- Le premier calcul (salaire net réel brut) n'est jamais utilisé
- Cela peut causer des résultats incorrects si le premier calcul était intentionnel

### Solution

**Option A - Supprimer le calcul inutile :**
Si seul le calcul avec les corrections CSG/CRDS est nécessaire, supprimer la ligne 6.

**Option B - Renommer les variables :**
Si les deux calculs sont nécessaires, utiliser des noms distincts :

```troll
// Ligne 6 - Salaire net réel avant corrections fiscales
DOSAVE pcvar_wnetreel_brut=100*(((temp_tc_d11_q3+temp_tc_d11_nq3)/(temp_tc_emps_nq7+temp_tc_emps_q7)/temp_td_p3m_d9_ch)/((proj_tc_d11_q3+proj_tc_d11_nq3)/(proj_tc_emps_nq7+proj_tc_emps_q7)/proj_td_p3m_d9_ch)-1);

// Ligne 8 - Salaire net réel après corrections CSG/CRDS
DOSAVE pcvar_wnetreel=100*(((temp_tc_d11_q3*(1-temp_tcs_q-temp_csgcrds)+temp_tc_d11_nq3*(1-temp_tcs_nq-temp_csgcrds))/(temp_tc_emps_nq7+temp_tc_emps_q7)/temp_td_p3m_d9_ch)/((proj_tc_d11_q3*(1-proj_tcs_q-proj_csgcrds)+proj_tc_d11_nq3*(1-proj_tcs_nq-proj_csgcrds))/(proj_tc_emps_nq7+proj_tc_emps_q7)/proj_td_p3m_d9_ch)-1);
```

---

## 5. URLs externes inaccessibles

### Priorité : **BASSE**

### Description du bug

Les URLs des fournisseurs de logiciels mentionnées dans le README ne sont plus accessibles.

**Fichier concerné :** `README.md`

| URL | Statut |
|-----|--------|
| `https://www.intex.com/troll/home.htm` | 404 (Not Found) |
| `http://www.hendyplan.com/` | 503 (Service Unavailable) |

### Impact

Les utilisateurs ne peuvent pas accéder à la documentation externe des logiciels TROLL et Modler/TROLL.

### Solution

**Option A - Mettre à jour les URLs :**
Rechercher les nouvelles URLs des fournisseurs et les mettre à jour dans le README.

**Option B - Utiliser des archives web :**
```markdown
// Avant
Pour plus d'informations sur TROLL : https://www.intex.com/troll/home.htm

// Après
Pour plus d'informations sur TROLL : [Archive Web](https://web.archive.org/web/*/https://www.intex.com/troll/home.htm)
```

**Option C - Supprimer les liens morts :**
Remplacer les liens par une mention générique sans URL.

---

## 6. Bloc de code mal commenté

### Priorité : **BASSE**

### Description du bug

Un commentaire incomplet ou mal formé existe dans le code, suggérant une modification incomplète ou un artefact de fusion.

**Fichier concerné :** `code/Mes1b.txt`, ligne 117

```troll
DO brut3 = "td_"||INPUT||"3";        // liste valeur  */
```

Le commentaire commence par `//` mais se termine par `*/`, ce qui est incohérent (mélange de styles de commentaires C++ et C).

### Impact

Bien que cela ne cause probablement pas d'erreur d'exécution (le `*/` sera ignoré comme texte de commentaire), cela indique une modification incomplète du code.

### Solution

Nettoyer le commentaire pour utiliser un style cohérent :

```troll
// Avant
DO brut3 = "td_"||INPUT||"3";        // liste valeur  */

// Après
DO brut3 = "td_"||INPUT||"3";        // liste valeur
```

---

## Résumé des priorités

| Priorité | Bug | Action recommandée |
|----------|-----|-------------------|
| CRITIQUE | Extension de fichiers | Renommer .txt en .inp/.src |
| CRITIQUE | Répertoires manquants | Créer BDD/ et CTrim/ avec documentation |
| HAUTE | Variable dupliquée | Supprimer ou renommer la variable |
| MOYENNE | Casse des chemins | Standardiser à ./CTrim/ |
| BASSE | URLs inaccessibles | Mettre à jour ou supprimer |
| BASSE | Commentaire mal formé | Nettoyer le commentaire |

---

## Historique des modifications

| Date | Version | Auteur | Description |
|------|---------|--------|-------------|
| 2026-01-21 | 1.0 | Claude | Création initiale du document |
