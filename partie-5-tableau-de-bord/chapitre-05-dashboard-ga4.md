# Construire son dashboard GA4 e-commerce

{% hint style="info" %}
Ce chapitre présente une configuration concrète de tableau de bord GA4 e-commerce — avec les bons rapports, les bons segments, et les 7 indicateurs décisionnels à suivre chaque semaine.
{% endhint %}

## Les 7 indicateurs décisionnels du pilotage e-commerce

| Indicateur | Question à laquelle il répond | Fréquence de lecture |
|---|---|---|
| Taux de conversion par source | Quel canal m'envoie des acheteurs, pas juste des visiteurs ? | Hebdomadaire |
| ROAS par canal (30j glissants) | Où est-ce que je gagne réellement de l'argent ? | Hebdomadaire |
| Taux abandon panier par device | Mobile ou desktop — où est le problème de checkout ? | Mensuelle |
| Top produits par taux de conversion | Quels produits vendent sans effort, lesquels résistent ? | Mensuelle |
| Valeur moyenne de commande (AOV) | Est-ce que mon upsell/cross-sell fonctionne ? | Mensuelle |
| Taux de retour client (30j vs 90j) | Est-ce que mes clients reviennent ou est-ce que je les acquiers une fois ? | Mensuelle |
| Revenu par utilisateur (RPU) | Quelle audience génère le plus de valeur long terme ? | Trimestrielle |

Ces 7 indicateurs se configurent entièrement dans GA4 via les "Explorations" et les "Rapports personnalisés".

## Configuration pas à pas

{% stepper %}
{% step %}
### Activer l'e-commerce avancé dans GA4

Dans GA4 → Admin → Propriété → E-commerce → Activer les rapports e-commerce.

Pour Shopify : le pixel GA4 natif envoie déjà les événements e-commerce. Vérifiez que `purchase`, `add_to_cart`, `begin_checkout` et `view_item` apparaissent dans le rapport Temps réel.

Pour WooCommerce : installez le plugin "Google Site Kit" ou configurez manuellement via GTM avec le dataLayer e-commerce.
{% endstep %}
{% step %}
### Créer l'exploration d'entonnoir

GA4 → Explorations → Nouvelle exploration → Entonnoir.

Étapes à configurer :
1. `view_item` (vue fiche produit)
2. `add_to_cart` (ajout au panier)
3. `begin_checkout` (entrée checkout)
4. `purchase` (achat confirmé)

Appliquez des segments : "mobile", "desktop", "new user", "returning user". Comparez les taux de passage pour chaque segment.
{% endstep %}
{% step %}
### Créer le rapport de performance par canal

GA4 → Rapports → Acquisition → Acquisition du trafic.

Ajoutez les métriques secondaires : Taux de conversion e-commerce, Revenu, Transactions.

Groupez par "Groupe de canaux par défaut" pour voir : Organic Search, Paid Search, Email, Direct, Social, etc.

Filtrez sur 30 jours glissants. Comparez avec la période précédente.
{% endstep %}
{% step %}
### Paramétrer les alertes intelligentes

GA4 → Admin → Alertes personnalisées.

Alertes recommandées :
- Taux de conversion e-commerce chute > 20 % par rapport à la semaine précédente
- Revenu quotidien inférieur à votre seuil minimum (calculez votre baseline sur 90 jours)
- Pic de trafic > 200 % — souvent signe d'un bot ou d'une couverture médiatique à exploiter

Ces alertes arrivent par email. Vous n'avez pas besoin d'ouvrir GA4 tous les matins.
{% endstep %}
{% endtabs %}

## La routine hebdomadaire de pilotage

Avec ce dashboard, votre routine de pilotage hebdomadaire tient en 15 minutes :

{% tabs %}
{% tab title="Lundi matin — 10 min" %}
1. Ouvrir l'alerte GA4 de la semaine (si aucune alerte, tout va bien)
2. Regarder le ROAS par canal des 7 derniers jours
3. Identifier le canal le plus performant et le moins performant
4. Décider si un ajustement budgétaire est nécessaire
{% endtab %}
{% tab title="Vendredi — 5 min" %}
1. Taux de conversion de la semaine vs semaine précédente
2. Produit avec le taux de conversion le plus bas — noter pour audit fiche
3. Taux d'abandon panier — vérifier si supérieur au seuil d'alerte
{% endtab %}
{% endtabs %}

{% hint style="success" %}
Ce format de pilotage — 15 minutes par semaine, décisions basées sur des données structurées — est ce que j'ai mis en place pour chaque client Automia. Le résultat moyen : 3,5× moins de temps de reporting, 40 % de décisions mieux documentées, et une réduction des dépenses publicitaires "à l'aveugle" de 60 %.
{% endhint %}

## Les UTMs — la fondation invisible

Un dashboard GA4 n'est précis que si vos sources de trafic sont correctement taguées. Si vous ne paramétrez pas les UTMs sur vos liens, tout votre trafic email et une partie de votre trafic social apparaît en "Direct" — et vous perdez la traçabilité.

**Convention UTM recommandée :**

```
utm_source = nom de la plateforme (newsletter, google, meta, linkedin)
utm_medium = type de canal (email, cpc, social, organic)
utm_campaign = nom de la campagne (soldes-ete-2025, relance-panier-j1)
utm_content = variante de l'annonce (image-rouge, texte-court)
```

Utilisez un générateur UTM (Google Campaign URL Builder, gratuit) et enregistrez tous vos templates dans un Google Sheet partagé avec votre équipe. Cohérence = données fiables.
