# Cartographier les frictions

{% hint style="info" %}
Ce chapitre décrit une méthode d'audit en 3 couches — données quantitatives (GA4), données qualitatives (Hotjar), et test utilisateur — pour localiser et qualifier les frictions dans votre entonnoir.
{% endhint %}

## Couche 1 — Les données quantitatives (GA4)

Commencez par les rapports d'entonnoir dans GA4. Si vous n'avez pas encore configuré un entonnoir e-commerce personnalisé, voici les événements à activer en priorité dans GTM :

- `view_item` — vue d'une fiche produit
- `add_to_cart` — ajout au panier
- `begin_checkout` — entrée dans le checkout
- `purchase` — confirmation de commande

Ces 4 événements vous donnent les taux de passage à chaque étape. Ce rapport s'appelle "Exploration d'entonnoir" dans GA4 (section Explorations).

**Taux de référence pour diagnostiquer :**

| Étape | Taux sain | Signal d'alerte |
|---|---|---|
| Fiche produit → Panier | 5–15 % | < 4 % |
| Panier → Checkout | 60–80 % | < 50 % |
| Checkout → Achat | 50–70 % | < 40 % |
| Global (visite → achat) | 1,5–3,5 % | < 1 % |

{% hint style="warning" %}
Ces taux varient fortement selon le secteur (mode vs. alimentaire vs. high-tech) et le device (mobile convertit généralement 2× moins bien que desktop). Toujours segmenter avant de conclure.
{% endhint %}

## Couche 2 — Les données qualitatives (Hotjar)

Une fois que vous avez localisé l'étape problématique (ex. : "80 % des gens quittent la fiche produit sans ajouter au panier"), vous devez comprendre *pourquoi*.

Hotjar permet deux types d'analyse :

**Heatmaps** : cartographie des clics et de l'attention visuelle sur une page.

Ce que vous cherchez :
- Est-ce que le bouton "Ajouter au panier" est cliqué ? Si non, il est peut-être mal positionné ou peu visible.
- Est-ce que les visiteurs scrollent jusqu'aux photos produit supplémentaires ? Si non, elles n'existent pas pour eux.
- Est-ce que les avis sont vus ? Si la heatmap montre zéro attention sur les avis, les remonter peut changer le taux.

**Session recordings** : enregistrements des vraies sessions utilisateurs.

Regardez 20 sessions de visiteurs qui ont vu une fiche produit et n'ont pas ajouté au panier. Vous verrez des patterns : hésitation au niveau du tableau des tailles, scroll rapide sans arrêt sur les photos, clic sur "politique de retour" avant abandon.

{% hint style="success" %}
Exemple réel : chez un client WooCommerce (alimentation fine), les enregistrements montraient systématiquement un scroll jusqu'aux ingrédients puis un abandon immédiat. La cause : liste d'allergènes mal présentée. En ajoutant une icône visuelle claire, le taux de conversion de la fiche a progressé de 22 %.
{% endhint %}

## Couche 3 — Le test utilisateur (5 personnes suffisent)

La méthode la plus rapide pour détecter des frictions invisibles dans les données : demandez à 5 personnes de faire un achat test sur votre site et regardez-les sans intervenir.

Vous n'avez pas besoin d'un panel de 100 personnes. Selon la recherche UX de Nielsen Norman Group, 5 utilisateurs détectent 85 % des problèmes d'usabilité.

**Protocole simplifié :**

1. Donnez une mission claire : "Achetez un [produit spécifique] pour offrir à un ami."
2. Demandez à la personne de verbaliser ce qu'elle pense (think aloud).
3. Ne l'aidez jamais. Ne répondez pas à ses questions.
4. Notez les moments d'hésitation, de confusion, de frustration.

Un problème qui apparaît chez 3 personnes sur 5 est un problème critique. Corrigez-le avant de tester quoi que ce soit d'autre.

{% stepper %}
{% step %}
### Étape 1 — Audit quantitatif GA4
Configurez l'entonnoir GA4, identifiez l'étape avec le taux de passage le plus bas. Segmentez par device.
{% endstep %}
{% step %}
### Étape 2 — Analyse qualitative Hotjar
Installez les heatmaps et démarrez 20 recordings sur la page problématique. Identifiez le pattern d'abandon dominant.
{% endstep %}
{% step %}
### Étape 3 — Test utilisateur
5 personnes, 1 mission, 30 minutes. Listez les frictions observées par ordre de fréquence.
{% endstep %}
{% step %}
### Étape 4 — Priorisation ICE
Scorez chaque friction selon Impact (1–10), Confidence (1–10), Ease (1–10). Traitez en priorité les scores ICE les plus élevés.
{% endstep %}
{% endtabs %}
