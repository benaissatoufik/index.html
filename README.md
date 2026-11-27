<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">

  <title>Livret TICE – BENAISSA Toufik</title>

  <style>
    :root {
      --bleu-fonce: #073b5c;
      --bleu: #159a9c;
      --bleu-clair: #eaf7f7;
      --orange: #e6a227;
      --gris: #263238;
      --gris-clair: #607d8b;
      --bordure: #b8c7cc;
    }

    * {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      margin: 0;
      background: #e5e5e5;
      color: var(--gris);
      font-family: Arial, Helvetica, sans-serif;
    }

    .navigation {
      position: sticky;
      top: 0;
      z-index: 10;
      background: var(--bleu-fonce);
      padding: 10px;
      text-align: center;
    }

    .navigation a {
      display: inline-block;
      margin: 3px;
      padding: 6px 9px;
      border-radius: 4px;
      background: white;
      color: var(--bleu-fonce);
      font-size: 12px;
      text-decoration: none;
    }

    .livret {
      max-width: 148mm;
      margin: auto;
    }

    .page {
      position: relative;
      width: 148mm;
      min-height: 210mm;
      margin: 8mm auto;
      padding: 14mm 13mm 16mm;
      overflow: hidden;
      background: white;
      page-break-after: always;
      box-shadow: 0 2px 8px rgba(0, 0, 0, .18);
    }

    .page::after {
      content: attr(data-page);
      position: absolute;
      right: 10mm;
      bottom: 6mm;
      color: var(--gris-clair);
      font-size: 9pt;
    }

    .couverture {
      display: flex;
      min-height: 210mm;
      flex-direction: column;
      justify-content: flex-start;
      align-items: center;
      padding: 18mm 13mm;
      background: linear-gradient(145deg, var(--bleu-fonce), var(--bleu));
      color: white;
      text-align: center;
    }

    .couverture::after {
      display: none;
    }

    .institution {
      color: #d9ffff;
      font-size: 9pt;
      font-weight: bold;
      line-height: 1.6;
      letter-spacing: .3px;
    }

    .couverture h1 {
      max-width: 120mm;
      margin: 25mm 0 6mm;
      font-size: 23pt;
      line-height: 1.15;
    }

    .couverture h2 {
      max-width: 115mm;
      margin: 0;
      font-size: 13pt;
      font-weight: normal;
      line-height: 1.4;
    }

    .informations {
      margin-top: 20mm;
      font-size: 11pt;
      line-height: 1.9;
    }

    .qr-emplacement {
      width: 38mm;
      height: 38mm;
      margin-top: 15mm;
      padding: 8mm 3mm;
      border: 2px dashed white;
      font-size: 8.5pt;
      line-height: 1.3;
    }

    .qr-emplacement span {
      display: block;
      margin-top: 8mm;
    }

    .en-tete {
      margin-bottom: 7mm;
      padding-bottom: 3mm;
      border-bottom: 2px solid var(--bleu);
    }

    .rubrique {
      color: var(--bleu);
      font-size: 9pt;
      font-weight: bold;
      letter-spacing: .5px;
      text-transform: uppercase;
    }

    h1 {
      margin: 0;
      color: var(--bleu-fonce);
      font-size: 18pt;
      line-height: 1.2;
    }

    h2 {
      margin: 2mm 0 0;
      color: var(--bleu);
      font-size: 13pt;
      font-weight: normal;
    }

    h3 {
      margin: 5mm 0 2mm;
      color: var(--bleu-fonce);
      font-size: 12pt;
    }

    p,
    li {
      font-size: 9.5pt;
      line-height: 1.38;
    }

    p {
      margin: 0 0 3mm;
    }

    ul,
    ol {
      margin-top: 2mm;
      padding-left: 6mm;
    }

    li {
      margin-bottom: 1mm;
    }

    .encadre {
      margin: 4mm 0;
      padding: 4mm;
      border-left: 4px solid var(--bleu);
      background: var(--bleu-clair);
    }

    .consigne {
      margin: 4mm 0;
      padding: 4mm;
      border-left: 4px solid var(--orange);
      background: #fff4db;
    }

    .deux-colonnes {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 4mm;
    }

    .badge {
      display: inline-block;
      margin: 1mm;
      padding: 2mm 3mm;
      border-radius: 12px;
      background: var(--bleu-clair);
      font-size: 8.5pt;
    }

    table {
      width: 100%;
      border-collapse: collapse;
    }

    .sommaire td {
      padding: 2.4mm 1mm;
      border-bottom: 1px dotted #aaa;
      font-size: 9pt;
    }

    .sommaire td:last-child {
      color: var(--bleu-fonce);
      font-weight: bold;
      text-align: right;
    }

    .outils th,
    .outils td,
    .evaluation th,
    .evaluation td {
      padding: 2mm;
      border: 1px solid var(--bordure);
      vertical-align: top;
      text-align: left;
    }

    .outils th,
    .evaluation th {
      background: #d9eeee;
      color: var(--bleu-fonce);
    }

    .outils th,
    .outils td {
      font-size: 8.5pt;
    }

    .evaluation th,
    .evaluation td {
      font-size: 7.5pt;
    }

    .references li {
      font-size: 8.5pt;
      margin-bottom: 2mm;
    }

    .citation {
      margin-top: 5mm;
      padding-left: 4mm;
      border-left: 4px solid var(--bleu);
      color: var(--bleu-fonce);
      font-style: italic;
    }

    .retour-haut {
      display: block;
      margin-top: 6mm;
      color: var(--bleu);
      font-size: 9pt;
      text-align: right;
      text-decoration: none;
    }

    @media print {
      @page {
        size: A5;
        margin: 0;
      }

      body {
        background: white;
      }

      .navigation,
      .retour-haut {
        display: none;
      }

      .page {
        width: 148mm;
        min-height: 210mm;
        margin: 0;
        box-shadow: none;
      }
    }
  </style>
