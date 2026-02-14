---
name: analyse-fondamentale
description: "Analyse fondamentale d'entreprises cotées en bourse pour évaluer des opportunités d'investissement. Utiliser cette skill lorsque l'utilisateur demande d'analyser une entreprise, un ticker/action, d'évaluer une opportunité d'investissement, de calculer une valeur intrinsèque (DCF/DDM), d'examiner les ratios financiers, ou toute autre tâche liée à l'analyse fondamentale boursière. Déclencheurs : 'analyse fondamentale', 'analyser [entreprise]', 'évaluer [ticker]', 'valeur intrinsèque', 'ratios financiers', 'DCF', 'DDM', 'est-ce que [action] est un bon investissement', 'fundamental analysis', 'stock analysis'."
---

# Analyse fondamentale d'entreprises

## Langue

Rédiger l'analyse en **français** par défaut. Si l'utilisateur précise une autre langue dans son prompt, utiliser cette langue.

## Vue d'ensemble

L'analyse fondamentale se décompose en 8 étapes exécutables individuellement ou en séquence complète :

1. **Recherche d'informations** — Profil, stratégie, actualités
2. **Ratios financiers** — P/E, rendement dividende, payout ratio, endettement
3. **Qualité du management** — Dirigeants, transactions d'initiés
4. **Compétitivité** — Position concurrentielle, SWOT
5. **Perspectives de croissance** — Prévisions analystes, tendances macro
6. **Valeur intrinsèque** — DCF et/ou DDM avec hypothèses transparentes
7. **Comparaison valeur vs cours** — Décote/surcote, signal d'investissement
8. **Risques** — Facteurs de risque et niveau de confort

## Mode d'exécution

- **Analyse complète** : l'utilisateur demande une analyse sans préciser d'étape → exécuter les 8 étapes
- **Étape ciblée** : l'utilisateur mentionne une étape spécifique ou un aspect précis → exécuter uniquement l'étape demandée
- **Plusieurs étapes** : l'utilisateur demande certaines étapes → exécuter celles demandées

Identifier le **ticker** (symbole boursier) de l'entreprise. Si l'utilisateur donne un nom d'entreprise sans ticker, utiliser `SYMBOL_SEARCH` d'Alpha Vantage pour le trouver.

## Sources de données

Deux sources complémentaires :

- **Alpha Vantage** (MCP) : données financières quantitatives (ratios, états financiers, cours, dividendes, estimations). Consulter [references/alpha-vantage-mapping.md](references/alpha-vantage-mapping.md) pour le mapping détaillé des fonctions par étape.
- **web_search** : informations qualitatives (biographies dirigeants, actualités, stratégie, parts de marché, litiges, réglementation)

## Workflow par étape

### Étape 1 : Recherche d'informations

1. Appeler `COMPANY_OVERVIEW` → profil, secteur, capitalisation, description
2. Appeler `NEWS_SENTIMENT` (tickers=SYMBOL, limit=10, sort=LATEST) → actualités récentes
3. Utiliser **web_search** → site officiel, stratégie, mission, derniers communiqués
4. Synthétiser : qui est l'entreprise, que fait-elle, quelle est sa stratégie

### Étape 2 : Ratios financiers clés

1. Appeler `COMPANY_OVERVIEW` → P/E, PEG, DividendYield, PayoutRatio, PriceToBook, EVToEBITDA, ProfitMargin, ROE, ROA, Beta
2. Appeler `INCOME_STATEMENT` → revenus, bénéfice net, EBITDA sur 3-5 ans
3. Appeler `BALANCE_SHEET` → calculer ratio d'endettement = totalLiabilities / totalShareholderEquity
4. Appeler `DIVIDENDS` (datatype=json) → historique des dividendes
5. Présenter les ratios dans un tableau avec interprétation :
   - P/E : comparer au secteur et à la moyenne historique
   - Rendement dividende : attractivité et soutenabilité
   - Payout ratio : < 60% = sûr, > 60% = vigilance
   - Ratio d'endettement : faible = bonne santé financière

### Étape 3 : Qualité du management

1. Appeler `INSIDER_TRANSACTIONS` → achats/ventes des dirigeants (achats = signal positif)
2. Appeler `EARNINGS_CALL_TRANSCRIPT` (dernier trimestre disponible) → analyser clarté et ton du management
3. Utiliser **web_search** → biographies des dirigeants clés (CEO, CFO), parcours, ancienneté
4. Synthétiser : le management a-t-il les compétences, l'expérience, et la confiance (skin in the game) pour réussir ?

### Étape 4 : Compétitivité

