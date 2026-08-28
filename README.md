<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Looksmax UP</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@500;600;700;800&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --bg: #0d0b13;
    --surface: #171320;
    --surface-2: #1f1a2c;
    --line: #322b45;
    --text: #f2eef9;
    --text-dim: #9c93b3;
    --violet: #7c5cff;
    --violet-dim: #4b3894;
    --steel: #5b7fd6;
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  html{scroll-behavior:smooth;}
  body{
    background:var(--bg);
    color:var(--text);
    font-family:'Inter', sans-serif;
    line-height:1.55;
  }
  a{color:inherit;}
  .wrap{max-width:1080px; margin:0 auto; padding:0 24px;}

  /* NAV */
  header{
    position:sticky; top:0; z-index:50;
    background:rgba(13,11,19,.9);
    backdrop-filter:blur(8px);
    border-bottom:1px solid var(--line);
  }
  nav.wrap{
    display:flex; align-items:center; justify-content:space-between;
    padding:14px 24px;
  }
  .brand{display:flex; align-items:center; gap:10px;}
  .brand img{width:34px; height:34px; border-radius:9px;}
  .brand span{
    font-family:'Sora', sans-serif; font-weight:700; font-size:18px;
    letter-spacing:.02em;
  }
  .brand b{color:var(--violet);}
  .navlinks{display:flex; gap:26px; font-size:14px; color:var(--text-dim);}
  .navlinks .navbtn{background:none; border:none; padding:0; font-family:'Inter',sans-serif; font-size:14px; color:var(--text-dim); text-decoration:none; transition:color .2s; cursor:pointer;}
  .navlinks .navbtn:hover{color:var(--text);}
  .navbtn:focus-visible, .btn:focus-visible{outline:2px solid var(--violet); outline-offset:3px; border-radius:4px;}
  .btn{cursor:pointer; font-family:'Inter',sans-serif;}

  /* HERO */
  .hero{
    padding:90px 24px 70px;
    text-align:center;
    background:
      radial-gradient(ellipse 700px 400px at 50% -10%, rgba(124,92,255,.18), transparent 70%);
    border-bottom:1px solid var(--line);
  }
  .eyebrow{
    display:inline-block;
    font-size:12px; letter-spacing:.16em; text-transform:uppercase;
    color:var(--violet); font-weight:600; margin-bottom:18px;
  }
  h1.display{
    font-family:'Sora', sans-serif; font-weight:800;
    font-size:clamp(34px,6vw,58px);
    letter-spacing:-.01em;
    background:linear-gradient(180deg,#f2eef9 20%, #b9a9f7 100%);
    -webkit-background-clip:text; background-clip:text; color:transparent;
    line-height:1.05;
  }
  .hero p{
    max-width:520px; margin:20px auto 0;
    color:var(--text-dim); font-size:16px;
  }
  .hero-cta{
    margin-top:34px; display:flex; gap:14px; justify-content:center; flex-wrap:wrap;
  }
  .btn{
    display:inline-block; padding:13px 26px; border-radius:12px;
    font-weight:600; font-size:14.5px; text-decoration:none;
    transition:transform .15s ease;
  }
  .btn:hover{transform:translateY(-2px);}
  .btn-primary{background:linear-gradient(120deg,var(--violet),var(--steel)); color:#0d0b13;}
  .btn-ghost{border:1px solid var(--line); color:var(--text);}

  /* MOUNTAIN DIVIDER — signature motif echoing the logo's climb-to-arrow */
  .divider{
    height:64px; margin:0 auto; max-width:1080px;
    display:flex; align-items:center; justify-content:center;
  }
  .divider svg{opacity:.55;}

  /* SECTION SHELL */
  section.block{padding:72px 24px;}
  section.block:nth-of-type(even){background:var(--surface);}
  .block-head{max-width:640px; margin:0 auto 42px; text-align:center;}
  .block-tag{
    font-size:11.5px; letter-spacing:.14em; text-transform:uppercase;
    color:var(--steel); font-weight:600; margin-bottom:10px;
  }
  .block-title{
    font-family:'Sora', sans-serif; font-weight:700; font-size:clamp(24px,3.4vw,32px);
  }
  .block-sub{color:var(--text-dim); margin-top:10px; font-size:15px;}

  /* CARD GRID */
  .grid{
    display:grid; gap:16px; max-width:1080px; margin:0 auto;
    grid-template-columns:repeat(auto-fit, minmax(220px,1fr));
  }
  .card{
    background:var(--surface-2); border:1px solid var(--line); border-radius:16px;
    padding:20px;
  }
  .card .ic{
    width:42px; height:42px; border-radius:11px;
    background:linear-gradient(135deg, var(--violet-dim), var(--surface-2));
    display:flex; align-items:center; justify-content:center;
    font-size:19px; margin-bottom:14px;
  }
  .card h3{font-size:15.5px; font-weight:600; margin-bottom:6px;}
  .card p{font-size:13.5px; color:var(--text-dim);}
  .card .note{
    display:block; margin-top:10px; font-size:11.5px; color:#c9a94a;
    border-top:1px solid var(--line); padding-top:8px;
  }

  /* TIKTOK */
  .tiktok-row{display:flex; gap:18px; justify-content:center; flex-wrap:wrap;}
  .tt-card{
    display:flex; align-items:center; gap:14px;
    background:var(--surface-2); border:1px solid var(--line);
    border-radius:16px; padding:16px 22px; text-decoration:none;
    min-width:230px;
  }
  .tt-card:hover{border-color:var(--violet);}
  .tt-icon{
    width:44px; height:44px; border-radius:12px; background:#000;
    display:flex; align-items:center; justify-content:center; font-size:20px;
  }
  .tt-name{font-weight:600; font-size:14.5px;}
  .tt-sub{font-size:12px; color:var(--text-dim);}

  /* RANKING (content, not faces) */
  .rank-list{max-width:620px; margin:0 auto; display:flex; flex-direction:column; gap:10px;}
  .rank-item{
    display:flex; align-items:center; gap:14px;
    background:var(--surface-2); border:1px solid var(--line);
    border-radius:14px; padding:14px 16px;
  }
  .rank-pos{
    font-family:'Sora', sans-serif; font-weight:700; color:var(--violet);
    width:26px; text-align:center; font-size:15px;
  }
  .rank-body{flex:1;}
  .rank-body h4{font-size:14px; font-weight:600;}
  .rank-body span{font-size:12px; color:var(--text-dim);}
  .rank-votes{display:flex; align-items:center; gap:8px;}
  .vbtn{
    width:30px; height:30px; border-radius:8px; border:1px solid var(--line);
    background:transparent; color:var(--text); cursor:pointer; font-size:14px;
  }
  .vbtn:hover{border-color:var(--violet);}
  .vscore{font-family:'Sora', sans-serif; font-weight:700; font-size:14px; min-width:26px; text-align:center;}

  /* COMMUNITY */
  .community{
    max-width:640px; margin:0 auto;
    background:var(--surface-2); border:1px solid var(--line); border-radius:18px;
    padding:28px;
  }
  .community h3{font-family:'Sora', sans-serif; font-size:19px; margin-bottom:8px;}
  .community p{color:var(--text-dim); font-size:14px; margin-bottom:20px;}
  .field{margin-bottom:14px;}
  .field label{display:block; font-size:12.5px; color:var(--text-dim); margin-bottom:6px;}
  .field input, .field textarea, .field select{
    width:100%; background:var(--bg); border:1px solid var(--line); border-radius:10px;
    padding:11px 13px; color:var(--text); font-family:'Inter',sans-serif; font-size:14px;
  }
  .field textarea{resize:vertical; min-height:90px;}
  .submit{
    width:100%; padding:13px; border:none; border-radius:12px;
    background:linear-gradient(120deg,var(--violet),var(--steel));
    color:#0d0b13; font-weight:700; font-size:14.5px; cursor:pointer;
  }
  .confirm{
    display:none; margin-top:14px; padding:12px 14px; border-radius:10px;
    background:rgba(124,92,255,.12); border:1px solid var(--violet-dim);
    font-size:13px; color:var(--text);
  }

  footer{
    padding:34px 24px; text-align:center; color:var(--text-dim); font-size:12.5px;
    border-top:1px solid var(--line);
  }
  footer a{color:var(--violet); text-decoration:none;}

  @media (max-width:640px){
    .navlinks{display:none;}
  }
</style>
</head>
<body>

<header>
  <nav class="wrap">
    <div class="brand">
      <img src="looksmax-logo.png" alt="Logo Looksmax UP">
      <span>Looksmax <b>UP</b></span>
    </div>
    <div class="navlinks">
      <button type="button" class="navbtn" data-scroll="alimentation">Alimentation</button>
      <button type="button" class="navbtn" data-scroll="muscu">Muscu</button>
      <button type="button" class="navbtn" data-scroll="visage">Visage</button>
      <button type="button" class="navbtn" data-scroll="parfum">Parfum</button>
      <button type="button" class="navbtn" data-scroll="sommeil">Sommeil</button>
      <button type="button" class="navbtn" data-scroll="communaute">Communauté</button>
    </div>
    <button type="button" class="btn btn-ghost" data-scroll="communaute" style="padding:9px 18px; font-size:13px;">Contact</button>
  </nav>
</header>

<section class="hero">
  <div class="eyebrow">Discipline · Amélioration · Version supérieure</div>
  <h1 class="display">Deviens ta<br>meilleure version</h1>
  <p>Alimentation, muscu, peau, parfum, sommeil — des conseils concrets pour progresser, et une communauté pour en parler.</p>
  <div class="hero-cta">
    <button type="button" class="btn btn-primary" data-scroll="communaute">Poser une question</button>
    <button type="button" class="btn btn-ghost" data-scroll="tiktok">Suivre sur TikTok</button>
  </div>
</section>

<div class="divider">
  <svg width="220" height="40" viewBox="0 0 220 40" fill="none">
    <polyline points="0,32 40,32 60,10 80,24 105,4 130,20 155,8 220,8" stroke="url(#g)" stroke-width="2.5" fill="none" stroke-linecap="round" stroke-linejoin="round"/>
    <path d="M205,3 L220,8 L207,15" stroke="url(#g)" stroke-width="2.5" fill="none" stroke-linecap="round" stroke-linejoin="round"/>
    <defs><linearGradient id="g" x1="0" y1="0" x2="220" y2="0">
      <stop offset="0%" stop-color="#7c5cff"/><stop offset="100%" stop-color="#5b7fd6"/>
    </linearGradient></defs>
  </svg>
</div>

<!-- TIKTOK -->
<section class="block" id="tiktok">
  <div class="block-head">
    <div class="block-tag">Créateurs</div>
    <div class="block-title">Suis le contenu Looksmax UP</div>
    <p class="block-sub">Clique sur un compte pour voir les conseils en vidéo.</p>
  </div>
  <div class="tiktok-row">
    <a class="tt-card" href="https://www.tiktok.com/@adam_mrc7" target="_blank" rel="noopener">
      <div class="tt-icon">🎵</div>
      <div><div class="tt-name">@adam_mrc7</div><div class="tt-sub">TikTok</div></div>
    </a>
    <a class="tt-card" href="https://www.tiktok.com/@louis_nrm" target="_blank" rel="noopener">
      <div class="tt-icon">🎵</div>
      <div><div class="tt-name">@louis_nrm</div><div class="tt-sub">TikTok</div></div>
    </a>
  </div>
</section>

<!-- ALIMENTATION -->
<section class="block" id="alimentation">
  <div class="block-head">
    <div class="block-tag">Alimentation</div>
    <div class="block-title">Manger pour progresser</div>
    <p class="block-sub">Des aliments denses en nutriments à privilégier au quotidien.</p>
  </div>
  <div class="grid">
    <div class="card"><div class="ic">🥩</div><h3>Viande & foie</h3><p>La viande rouge et le foie apportent des protéines complètes, du fer facilement assimilable et de la vitamine B12, trois éléments clés pour la récupération musculaire, l'énergie quotidienne et la production de globules rouges. Le foie en particulier est l'un des aliments les plus denses en nutriments qui existent : vitamine A, cuivre, B12 en grande quantité. Deux à trois portions de viande par semaine et un peu de foie une fois par semaine suffisent pour en tirer les bénéfices sans excès.</p></div>
    <div class="card"><div class="ic">🍯</div><h3>Miel</h3><p>Le miel est une source d'énergie rapide, utile avant un entraînement, et il contient de petites quantités d'antioxydants et de composés antibactériens naturels. Une cuillère dans une boisson ou sur un fruit le matin peut remplacer un sucre raffiné. Un miel brut de bonne qualité conserve davantage de ces composés qu'un miel très transformé.</p></div>
    <div class="card"><div class="ic">🧀</div><h3>Fromage & lait</h3><p>Les produits laitiers apportent du calcium pour les os, des protéines de bonne qualité et parfois des probiotiques utiles à la digestion (yaourts, fromages affinés). Ils peuvent être consommés quotidiennement en quantité raisonnable, en accompagnement d'un repas ou en collation. Le lait et le fromage crus, quand ils viennent d'une source fiable, ont un goût et un profil nutritionnel souvent jugés supérieurs à la version pasteurisée — sache simplement que le cru comporte un risque infectieux réel (listeria, salmonelle) que la pasteurisation supprime.</p></div>
    <div class="card"><div class="ic">🥔</div><h3>Pommes de terre</h3><p>Souvent sous-estimée, la pomme de terre est une excellente source de glucides complexes, de vitamine C et surtout de potassium — elle en contient même plus qu'une banane. Cuite à l'eau ou au four avec la peau, c'est une base énergétique simple et peu coûteuse avant ou après l'entraînement.</p></div>
    <div class="card"><div class="ic">🍌</div><h3>Fruits & bananes</h3><p>Les fruits apportent des vitamines, des fibres et des sucres naturels qui donnent de l'énergie sans le pic brutal des sucres raffinés. La banane en particulier est riche en potassium et en vitamine B6, pratique en collation avant le sport ou pour limiter les crampes.</p></div>
    <div class="card"><div class="ic">🥥</div><h3>Eau de coco</h3><p>Naturellement riche en potassium et en électrolytes, l'eau de coco aide à réhydrater efficacement après une séance de sport, surtout en cas de forte transpiration. Elle est aussi souvent utilisée pour réduire la sensation de ballonnement grâce à son effet légèrement diurétique et sa richesse en minéraux.</p></div>
    <div class="card"><div class="ic">🥚</div><h3>Œufs</h3><p>L'œuf est l'un des aliments les plus complets qui existent : protéines de très haute qualité, choline (bonne pour le cerveau), vitamine D et bons gras dans le jaune. Il peut être consommé quasiment tous les jours sans souci pour la majorité des gens.</p></div>
    <div class="card"><div class="ic">🐟</div><h3>Poisson gras</h3><p>Saumon, maquereau ou sardines apportent des oméga-3, essentiels pour la récupération, l'inflammation et même la qualité de la peau. Deux portions par semaine sont recommandées par la plupart des nutritionnistes.</p></div>
    <div class="card"><div class="ic">🫒</div><h3>Bons gras</h3><p>Huile d'olive, avocat et oléagineux (amandes, noix) apportent des graisses insaturées qui soutiennent la production hormonale, notamment la testostérone. Ce sont des graisses à privilégier par rapport aux huiles très raffinées.</p></div>
    <div class="card"><div class="ic">🧂</div><h3>Sel & électrolytes</h3><p>Contrairement à une idée reçue, le sel n'est pas l'ennemi quand on transpire beaucoup (sport, chaleur) : sodium, potassium et magnésium doivent être renouvelés pour éviter fatigue et crampes. L'important est l'équilibre, pas la suppression totale.</p></div>
    <div class="card"><div class="ic">💧</div><h3>Hydratation</h3><p>L'eau reste la base absolue de tout : elle conditionne la qualité de la peau, la digestion, la concentration et la récupération musculaire. Vise environ 1,5 à 2 litres par jour, plus en cas d'entraînement intense ou de forte chaleur.</p></div>
  </div>
</section>

<!-- MUSCU -->
<section class="block" id="muscu">
  <div class="block-head">
    <div class="block-tag">Musculation</div>
    <div class="block-title">Prendre du muscle intelligemment</div>
    <p class="block-sub">Les bases qui comptent avant les compléments.</p>
  </div>
  <div class="grid">
    <div class="card"><div class="ic">🏋️</div><h3>Régularité</h3><p>Rien ne remplace la constance : 3 à 4 séances par semaine, réparties sur l'ensemble des groupes musculaires, avec une charge qui augmente progressivement (surcharge progressive), donnent de meilleurs résultats sur un an que n'importe quel complément. La progression compte plus que l'intensité d'une seule séance.</p></div>
    <div class="card"><div class="ic">🥚</div><h3>Protéines</h3><p>Vise un apport réparti sur 3 à 4 repas dans la journée plutôt que tout d'un coup le soir — le corps utilise mieux les protéines quand elles arrivent régulièrement. Viande, œufs, poisson, laitages et légumineuses couvrent largement les besoins pour la plupart des pratiquants.</p></div>
    <div class="card"><div class="ic">💊</div><h3>Créatine</h3><p>C'est le complément le plus étudié scientifiquement pour la force et la prise de muscle, avec un excellent profil de sécurité sur le long terme. Elle aide à reconstituer l'énergie rapide des muscles pendant l'effort, ce qui permet de pousser un peu plus lourd ou un peu plus longtemps.</p></div>
    <div class="card"><div class="ic">🐟</div><h3>Oméga-3 & vitamine D</h3><p>Utiles en complément si l'alimentation manque de poisson gras ou si l'exposition au soleil est limitée (hiver, travail en intérieur). La vitamine D joue un rôle dans la force musculaire et l'immunité — vérifie toujours les dosages indiqués sur l'emballage du produit.</p></div>
    <div class="card"><div class="ic">😴</div><h3>Récupération</h3><p>Le muscle ne se construit pas pendant la séance mais pendant le repos qui suit. Laisser 48h entre deux séances qui sollicitent le même groupe musculaire, et bien dormir, sont aussi importants que l'entraînement lui-même.</p></div>
    <div class="card"><div class="ic">📈</div><h3>Suivre sa progression</h3><p>Noter les charges et les répétitions à chaque séance permet de voir objectivement si on progresse, plutôt que de se fier uniquement au miroir. Un carnet ou une appli de suivi suffit.</p></div>
    <div class="card"><div class="ic">🤸</div><h3>Échauffement & mobilité</h3><p>5 à 10 minutes d'échauffement articulaire avant de charger lourd réduisent le risque de blessure et améliorent la qualité d'exécution des mouvements. La mobilité des épaules et des hanches est souvent le point faible à travailler.</p></div>
    <div class="card"><div class="ic">🧂</div><h3>Magnésium & zinc</h3><p>Ces deux minéraux interviennent dans la récupération musculaire et la production hormonale. Une carence, fréquente chez les sportifs qui transpirent beaucoup, peut se traduire par fatigue et crampes.</p></div>
  </div>
</section>

<!-- VISAGE -->
<section class="block" id="visage">
  <div class="block-head">
    <div class="block-tag">Visage</div>
    <div class="block-title">Mâchoire, posture & peau</div>
    <p class="block-sub">Des habitudes simples plutôt que des produits industriels.</p>
  </div>
  <div class="grid">
    <div class="card"><div class="ic">🦴</div><h3>Mâchoire (mewing)</h3><p>Le "mewing" consiste à placer la langue à plat contre le palais en permanence, bouche fermée, plutôt qu'au fond de la bouche ou contre les dents du bas. La communauté looksmaxxing considère que maintenu sur le long terme, ça peut influencer légèrement la posture de la mâchoire.</p></div>
    <div class="card"><div class="ic">💪</div><h3>Neck curl</h3><p>Allongé sur le dos, bord du lit, tête dans le vide : relève le menton vers la poitrine en contractant les muscles avant du cou, redescends lentement. 3 séries de 15-20 répétitions, 3 fois par semaine. Ça muscle le cou et peut affiner visuellement la zone sous la mâchoire (double menton).</p></div>
    <div class="card"><div class="ic">🦷</div><h3>Mastic gum / chewing intensif</h3><p>Mâcher un chewing-gum dur (type mastic gum) 15-20 minutes par jour sollicite fortement les muscles masséters (mâchoire). Certains rapportent un effet sur le volume de la mâchoire à long terme, mais attention à ne pas en abuser : un excès peut fatiguer l'articulation de la mâchoire (ATM).</p></div>
    <div class="card"><div class="ic">😬</div><h3>Face pulling / jawline flex</h3><p>Exercice qui consiste à serrer volontairement la mâchoire tout en tirant les coins de la bouche vers le bas (comme une grimace), pour contracter les masséters. Quelques séries de 10-20 secondes par jour, plutôt en complément d'une bonne posture générale que comme solution isolée.</p></div>
    <div class="card"><div class="ic">🧍</div><h3>Posture</h3><p>Épaules basses et relâchées, dos droit sans être rigide, menton parallèle au sol : une bonne posture</h3><p>Épaules basses et relâchées, dos droit sans être rigide, menton parallèle au sol : une bonne posture change immédiatement la perception de la carrure et du visage, souvent plus que n'importe quel autre changement. Elle s'entretient avec des étirements réguliers du dos et des épaules.</p></div>
    <div class="card"><div class="ic">✨</div><h3>Peau minimaliste</h3><p>Eau, sommeil suffisant, alimentation équilibrée et protection solaire quotidienne font l'essentiel du travail sur le long terme — bien plus que l'accumulation de produits. La peau reflète surtout l'état général du corps.</p></div>
    <div class="card"><div class="ic">🚿</div><h3>Hygiène de base</h3><p>Un nettoyage à l'eau tiède matin et soir suffit pour la majorité des peaux, sans les agresser avec des produits trop décapants. Se laver le visage après le sport limite aussi l'accumulation de sueur qui peut boucher les pores.</p></div>
    <div class="card"><div class="ic">☀️</div><h3>Protection solaire</h3><p>C'est probablement le geste le plus sous-estimé pour la peau : le soleil est la première cause de vieillissement cutané prématuré (rides, taches). Une protection quotidienne, même légère, ralentit ce phénomène sur des années.</p></div>
    <div class="card"><div class="ic">💇</div><h3>Cheveux & coiffure</h3><p>Une coupe adaptée à la forme du visage change souvent plus la perception générale qu'on ne le pense. Un cuir chevelu propre et bien entretenu favorise aussi des cheveux en meilleure santé visuellement.</p></div>
    <div class="card"><div class="ic">🦷</div><h3>Sourire & dents</h3><p>Un brossage rigoureux deux fois par jour et un détartrage régulier chez le dentiste gardent le sourire net, un élément du visage qu'on remarque énormément au premier regard.</p></div>
    <div class="card"><div class="ic">👁️</div><h3>Sourcils</h3><p>Un entretien simple (retirer les poils isolés qui débordent) suffit à structurer le regard sans donner un effet trop travaillé.</p></div>
    <div class="card"><div class="ic">🧊</div><h3>Gua sha / roller glacé</h3><p>Passer un gua sha ou un rouleau glacé sur le visage le matin peut réduire temporairement les poches et donner un contour plus défini pendant quelques heures — un effet cosmétique ponctuel, pas une transformation permanente.</p></div>
  </div>
</section>

<!-- PARFUM -->
<section class="block" id="parfum">
  <div class="block-head">
    <div class="block-tag">Parfum</div>
    <div class="block-title">Se parfumer intelligemment</div>
    <p class="block-sub">Une odeur qu'on remarque sans qu'elle envahisse.</p>
  </div>
  <div class="grid">
    <div class="card"><div class="ic">🎯</div><h3>Points de pulsation</h3><p>Vaporise sur le cou, les poignets et le torse : ce sont des zones où le sang circule près de la peau, ce qui diffuse le parfum toute la journée grâce à la chaleur corporelle. Éviter de frotter les poignets après vaporisation, ça casse les molécules du parfum.</p></div>
    <div class="card"><div class="ic">🧴</div><h3>Peau hydratée</h3><p>Le parfum tient nettement mieux et plus longtemps sur une peau hydratée que sur une peau sèche, car les molécules s'accrochent mieux à une surface grasse/hydratée. Une crème neutre avant le parfum peut prolonger sa tenue.</p></div>
    <div class="card"><div class="ic">🌗</div><h3>Selon la saison</h3><p>Les notes fraîches (agrumes, aromatiques, marines) fonctionnent mieux l'été car elles sont plus légères, tandis que les notes boisées, épicées ou ambrées tiennent mieux le froid et sont perçues plus intensément en hiver.</p></div>
    <div class="card"><div class="ic">⚖️</div><h3>Dosage</h3><p>2 à 4 vaporisations suffisent largement : l'objectif est qu'on sente le parfum de près (en discutant, en s'approchant), pas à 3 mètres. Un excès donne souvent l'effet inverse de celui recherché.</p></div>
    <div class="card"><div class="ic">🗄️</div><h3>Stockage</h3><p>Garde tes parfums à l'abri de la lumière directe et de la chaleur (pas sur le rebord d'une fenêtre ou dans la salle de bain) — la lumière et les variations de température dégradent les molécules plus vite.</p></div>
    <div class="card"><div class="ic">🎭</div><h3>Selon l'occasion</h3><p>Un parfum plus frais et léger pour la journée/le travail, un parfum plus intense et chaud pour le soir : adapter le parfum au contexte évite d'être soit trop discret, soit envahissant.</p></div>
  </div>
</section>

<!-- SOMMEIL -->
<section class="block" id="sommeil">
  <div class="block-head">
    <div class="block-tag">Sommeil</div>
    <div class="block-title">Bien dormir pour progresser</div>
    <p class="block-sub">La récupération compte autant que l'effort.</p>
  </div>
  <div class="grid">
    <div class="card"><div class="ic">🌙</div><h3>Horaires fixes</h3><p>Se coucher et se lever à peu près à la même heure tous les jours, week-end compris, règle l'horloge interne et améliore nettement la qualité du sommeil sur la durée — bien plus que dormir davantage un jour pour compenser un manque de sommeil un autre jour.</p></div>
    <div class="card"><div class="ic">📵</div><h3>Écrans</h3><p>Réduis les écrans 30 à 60 minutes avant de dormir : la lumière bleue retarde la production de mélatonine, l'hormone du sommeil. Si c'est difficile, un mode "nuit" avec filtre orange limite un peu l'effet.</p></div>
    <div class="card"><div class="ic">🌡️</div><h3>Chambre fraîche</h3><p>Une pièce autour de 18-19°C favorise un sommeil plus profond, car la température du corps doit légèrement baisser pour s'endormir efficacement. Une pièce trop chaude est une des causes les plus fréquentes de sommeil agité.</p></div>
    <div class="card"><div class="ic">☀️</div><h3>Lumière du matin</h3><p>S'exposer à la lumière naturelle dès le réveil (fenêtre ouverte, sortie dehors) aide à synchroniser l'horloge interne et améliore la qualité du sommeil la nuit suivante.</p></div>
    <div class="card"><div class="ic">☕</div><h3>Caféine</h3><p>La caféine a une demi-vie longue : évite café, thé et boissons énergisantes après 14h-15h si tu es sensible, car des traces peuvent encore perturber l'endormissement 8 à 10h plus tard.</p></div>
    <div class="card"><div class="ic">📖</div><h3>Rituel du soir</h3><p>Répéter les mêmes gestes chaque soir avant de dormir (lecture, étirements légers, lumière tamisée) envoie un signal clair au cerveau qu'il est temps de ralentir.</p></div>
    <div class="card"><div class="ic">🏃</div><h3>Activité physique</h3><p>L'exercice régulier améliore la qualité du sommeil profond, mais évite les séances très intenses juste avant le coucher, qui peuvent au contraire retarder l'endormissement.</p></div>
    <div class="card"><div class="ic">🧘</div><h3>Gérer le stress</h3><p>Quelques minutes de respiration lente ou d'écriture rapide des pensées qui tournent en boucle avant de se coucher peuvent réduire le temps d'endormissement lié au stress mental.</p></div>
  </div>
</section>

<!-- COMMUNAUTE / FORUM -->
<section class="block" id="communaute">
  <div class="block-head">
    <div class="block-tag">Communauté</div>
    <div class="block-title">Conseils Ascend</div>
  </div>
  <div class="community">
    <h3>Poser une question</h3>
    <form id="contactForm">
      <div class="field">
        <label for="cname">Ton prénom</label>
        <input type="text" id="cname" required>
      </div>
      <div class="field">
        <label for="ctopic">Sujet</label>
        <select id="ctopic">
          <option>Alimentation</option>
          <option>Musculation</option>
          <option>Visage / peau</option>
          <option>Parfum</option>
          <option>Sommeil</option>
          <option>Autre</option>
        </select>
      </div>
      <div class="field">
        <label for="cmsg">Ton message</label>
        <textarea id="cmsg" required></textarea>
      </div>
      <button type="submit" class="submit">Publier</button>
    </form>
  </div>

  <div class="rank-list" id="forumList" style="margin-top:24px;"></div>
</section>

<footer>
  Looksmax UP · <a href="https://www.tiktok.com/@adam_mrc7" target="_blank" rel="noopener">@adam_mrc7</a> & <a href="https://www.tiktok.com/@louis_nrm" target="_blank" rel="noopener">@louis_nrm</a> sur TikTok · <a href="mailto:looksmaxup.support@gmail.com">looksmaxup.support@gmail.com</a>
</footer>

<script>
  document.querySelectorAll('[data-scroll]').forEach(el=>{
    el.addEventListener('click', ()=>{
      const target = document.getElementById(el.dataset.scroll);
      if(target){ target.scrollIntoView({behavior:'smooth', block:'start'}); }
    });
  });

  // Forum state (in memory for this session — a real backend is needed to persist across visitors/visits)
  const posts = [];
  const forumList = document.getElementById('forumList');

  function renderForum(){
    forumList.innerHTML = '';
    posts.slice().reverse().forEach((post, revIdx) => {
      const idx = posts.length - 1 - revIdx;
      const item = document.createElement('div');
      item.className = 'rank-item';
      item.style.flexDirection = 'column';
      item.style.alignItems = 'stretch';
      item.innerHTML = `
        <div class="rank-body">
          <h4>${escapeHtml(post.name)} <span style="font-weight:400;color:var(--text-dim);">· ${escapeHtml(post.topic)}</span></h4>
          <p style="margin-top:4px; font-size:13.5px; color:var(--text);">${escapeHtml(post.message)}</p>
        </div>
        <div class="replies" style="margin-top:10px; display:flex; flex-direction:column; gap:8px;"></div>
        <button type="button" class="btn btn-ghost replyToggle" style="margin-top:10px; padding:7px 14px; font-size:12.5px; align-self:flex-start;">Répondre</button>
        <div class="replyForm" style="display:none; margin-top:10px; gap:8px; flex-direction:column;">
          <input type="text" class="replyInput" placeholder="Ta réponse..." style="background:var(--bg); border:1px solid var(--line); border-radius:8px; padding:9px 11px; color:var(--text); font-family:'Inter',sans-serif; font-size:13.5px;">
          <button type="button" class="submit replySubmit" style="padding:9px;">Envoyer la réponse</button>
        </div>
      `;
      const repliesEl = item.querySelector('.replies');
      post.replies.forEach(r => {
        const rEl = document.createElement('div');
        rEl.style.cssText = 'background:var(--bg); border:1px solid var(--line); border-radius:10px; padding:8px 12px; font-size:13px;';
        rEl.textContent = r;
        repliesEl.appendChild(rEl);
      });
      const toggleBtn = item.querySelector('.replyToggle');
      const replyForm = item.querySelector('.replyForm');
      toggleBtn.addEventListener('click', ()=>{
        replyForm.style.display = replyForm.style.display === 'none' ? 'flex' : 'none';
      });
      item.querySelector('.replySubmit').addEventListener('click', ()=>{
        const input = item.querySelector('.replyInput');
        if(input.value.trim()){
          posts[idx].replies.push(input.value.trim());
          renderForum();
        }
      });
      forumList.appendChild(item);
    });
  }

  function escapeHtml(str){
    const d = document.createElement('div');
    d.textContent = str;
    return d.innerHTML;
  }

  document.getElementById('contactForm').addEventListener('submit', function(e){
    e.preventDefault();
    const name = document.getElementById('cname').value.trim();
    const topic = document.getElementById('ctopic').value;
    const message = document.getElementById('cmsg').value.trim();
    if(name && message){
      posts.push({ name, topic, message, replies: [] });
      renderForum();
      this.reset();
    }
  });
</script>

</body>
</html>