</head>

<body id="debut">

  <nav class="navigation" aria-label="Navigation du livret">
    <a href="#sommaire">Sommaire</a>
    <a href="#introduction">Introduction</a>
    <a href="#dispositif-1">Dispositif 1</a>
    <a href="#dispositif-2">Dispositif 2</a>
    <a href="#dispositif-3">Dispositif 3</a>
    <a href="#dispositif-4">Dispositif 4</a>
    <a href="#dispositif-5">Dispositif 5</a>
    <a href="#evaluation">Évaluation</a>
    <a href="#conclusion">Conclusion</a>
  </nav>

  <main class="livret">

    <!-- PAGE 1 -->
    <section class="page couverture">
      <div class="institution">
        UNIVERSITÉ ORAN 2 MOHAMED BEN AHMED<br>
        FACULTÉ DES LETTRES ET DES LANGUES<br>
        DÉPARTEMENT DE FRANÇAIS
      </div>

      <h1>
        Scénarios multimédias et TICE au service de l’approche par les tâches
      </h1>

      <h2>
        Guide pratique pour l’enseignement du français à l’université
      </h2>

      <div class="informations">
        <b>Nom :</b> BENAISSA Toufik<br>
        <b>Spécialité :</b> Didactique du français<br>
        <b>Directrice de thèse :</b> Pr DELLALOU Naouèle<br>
        <b>Année universitaire :</b> 2025 / 2026
      </div>

      <div class="qr-emplacement">
        [INSÉRER LE QR CODE]
        <span>Version numérique, ressources et scénarios</span>
      </div>
    </section>

    <!-- PAGE 2 -->
    <section class="page" id="sommaire" data-page="I">
      <div class="en-tete">
        <div class="rubrique">Livret pratique</div>
        <h1>Table des matières</h1>
      </div>

      <table class="sommaire">
        <tr><td>Introduction et objectifs</td><td>3</td></tr>
        <tr><td>Les outils numériques au service de la tâche</td><td>4</td></tr>
        <tr><td>Dispositif pédagogique n° 1 : Réserver un hébergement</td><td>5</td></tr>
        <tr><td>Dispositif pédagogique n° 2 : Réaliser un podcast universitaire</td><td>6</td></tr>
        <tr><td>Dispositif pédagogique n° 3 : Produire une vidéo argumentative</td><td>7</td></tr>
        <tr><td>Dispositif pédagogique n° 4 : Créer un guide numérique collaboratif</td><td>8</td></tr>
        <tr><td>Dispositif pédagogique n° 5 : Participer à un escape game numérique</td><td>9</td></tr>
        <tr><td>Grille d’évaluation synthétique</td><td>10</td></tr>
        <tr><td>Conditions de réussite</td><td>11</td></tr>
        <tr><td>Conclusion, références et QR code</td><td>12</td></tr>
      </table>

      <div class="encadre">
        <b>Fil conducteur :</b>
        agir, coopérer, produire et communiquer en français grâce à des tâches authentiques et à un usage raisonné des TICE.
      </div>

      <a class="retour-haut" href="#debut">Retour en haut</a>
    </section>

    <!-- PAGE 3 -->
    <section class="page" id="introduction" data-page="1">
      <div class="en-tete">
        <div class="rubrique">Page 3 du document</div>
        <h1>Introduction et objectifs</h1>
      </div>

      <p>
        L’enseignement du français à l’université ne peut plus se limiter à la transmission de règles grammaticales, de listes de vocabulaire ou d’exercices répétitifs. Dans un contexte marqué par la transformation numérique, l’étudiant a besoin de développer des compétences communicatives réelles, de coopérer avec les autres, de rechercher l’information, de produire des contenus et de s’exprimer dans des situations proches de celles qu’il rencontrera dans sa vie universitaire, professionnelle et sociale.
      </p>

      <p>
        Ce guide propose une intégration pratique des technologies de l’information et de la communication pour l’enseignement, les TICE, et des scénarios multimédias dans une démarche d’approche par les tâches.
      </p>

      <p>
        Son objectif n’est pas de présenter les outils numériques pour eux-mêmes, mais de montrer comment ils peuvent devenir des leviers pédagogiques permettant à l’étudiant de comprendre, rechercher, coopérer, produire et communiquer en français.
      </p>

      <h3>Objectifs du guide</h3>

      <ul>
        <li>Développer les compétences communicatives en français.</li>
        <li>Mettre les étudiants en situation de communication authentique.</li>
        <li>Favoriser la coopération, l’autonomie et la créativité.</li>
        <li>Intégrer les ressources multimédias dans une progression pédagogique.</li>
        <li>Évaluer les apprentissages à travers des productions finalisées.</li>
        <li>Rendre l’apprentissage du français plus actif et motivant.</li>
      </ul>

      <h3>Les cinq dispositifs proposés</h3>

      <div class="deux-colonnes">
        <div class="encadre">
          1. Réserver un hébergement.<br>
          2. Réaliser un podcast universitaire.<br>
          3. Produire une vidéo argumentative.
        </div>

        <div class="encadre">
          4. Créer un guide numérique collaboratif.<br>
          5. Participer à un escape game numérique.
        </div>
      </div>
    </section>

    <!-- PAGE 4 -->
    <section class="page outils" data-page="2">
      <div class="en-tete">
        <div class="rubrique">Ressources</div>
        <h1>Les outils numériques au service de la tâche</h1>
      </div>

      <p>
        Les outils numériques ne doivent pas être utilisés simplement parce qu’ils sont modernes ou attractifs. Ils doivent répondre à un objectif pédagogique précis : aider l’étudiant à comprendre une ressource, interagir avec ses pairs, produire un travail, collaborer ou présenter une réalisation.
      </p>

      <table>
        <tr>
          <th>Outil</th>
          <th>Fonction</th>
          <th>Usage</th>
        </tr>
        <tr>
          <td>Padlet</td>
          <td>Mur collaboratif</td>
          <td>Publier et partager des productions.</td>
        </tr>
        <tr>
          <td>Canva</td>
          <td>Supports visuels</td>
          <td>Créer affiches et pochettes.</td>
        </tr>
        <tr>
          <td>Google Forms</td>
          <td>Questionnaires</td>
          <td>Recueillir des réponses et valider des énigmes.</td>
        </tr>
        <tr>
          <td>Google Drive</td>
          <td>Stockage</td>
          <td>Partager documents et productions.</td>
        </tr>
        <tr>
          <td>QR Code Generator</td>
          <td>Accès rapide</td>
          <td>Lier une vidéo, un audio ou un document.</td>
        </tr>
        <tr>
          <td>Audacity / Vocaroo</td>
          <td>Audio</td>
          <td>Réaliser des podcasts.</td>
        </tr>
        <tr>
          <td>CapCut</td>
          <td>Montage vidéo</td>
          <td>Produire des vidéos.</td>
        </tr>
        <tr>
          <td>Genially</td>
          <td>Interactivité</td>
          <td>Concevoir des énigmes.</td>
        </tr>
        <tr>
          <td>Mentimeter</td>
          <td>Avis et vote</td>
          <td>Lancer un brainstorming.</td>
        </tr>
        <tr>
          <td>Google Docs</td>
          <td>Rédaction collaborative</td>
          <td>Préparer scripts et plans.</td>
        </tr>
      </table>

      <div class="encadre">
        <b>Rôle de l’enseignant :</b>
        choisir l’outil, préparer les ressources, expliquer la consigne, accompagner les étudiants et évaluer les productions.
      </div>
    </section>

    <!-- PAGE 5 -->
    <section class="page" id="dispositif-1" data-page="3">
      <div class="en-tete">
        <div class="rubrique">Dispositif pédagogique n° 1</div>
        <h1>Réserver un hébergement</h1>
        <h2>Scénario : « Trouver et réserver un logement »</h2>
      </div>

      <h3>Tâche finale</h3>
      <p>
        Les étudiants créent, en binôme, une courte vidéo de deux minutes présentant une offre d’hébergement universitaire ou touristique, puis répondent aux questions d’un « client » afin de finaliser une réservation fictive.
      </p>

      <div class="deux-colonnes">
        <div>
          <h3>Niveau et durée</h3>
          <span class="badge">A2 à B1</span>
          <span class="badge">2 séances de 90 min</span>

          <h3>Outils TICE</h3>
          <ul>
            <li>Smartphone ou tablette.</li>
            <li>Canva ou PowerPoint.</li>
            <li>Padlet et Google Forms.</li>
          </ul>
        </div>

        <div class="encadre">
          <h3>Production attendue</h3>
          <p>
            Une affiche numérique, une vidéo ou un dialogue enregistré, ainsi qu’un formulaire de réservation complété.
          </p>
        </div>
      </div>

      <h3>Déroulement</h3>
      <ol>
        <li>Découverte d’une courte vidéo sur un logement.</li>
        <li>Repérage du lexique : <i>chambre, loyer, équipé, disponible, réserver</i>.</li>
        <li>Création d’une annonce et d’un mini-script.</li>
        <li>Enregistrement, publication sur Padlet et échange.</li>
      </ol>

      <div class="consigne">
        <b>Consigne :</b>
        « Vous travaillez pour une agence de location étudiante. Présentez un logement à des étudiants internationaux, puis préparez une conversation avec un client souhaitant réserver. »
      </div>

      <h3>Critères de réussite</h3>
      <p>
        Logement clairement décrit ; prix, localisation, équipement et disponibilité présentés ; vocabulaire approprié ; dialogue compréhensible et interactif.
      </p>
    </section>

    <!-- PAGE 6 -->
    <section class="page" id="dispositif-2" data-page="4">
      <div class="en-tete">
        <div class="rubrique">Dispositif pédagogique n° 2</div>
        <h1>Réaliser un podcast universitaire</h1>
        <h2>Scénario : « Mon campus en français »</h2>
      </div>

      <h3>Tâche finale</h3>
      <p>
        Les étudiants réalisent un podcast de deux à trois minutes afin de présenter un lieu, un service ou une activité de l’université Oran 2 Mohamed Ben Ahmed à des étudiants internationaux.
      </p>

      <div class="deux-colonnes">
        <div>
          <h3>Niveau et durée</h3>
          <span class="badge">B1 à B2</span>
          <span class="badge">2 séances de 90 min</span>
        </div>

        <div>
          <h3>Outils TICE</h3>
          <p>
            Audacity, Vocaroo, Padlet, Google Sites, QR codes et Canva.
          </p>
        </div>
      </div>

      <h3>Déroulement</h3>
      <ol>
        <li>Écoute d’un extrait de podcast.</li>
        <li>Identification de la structure : accroche, présentation, informations et conclusion.</li>
        <li>Choix d’un lieu et recherche d’informations.</li>
        <li>Préparation du script et enregistrement.</li>
        <li>Écoute croisée et autoévaluation.</li>
      </ol>

      <div class="encadre">
        <b>Sujets possibles :</b>
        bibliothèque, restaurant universitaire, service de santé, laboratoire, club culturel ou activité étudiante.
      </div>

      <div class="consigne">
        <b>Consigne :</b>
        « Vous êtes journalistes universitaires. Présentez un lieu important de l’université Oran 2 Mohamed Ben Ahmed à des étudiants internationaux. »
      </div>

      <h3>Critères de réussite</h3>
      <p>
        Durée respectée ; structure claire ; informations exactes et utiles ; expression orale compréhensible ; vocabulaire approprié.
      </p>
    </section>

    <!-- PAGE 7 -->
    <section class="page" id="dispositif-3" data-page="5">
      <div class="en-tete">
        <div class="rubrique">Dispositif pédagogique n° 3</div>
        <h1>Produire une vidéo argumenta
