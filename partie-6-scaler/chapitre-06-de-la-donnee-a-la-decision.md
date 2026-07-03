# De la donnée à la décision — automatiser l'analyse de performance

{% hint style="info" %}
Ce chapitre décrit une méthode pour automatiser l'analyse hebdomadaire de vos performances e-commerce — de l'agrégation des données à la recommandation d'action — avec des outils no-code accessibles à toute PME.
{% endhint %}

## Le problème de l'analyse manuelle

Un e-commerçant actif gère en moyenne 4 à 6 sources de données :
- GA4 (trafic + conversions)
- Shopify / WooCommerce (commandes, panier, AOV)
- Meta Ads Manager (performance campagnes)
- Google Ads (ROAS, impressions, CPC)
- Email / SMS (taux ouverture, clics, conversions)
- Éventuellement : Klaviyo, HubSpot, Airtable

Agréger tout ça manuellement chaque semaine prend 3 à 5 heures. Et la plupart du temps, le résultat de cette analyse est un tableau Excel qu'on regarde une fois avant de retourner aux opérations.

L'automatisation ne supprime pas l'analyse. Elle supprime la collecte — pour que vous ne fassiez plus que la décision.

## La stack d'automatisation no-code

{% tabs %}
{% tab title="Niveau 1 — Simple (gratuit)" %}
**Outils :** Google Looker Studio + connecteur natif GA4 + connecteur Google Ads

**Ce que ça fait :** Tableau de bord consolidé mis à jour automatiquement chaque jour.

**Limite :** Pas de connexion Meta Ads native gratuite. Données GA4 seulement (sans données côté serveur Shopify).

**Pour qui :** Boutiques < 50 commandes/mois qui veulent un premier dashboard sans budget.
{% endtab %}
{% tab title="Niveau 2 — Intermédiaire (50–200 CHF/mois)" %}
**Outils :** Make (ex-Integromat) + API Shopify + API Meta Ads + Google Sheets + IA (Claude ou GPT)

**Ce que ça fait :**
- Extraction automatique des données Shopify + Meta chaque semaine
- Agrégation dans un Google Sheet structuré
- Analyse par IA : "quel canal performe, quel produit en retard, quel segment à retargeter"
- Rapport en 1 clic, prêt à lire le lundi matin

**Limite :** Nécessite une configuration initiale de 3–4h. Maintenance légère mensuelle.

**Pour qui :** Boutiques entre 50 et 500 commandes/mois.
{% endtab %}
{% tab title="Niveau 3 — Avancé (sur mesure)" %}
**Outils :** AdsLens + API Shopify + API Meta + API Google Ads + pipeline d'attribution déterministe

**Ce que ça fait :**
- Attribution multi-canal fiable (modèle déterministe, pas last click)
- Score SCALE/TEST/MONITOR/STOP par campagne
- Recommandation budgétaire automatique par canal
- Rapport de performance en 15 minutes au lieu de 4 heures

**Pour qui :** Boutiques > 500 commandes/mois ou e-commerçants qui gèrent plusieurs marques.
{% endtab %}
{% endtabs %}

## Le score SCALE / TEST / MONITOR / STOP

Pour chaque canal ou campagne, assignez un statut chaque semaine :

| Score | Critères | Action |
|---|---|---|
| **SCALE** | ROAS > 3× sur 30j, volume croissant, pas de fatigue audience | Augmenter le budget de 20–30 % |
| **TEST** | ROAS > 2× mais instable, ou nouveau canal avec < 2 semaines de données | Maintenir, analyser 2 semaines de plus |
| **MONITOR** | ROAS entre 1× et 2×, ou en baisse sur 2 semaines consécutives | Pas de changement de budget, audit créatif |
| **STOP** | ROAS < 1× sur 3 semaines, ou CPA > valeur client moyenne | Couper ou mettre en pause, réallouer |

{% hint style="warning" %}
Ne jamais coupez un canal STOP sans vérifier son rôle en haut de funnel via l'analyse de chemins de conversion dans GA4. Un canal avec ROAS faible peut être essentiel à la découverte.
{% endhint %}

## Automatiser la décision avec l'IA — méthode concrète

Voici le workflow que j'utilise avec mes clients Automia pour automatiser l'analyse hebdomadaire :

{% stepper %}
{% step %}
### Export des données (automatique via Make)

Un scénario Make tourne le lundi à 6h. Il :
1. Extrait les commandes Shopify de la semaine (API)
2. Extrait les dépenses Meta + Google Ads (API)
3. Calcule le ROAS par canal dans un Google Sheet
4. Exporte le tout dans un fichier texte structuré
{% endstep %}
{% step %}
### Analyse IA (Claude ou GPT via API)

Le fichier texte est passé à un prompt IA structuré :

"Voici les données de performance de la semaine [données]. Identifie les 3 points d'attention prioritaires, le canal à scaler, le canal à monitorer, et la recommandation d'action pour les 7 prochains jours."

L'IA retourne une analyse en 30 secondes que le responsable e-commerce n'a qu'à valider ou ajuster.
{% endstep %}
{% step %}
### Décision et action (15 minutes max)

L'output est un email de synthèse envoyé automatiquement au responsable e-commerce chaque lundi à 8h, avec :
- Les 3 indicateurs clés de la semaine
- Le score SCALE/TEST/MONITOR/STOP par canal
- 2 actions prioritaires recommandées
{% endstep %}
{% endtabs %}

## Conclusion — la vraie raison de faire tout ça

Optimiser sa conversion e-commerce, ce n'est pas une série d'astuces. C'est une discipline de pilotage.

Les e-commerçants qui doublent leur CA sans doubler leur budget ont un point commun : ils prennent des décisions basées sur des données structurées, pas sur des intuitions.

Ils savent quel canal attire les bons clients. Ils savent où leur entonnoir fuit. Ils testent une chose à la fois. Et ils regardent leurs données chaque semaine — pas une fois par mois quand les résultats déçoivent.

Ce guide vous a donné la méthode. La prochaine étape, c'est de l'appliquer dans l'ordre : diagnostic → attribution → audit → optimisation → pilotage → scale.

{% hint style="success" %}
Si vous avez mis en place les 5 leviers de la Partie 4 et le tableau de bord de la Partie 5, vous avez déjà ce qu'il faut pour commencer. Le reste est une question de régularité et d'itération.

Pour aller plus loin sur l'automatisation et l'attribution multi-canal : [AdsLens](https://adslens.app) — le moteur décisionnel que j'ai construit pour résoudre exactement ce problème.
{% endhint %}
