# Les métriques mensongères

{% hint style="info" %}
Ce chapitre déconstruit trois métriques omniprésentes dans les rapports e-commerce — et explique pourquoi s'y fier conduit systématiquement aux mauvaises décisions.
{% endhint %}

## Le taux de rebond n'existe plus (et c'est un problème si vous l'utilisez encore)

Google Analytics 4 a supprimé le taux de rebond classique. À la place, GA4 mesure le **taux d'engagement** : la proportion de sessions où l'utilisateur reste plus de 10 secondes, visite plus d'une page, ou déclenche un événement de conversion.

Pourquoi cette distinction change tout :

Dans Universal Analytics, un visiteur qui lisait votre fiche produit pendant 4 minutes et repartait sans cliquer était compté comme un "rebond". Un taux de rebond à 70 % semblait catastrophique. En réalité, vous aviez peut-être 70 % de visiteurs qui lisaient attentivement et revenaient acheter le lendemain via une recherche directe.

Le taux de rebond mesurait le clic, pas l'intention.

{% hint style="warning" %}
Si vous pilotez encore des optimisations basées sur l'ancien taux de rebond Universal Analytics, vos benchmarks sont faussés. Reconfigurez vos indicateurs dans GA4 dès aujourd'hui.
{% endhint %}

## Les sessions ne sont pas des acheteurs

Votre GA4 affiche 15 000 sessions ce mois. Super. Mais :

- Combien de ces sessions sont des retours de bots ?
- Combien viennent de clics accidentels sur une pub mobile ?
- Combien sont des collaborateurs qui testent votre site ?
- Combien viennent d'une geo qui ne peut pas acheter chez vous ?

Le volume brut de sessions ne dit rien sur la qualité de votre trafic. Ce qui compte, c'est le ratio **sessions qualifiées / total sessions** — et pour le calculer, vous devez segmenter.

{% tabs %}
{% tab title="Segmentation recommandée" %}
Dans GA4, créez des segments distincts par :
- **Source / Medium** (organic, paid, email, direct)
- **Géographie** (pays, région)
- **Appareil** (mobile vs desktop — taux de conversion souvent 2× différents)
- **Nouveau vs retour** (les clients qui reviennent convertissent beaucoup plus)
{% endtab %}
{% tab title="Métriques à suivre par segment" %}
Pour chaque segment : taux de conversion, revenu moyen par session, taux d'ajout panier, taux d'abandon checkout.

Ce sont ces 4 chiffres qui révèlent où se situent vos vrais problèmes.
{% endtab %}
{% endtabs %}

## Le "temps moyen sur la page" — une fausse promesse

Un temps moyen de 3 minutes sur votre fiche produit semble positif. Mais GA4 calcule le temps moyen en se basant sur l'écart entre deux événements. Si c'est la dernière page vue, il n'y a pas de deuxième événement — et le temps est estimé à zéro.

Ce que vous voyez comme "3 minutes d'engagement" est en réalité la moyenne des sessions multi-pages. Les sessions où le visiteur a regardé longuement votre fiche et fermé l'onglet sont invisibles.

**Ce qu'il faut faire à la place :**

Configurer des événements personnalisés qui mesurent le comportement réel :
- Scroll jusqu'à 75 % de la fiche produit
- Clic sur les photos
- Survol du bouton "Ajouter au panier"
- Temps passé sur la section avis clients

Ces événements s'activent sans développeur dans GTM. Un événement `scroll_depth` sur la fiche produit vous dira en 48 heures si vos visiteurs lisent vraiment le contenu — ou s'ils rebondissent juste après le hero.

{% hint style="success" %}
Exemple concret : Sur un client WooCommerce dans le secteur alimentaire, on a découvert que 80 % des visiteurs ne scrollaient pas jusqu'aux avis. En remontant les avis au-dessus de la description longue, le taux de conversion de la fiche a augmenté de 34 % en 3 semaines — sans changer un mot du texte.
{% endhint %}

## Les 3 métriques à suivre à la place

| Métrique classique (fausse) | Métrique utile (vraie) |
|---|---|
| Taux de rebond | Taux d'engagement GA4 + Scroll depth |
| Sessions totales | Sessions segmentées par source + device |
| Temps moyen sur la page | Événements comportementaux personnalisés |
| Pages vues | Taux d'ajout au panier par catégorie |
| CTR publicité | ROAS par canal sur 30 jours glissants |

Le diagnostic commence là : arrêtez de regarder les métriques de volume. Commencez à regarder les métriques de comportement.