1. `COMPANY_OVERVIEW` → secteur et industrie pour contextualiser
2. Utiliser **web_search** → parts de marché, concurrents principaux, avantages concurrentiels
3. Évaluer : forces, faiblesses, opportunités, menaces (SWOT synthétique)
4. Identifier les barrières à l'entrée et le moat (avantage concurrentiel durable)

### Étape 5 : Perspectives de croissance

1. Appeler `EARNINGS_ESTIMATES` → prévisions EPS et revenus des analystes
2. Appeler `INCOME_STATEMENT` → calculer le taux de croissance des revenus sur 3-5 ans
3. Si pertinent, appeler les fonctions macro (`CPI`, `FEDERAL_FUNDS_RATE`, `REAL_GDP`) pour le contexte macroéconomique
4. Utiliser **web_search** → tendances du secteur, guidance de l'entreprise
5. Synthétiser les perspectives court terme (1-2 ans) et long terme (3-5+ ans)

### Étape 6 : Valeur intrinsèque

Consulter [references/modeles-valorisation.md](references/modeles-valorisation.md) pour les formules détaillées.

1. Collecter les données nécessaires :
   - `CASH_FLOW` → FCF = operatingCashflow - capitalExpenditures
   - `BALANCE_SHEET` → dette nette, nombre d'actions si absent de COMPANY_OVERVIEW
   - `COMPANY_OVERVIEW` → SharesOutstanding, Beta, MarketCapitalization
   - `TREASURY_YIELD` → taux sans risque 10 ans
   - `EARNINGS_ESTIMATES` → prévisions de croissance
   - `DIVIDENDS` → si DDM applicable

2. Déterminer le modèle :
   - Entreprise sans dividende → **DCF uniquement**
   - Entreprise avec dividende stable et mature → **DDM + DCF**
   - Entreprise en forte croissance → **DCF uniquement**

3. Calculer la valeur intrinsèque en affichant clairement toutes les hypothèses

4. Appliquer une marge de sécurité (20% par défaut)

5. Présenter une analyse de sensibilité (variation WACC et taux de croissance de ±1%)

### Étape 7 : Comparaison valeur intrinsèque vs cours

1. Appeler `GLOBAL_QUOTE` → cours actuel
2. `COMPANY_OVERVIEW` → 52WeekHigh, 52WeekLow, moyennes mobiles 50j et 200j
3. Calculer la décote ou surcote en %
4. Émettre un signal clair :
   - **Sous-évalué** : valeur intrinsèque > cours → opportunité potentielle
   - **Surévalué** : valeur intrinsèque < cours → prudence
   - **Correctement évalué** : valeur intrinsèque ≈ cours (±10%)

### Étape 8 : Risques

1. `NEWS_SENTIMENT` → risques médiatisés
2. `BALANCE_SHEET` → niveaux d'endettement et liquidité
3. `COMPANY_OVERVIEW` → Beta (volatilité)
4. **web_search** → litiges, réglementation, risques géopolitiques, dépendance fournisseurs/matières premières
5. Lister les risques identifiés par catégorie : financier, opérationnel, sectoriel, macroéconomique, réglementaire

## Format de sortie

Générer un rapport `.docx` professionnel en utilisant la skill `docx` (consulter `/mnt/skills/public/docx/SKILL.md`).

Structure du rapport pour une analyse complète :

```
Analyse fondamentale — [Nom de l'entreprise] ([Ticker])
Date : [date du jour]

1. Synthèse exécutive
   [Résumé en 3-5 phrases des conclusions clés + signal d'investissement]

2. Présentation de l'entreprise [Étape 1]

3. Analyse financière [Étape 2 — tableau des ratios + interprétation]

4. Management [Étape 3]

5. Position concurrentielle [Étape 4]

6. Perspectives de croissance [Étape 5]

7. Valorisation [Étape 6 — calculs DCF/DDM + hypothèses + sensibilité]

8. Signal d'investissement [Étape 7 — verdict et prix cible]

9. Risques [Étape 8]

10. Conclusion et recommandation
    [Synthèse finale avec niveau de conviction : faible / moyen / élevé]
```

Si une seule étape est demandée, répondre de manière concise dans le chat sans générer de .docx, sauf si l'utilisateur le demande explicitement.

## Avertissement

Toujours inclure en fin de rapport ou de réponse :

> _Cette analyse est fournie à titre informatif uniquement et ne constitue pas un conseil en investissement. Les performances passées ne préjugent pas des performances futures. Consultez un conseiller financier professionnel avant toute décision d'investissement._
