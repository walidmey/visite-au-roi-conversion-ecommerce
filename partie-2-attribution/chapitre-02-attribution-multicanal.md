# Attribution multi-canal — ce que le last click vous coûte

{% hint style="info" %}
Ce chapitre explique les modèles d'attribution courants, leurs biais respectifs, et la méthode pratique pour construire une vision multi-canal fiable — même sans outil dédié.
{% endhint %}

## Le modèle last click — pourquoi il ment systématiquement

Le modèle d'attribution "last click" (dernier clic) attribue 100 % de la vente au dernier canal touché avant l'achat. C'est le modèle par défaut dans la plupart des outils.

Voici ce qu'il produit concrètement :

Un client voit votre pub Meta un mardi. Il revient via une recherche Google le jeudi. Il reçoit votre email le vendredi et clique pour acheter.

Last click attribue la vente à l'email. Meta n'est crédité de rien. Google non plus.

Résultat : vous coupez Meta parce qu'il "ne convertit pas". Les ventes baissent. Vous ne comprenez pas pourquoi.

{% hint style="warning" %}
Ne jamais couper un canal uniquement sur la base du rapport last click. Un canal peut être essentiel à l'initiation de la découverte sans jamais être en position de last click.
{% endhint %}

## Les modèles alternatifs — avantages et limites

{% tabs %}
{% tab title="Linéaire" %}
**Principe :** Distribue le crédit de la vente équitablement entre tous les points de contact.

**Avantage :** Reconnaît la contribution de chaque canal.

**Limite :** Suppose que chaque interaction a la même valeur — ce qui est rarement vrai. Un email de relance panier et une impression display n'ont pas le même poids.
{% endtab %}
{% tab title="Position-based (U-shaped)" %}
**Principe :** Attribue 40 % au premier contact, 40 % au dernier, et répartit les 20 % restants entre les interactions du milieu.

**Avantage :** Valorise la découverte ET la conversion.

**Limite :** La pondération 40/20/40 est arbitraire. Fonctionne bien pour les cycles courts, moins pour les cycles de décision longs (>7 jours).
{% endtab %}
{% tab title="Data-driven (GA4)" %}
**Principe :** Utilise le machine learning pour distribuer le crédit selon les patterns réels de conversion de votre compte.

**Avantage :** Le plus précis. S'adapte à votre réalité business.

**Limite :** Nécessite un volume de données suffisant (GA4 recommande >400 conversions/mois). En dessous, le modèle est peu fiable.
{% endtab %}
{% endtabs %}

## La méthode pratique — le triangle de vérité

Plutôt que de chercher le modèle parfait, utilisez trois sources en parallèle pour trianguler la réalité :

{% stepper %}
{% step %}
### Source 1 — GA4 en data-driven

Si vous avez le volume, activez le modèle data-driven dans GA4 → Advertising → Attribution → Modèle d'attribution.

Regardez les chemins de conversion les plus fréquents : vous verrez comment vos canaux se combinent réellement.
{% endstep %}
{% step %}
### Source 2 — Votre CRM / backoffice

Les vrais ordres viennent de là. Faites le lien entre date de commande et source UTM. Si vous avez bien paramétré vos UTMs (ce sera détaillé en Partie 5), vous pouvez reconstituer le dernier point de contact côté serveur — indépendamment des cookies.
{% endstep %}
{% step %}
### Source 3 — Test de coupure budgétaire contrôlé

La méthode la plus brutale mais la plus honnête : coupez un canal pendant 2 semaines. Regardez ce qui se passe sur les autres. Si Meta tombe à zéro et que Google Ads monte de 15 %, Meta était probablement en haut de funnel. Si tout baisse, Meta était indispensable même en position de last click.

Ne faites pas ce test en période de soldes ou de saisonnalité marquée.
{% endstep %}
{% endtabs %}

## AdsLens — ce que j'ai construit pour résoudre ce problème

Après avoir vécu cette frustration chez ECOCASCARA puis chez des dizaines de clients PME, j'ai développé [AdsLens](https://adslens.app) — un moteur décisionnel publicitaire qui automatise l'analyse multi-canal.

AdsLens connecte vos sources de données (Meta Ads, Google Ads, GA4, Shopify/WooCommerce) et génère une vue unifiée avec un pipeline déterministe en 8 étapes : de l'import des données brutes jusqu'à la recommandation budgétaire.

L'objectif : passer de "je pense que Meta marche" à "Meta génère 1,8× plus de ROAS que la moyenne sur les nouveaux clients quand la séquence de découverte dure moins de 4 jours".

{% hint style="success" %}
Ce type d'analyse — qui prenait 4-6 heures par semaine manuellement — peut être automatisé. Nous détaillons la méthode manuelle dans la Partie 6, et comment l'automatiser avec des outils no-code.
{% endhint %}
