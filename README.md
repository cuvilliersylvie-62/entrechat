<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="robots" content="noindex, nofollow">
<title>Entrechat – Mes premiers pas en boutique</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Outfit:wght@500;700;800&family=Nunito:wght@500;700;800&display=swap" rel="stylesheet">
<style>
/* VOICE: plateforme de scénario pour élèves de 2de MRC, chaleureuse et claire, supports aérés
   IDEA: le carnet de stage d'une petite boutique de mode cosy, onglets comme des intercalaires
   PICTURE: bandeau de mission avec grand numéro coloré par pôle, cartes de missions
   COLOUR and TYPE: prune profond, caramel, sauge ; Outfit + Nunito
   LAYOUT: barre de navigation, page centrée 1100px, onglets de mission */
:root{color-scheme:light;--plum:#5b2a4e;--plum2:#3e1c36;--car:#d98e48;--sage:#5f9a78;--rose:#c95b7c;--bg:#fbf7f4;--card:#fff;--ink:#2a1f27;--mute:#6f6470;--line:#eadfe2;--ok:#2f9a62;--ko:#cf3f4f;--p1:#c95b7c;--p2:#d98e48;--p3:#5f9a78}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--bg);color:var(--ink);font:17px/1.6 Nunito,system-ui,sans-serif;overflow-x:clip}
h1,h2,h3,h4{font-family:Outfit,Nunito,sans-serif;line-height:1.1;margin:0 0 .4em;text-wrap:balance}
h1{font-size:clamp(34px,5vw,54px)}h2{font-size:clamp(26px,3.4vw,36px)}h3{font-size:21px}h4{font-size:18px}
a{color:var(--plum)}
button,input,textarea,select{font:inherit}
button{cursor:pointer;border:0;border-radius:12px;min-height:44px;padding:9px 18px;font-weight:800}
button:focus-visible,input:focus-visible,textarea:focus-visible,select:focus-visible,a:focus-visible{outline:3px solid var(--car);outline-offset:2px}
.nav{position:sticky;top:0;z-index:10;background:#fffffff2;backdrop-filter:blur(6px);border-bottom:1px solid var(--line);display:flex;align-items:center;gap:6px;padding:8px max(3vw,12px);overflow-x:auto}
.brand{font:800 22px Outfit;color:var(--plum);margin-right:10px;white-space:nowrap}
.brand i{font-style:normal;color:var(--car)}
.nav a{flex:none;text-decoration:none;color:var(--mute);font-weight:800;padding:8px 12px;border-radius:999px;font-size:15px}
.nav a.on{background:var(--plum);color:#fff}
.ring{margin-left:auto;flex:none;display:flex;align-items:center;gap:6px;font-weight:800;color:var(--plum);font-size:14px}
.wrap{max-width:1100px;margin:0 auto;padding:28px max(4vw,16px) 60px}
.btn{background:var(--plum);color:#fff}.btn:hover{background:var(--plum2)}
.btn2{background:var(--car);color:#fff}
.btn3{background:#fff;border:2px solid var(--line);color:var(--ink)}
.card{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:20px 22px}
.grid2{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:18px}
.hero{display:grid;grid-template-columns:minmax(0,1.1fr) minmax(0,1fr);gap:34px;align-items:center}
.tag{display:inline-block;background:#f3e6ea;color:var(--plum);border-radius:999px;padding:4px 14px;font-weight:800;font-size:14px;margin:0 6px 6px 0}
.tag.dark{background:var(--plum);color:#fff}
.lead{font-size:19px;color:#4a3d47}
.ribbon{display:inline-block;background:var(--rose);color:#fff;font:800 22px Outfit;padding:8px 18px;border-radius:10px;transform:rotate(-2deg);box-shadow:4px 4px 0 var(--plum2);margin:6px 0 16px}
.field{display:flex;gap:10px;flex-wrap:wrap;margin-top:14px}
input[type=text],textarea,select{width:100%;border:2px solid var(--line);border-radius:12px;padding:10px 12px;background:#fff;color:var(--ink);font-size:16px}
textarea{resize:vertical;min-height:84px}
.field input{flex:1 1 220px}
.shop{width:100%;height:auto;display:block}
.mhead{border-radius:22px;padding:26px 28px;display:grid;grid-template-columns:auto minmax(0,1fr);gap:22px;align-items:center;margin-bottom:18px}
.mhead .num{font:800 110px/0.9 Outfit}
.mhead small{font-weight:800;letter-spacing:.08em;color:var(--mute);font-size:13px}
.pole1{background:#f9e5eb}.pole1 .num{color:var(--p1)}
.pole2{background:#fbeedf}.pole2 .num{color:var(--p2)}
.pole3{background:#e3f1e8}.pole3 .num{color:var(--p3)}
.tabs{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:18px}
.tabs button{background:#fff;border:2px solid var(--line);color:var(--ink)}
.tabs button.on{background:var(--plum);border-color:var(--plum);color:#fff}
.tabs button .d{display:inline-block;width:9px;height:9px;border-radius:50%;background:var(--ok);margin-left:6px;vertical-align:middle}
.alert{background:#fde9ee;border-left:6px solid var(--rose);border-radius:12px;padding:12px 16px;margin-bottom:16px}
.ico{display:inline-grid;place-items:center;width:36px;height:36px;border-radius:10px;background:#f3e6ea;color:var(--plum);font-weight:800;margin-right:8px}
ul.check{list-style:none;padding:0;margin:0}
ul.check li{padding:4px 0 4px 30px;position:relative}
ul.check li:before{content:"✓";position:absolute;left:0;top:4px;width:22px;height:22px;border-radius:50%;background:var(--rose);color:#fff;font-size:13px;display:grid;place-items:center;font-weight:800}
.todo label{display:flex;gap:12px;align-items:flex-start;padding:10px 12px;border:1px solid var(--line);border-radius:12px;margin:8px 0;background:#fff;cursor:pointer}
.todo input{width:22px;height:22px;margin-top:2px;flex:none;accent-color:var(--plum)}
.res{border-left:6px solid var(--car)}
.res h3 .r{color:var(--car);margin-right:8px}
table{width:100%;border-collapse:collapse;font-size:16px}
th,td{border:1px solid var(--line);padding:8px 10px;text-align:left;vertical-align:top}
th{background:#f6eef1}
.blk{margin-bottom:22px}
.it{display:grid;grid-template-columns:minmax(0,1.3fr) minmax(0,1fr);gap:12px;align-items:center;padding:10px 12px;border:2px solid var(--line);border-radius:12px;margin:8px 0;background:#fff}
.it.ok,.q.ok,.order li.ok{border-color:var(--ok);background:#effaf3}.it.ko,.q.ko,.order li.ko{border-color:var(--ko);background:#fff1f2}
.q{border:2px solid var(--line);border-radius:14px;padding:12px 16px;margin:10px 0;background:#fff}
.q p{margin:0 0 8px;font-weight:800}
.opt{display:flex;gap:10px;align-items:flex-start;padding:6px 8px;border-radius:10px;cursor:pointer}
.opt:hover{background:#f8f1f3}
.opt input{width:20px;height:20px;margin-top:3px;flex:none;accent-color:var(--plum)}
.pool{display:flex;flex-wrap:wrap;gap:8px;margin:10px 0}
.pool button{background:#fff;border:2px dashed var(--car);color:var(--ink);font-weight:700;text-align:left}
.pool button:disabled{opacity:.25}
.order{list-style:none;padding:0;margin:0;display:grid;gap:8px}
.order li{border:2px solid var(--line);border-radius:12px;min-height:50px;display:flex;align-items:center;gap:10px;padding:8px 12px;background:#fff;font-weight:700}
.nb{display:inline-grid;place-items:center;width:30px;height:30px;border-radius:50%;background:var(--plum);color:#fff;font-weight:800;flex:none;font-size:15px}
.bar{display:flex;flex-wrap:wrap;gap:10px;align-items:center;margin-top:14px}
.msg{font-weight:800}.msg.ok{color:var(--ok)}.msg.ko{color:var(--ko)}
.call{background:#fff8ee;border:2px dashed var(--car);border-radius:14px;padding:14px 18px;font-style:italic;margin:8px 0 12px}
.stars{font-size:34px;letter-spacing:4px;color:#e9b949}
.stars .off{color:#ddd}
.ann label{display:block;font-weight:800;margin:16px 0 6px}
.ann .help{font-weight:600;color:var(--mute);font-size:14px}
.saved{color:var(--ok);font-weight:800;font-size:14px}
.auto td.c{text-align:center;width:110px}
.auto input{width:22px;height:22px;accent-color:var(--plum)}
.poles{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:18px}
.pole{border-radius:18px;border:1px solid var(--line);background:#fff;padding:18px;border-top:8px solid}
.pole h3{font-size:30px;margin:0}.pole h4{margin:2px 0 12px;color:var(--mute)}
.mcard{display:flex;gap:14px;align-items:center;text-decoration:none;color:var(--ink);border:1px solid var(--line);border-radius:14px;padding:12px;margin:10px 0;background:#fffafb}
.mcard:hover{border-color:var(--plum)}
.mcard.lock{opacity:.55;pointer-events:none}
.mw{position:relative;width:66px;height:66px;flex:none;display:grid;place-items:center}.mw svg{position:absolute;inset:0}
.mcard .n{position:relative;width:52px;height:52px;border-radius:50%;display:grid;place-items:center;font:800 26px Outfit;color:#fff;flex:none}
.mcard b{display:block;line-height:1.25}
.mcard small{color:var(--mute);font-weight:800}
.lex{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:14px}
.flip{perspective:900px;height:170px;cursor:pointer;background:none;padding:0;border-radius:16px}
.flip .in{position:relative;width:100%;height:100%;transition:transform .5s;transform-style:preserve-3d}
.flip.on .in{transform:rotateY(180deg)}
.flip .f,.flip .b{position:absolute;inset:0;backface-visibility:hidden;border-radius:16px;padding:14px 16px;display:flex;flex-direction:column;justify-content:center;text-align:left}
.flip .f{background:#fff;border:1px solid var(--line)}
.flip .f small{color:var(--car);font-weight:800;font-size:12px;letter-spacing:.06em}
.flip .f b{font:800 22px Outfit;color:var(--plum)}
.flip .b{background:var(--plum);color:#fff;transform:rotateY(180deg);font-weight:700;font-size:15px;line-height:1.45}
.kpi{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:14px;margin-bottom:18px}
.kpi div{background:#fff;border:1px solid var(--line);border-radius:16px;padding:16px 18px}
.kpi b{display:block;font:800 40px Outfit;color:var(--plum)}
.prog{height:10px;border-radius:99px;background:#f1e6ea;overflow:hidden}.prog i{display:block;height:100%;background:var(--rose)}
code.k{display:block;white-space:pre-wrap;word-break:break-all;background:#fff;border:2px dashed var(--line);border-radius:12px;padding:12px;font-size:13px;max-height:160px;overflow:auto}
.small{font-size:14px;color:var(--mute)}
.gate{min-height:calc(100vh - 120px);display:grid;place-items:center}
.gate .box{background:#fff;border:1px solid var(--line);border-radius:24px;padding:30px 34px;max-width:480px;width:100%;text-align:center;box-shadow:0 20px 40px #5b2a4e14}
.gate label.l{display:block;text-align:left;font-weight:800;margin:18px 0 6px}
.gate .opt{justify-content:flex-start;text-align:left}
.foot{text-align:center;font-size:13px;color:var(--mute);padding:20px}
@media(max-width:760px){.hero,.mhead{grid-template-columns:1fr}.mhead .num{font-size:70px}.it{grid-template-columns:1fr}.auto td.c{width:auto}}
@media(prefers-reduced-motion:reduce){.flip .in{transition:none}}
</style>
</head>
<body>
<nav class="nav" id="nav"></nav>
<main class="wrap" id="app"></main>
<div class="foot">Scénario pédagogique · 2de MRC · Lycée des Métiers de Dombasle · Informations sur la boutique issues de son site public · <a href="#prof">Espace enseignant</a></div>

<script>
{
/* ============ DONNÉES ============ */
const SITE='https://boutique-entrechat.com/';
const POLES=[
 {n:1,t:"Accueil",d:"Accueillir et renseigner le client",c:'var(--p1)'},
 {n:2,t:"Commerce",d:"Préparer et mettre en valeur l'espace de vente",c:'var(--p2)'},
 {n:3,t:"Vente",d:"Conseiller, vendre et fidéliser",c:'var(--p3)'}];
const MISSIONS=[
 {id:'m1',n:1,pole:1,t:"Je découvre Entrechat",dur:"2 h",prod:"Annexe 1 : carte d'identité de la boutique",comp:"Rechercher et exploiter des informations sur l'entreprise",ready:true},
 {id:'m2',n:2,pole:1,t:"J'accueille en boutique et au téléphone",dur:"2 h",prod:"Annexe 2 : script d'accueil et fiche message",comp:"Accueillir le client en face à face et au téléphone, transmettre une information",ready:true},
 {id:'m3',n:3,pole:2,t:"Je réceptionne et je range une livraison",dur:"2 h",prod:"Annexe 3 : contrôle de livraison",comp:"Participer à la réception et au rangement des produits"},
 {id:'m4',n:4,pole:2,t:"Je mets en valeur les produits",dur:"2 h",prod:"Annexe 4 : projet de vitrine de Noël",comp:"Participer à la mise en valeur de l'offre"},
 {id:'m5',n:5,pole:3,t:"Je conseille et je vends",dur:"3 h",prod:"Annexe 5 : argumentaire CAP",comp:"Conseiller le client et argumenter"},
 {id:'m6',n:6,pole:3,t:"J'encaisse et je fidélise",dur:"2 h",prod:"Annexe 6 : proposition de fidélisation",comp:"Encaisser et participer à la fidélisation"},
 {id:'m7',n:7,pole:3,t:"Je présente mon travail à la gérante",dur:"2 h + oral",prod:"Oral de 5 min",comp:"Rendre compte de son activité à l'oral"}];

const M={
m1:{
 desc:"À partir des informations de la boutique, tu réalises la carte d'identité d'Entrechat : son histoire, son offre, ses services et ce qui la rend différente.",
 alert:"Toutes les informations utiles sont dans les <b>Ressources</b>. Tu peux aussi consulter le <a href='"+SITE+"' target='_blank' rel='noopener'>site de la boutique ↗</a>.",
 role:"Tu commences ta PFMP chez Entrechat, une boutique de mode et d'accessoires à Dombasle-sur-Meurthe. Avant d'accueillir tes premiers clients, la gérante veut que tu connaisses parfaitement la boutique : son offre, ses services et ce qui la rend unique.",
 obj:["Découvrir l'histoire et le concept de la boutique.","Identifier les gammes de produits et quelques marques.","Repérer les services proposés aux clients.","Expliquer ce qui différencie Entrechat des grandes chaînes."],
 todo:["Je lis les ressources R1 à R5.","Je réalise l'atelier (2 activités).","Je relève le défi (6 questions).","Je complète l'annexe 1.","Je fais mon autoévaluation."],
 res:[
  {r:"R1",t:"La carte d'identité de la boutique",h:`<table><tr><th>Nom</th><td>Entrechat</td></tr><tr><th>Activité</th><td>Boutique de mode et d'accessoires</td></tr><tr><th>Adresse</th><td>103 ter avenue du Général Leclerc, 54110 Dombasle-sur-Meurthe</td></tr><tr><th>Téléphone</th><td>03 83 29 11 69</td></tr><tr><th>Horaires</th><td>Du <b>mardi au samedi</b> : 9 h 30 – 12 h et 14 h 30 – 19 h<br>Fermé le dimanche et le lundi</td></tr><tr><th>Site</th><td><a href="${SITE}" target="_blank" rel="noopener">boutique-entrechat.com ↗</a></td></tr></table>`},
  {r:"R2",t:"L'histoire de la boutique",h:`<p>La boutique est tenue par <b>Alexandra</b>, passionnée de mode et maman de trois enfants. Elle a <b>repris</b> la boutique il y a environ trois ans.</p><p>Elle cherchait un <b>petit commerce</b> qui lui permette d'équilibrer sa vie professionnelle et sa vie de famille.</p><p><b>Son concept :</b> proposer des modèles <b>différents de ceux des grandes chaînes</b>, avec des <b>nouveautés régulières</b>, dans une ambiance <b>cosy et conviviale</b>.</p>`},
  {r:"R3",t:"Les gammes et quelques marques",h:`<p>Une <b>gamme</b> regroupe des produits de même nature. Une <b>marque</b> est le nom qui identifie le fabricant ou le créateur.</p><table><tr><th>Gamme</th><th>Exemples de marques</th></tr><tr><td>Chaussures</td><td>Fly London, Pataugas, Mamzelle, Philippe Morvan</td></tr><tr><td>Prêt-à-porter</td><td>Grace et Mila, La Petite Étoile, Pako Litto</td></tr><tr><td>Bijoux fantaisie</td><td>Zag Bijoux, Les Interchangeables, Les Mots Doux</td></tr><tr><td>Maroquinerie (sacs)</td><td>Lollipops, Mila Louise</td></tr><tr><td>Bougies</td><td>Yankee Candle, WoodWick, Jewel Candle</td></tr><tr><td>Foulards</td><td>Modèles variés selon les saisons</td></tr></table>`},
  {r:"R4",t:"Les services aux clients",h:`<ul><li><b>Livraison en 48 h</b> (Chronopost ou Colissimo), avec un emballage soigné et un suivi de colis.</li><li><b>Click & collect</b> : le client réserve un article par téléphone ou sur Facebook, puis vient le retirer en boutique.</li><li><b>Shopping Zoom</b> : une visite de la boutique en visioconférence avec Alexandra, sur rendez-vous.</li><li><b>Paiement</b> par carte bancaire, chèque ou virement.</li></ul>`},
  {r:"R5",t:"La communication de la boutique",h:`<ul><li>Un <b>site internet</b> avec les gammes, les nouveautés et un blog (« Suivez-moi »).</li><li>Une page <b>Facebook</b> et un compte <b>Instagram</b> pour montrer les nouveautés.</li><li>Les <b>collections saisonnières</b> sont mises en avant (par exemple la collection automne-hiver).</li></ul>`}],
 atelier:[
  {type:'classer',t:"Activité 1 · À chaque marque sa gamme",c:"Choisis la gamme de chaque marque. Aide-toi de la ressource R3.",cats:["Chaussures","Prêt-à-porter","Bijoux fantaisie","Maroquinerie","Bougies","Foulards"],
   items:[["Fly London",0],["Yankee Candle",4],["Zag Bijoux",2],["Lollipops",3],["Grace et Mila",1],["Pataugas",0],["WoodWick",4],["Les Interchangeables",2],["Mila Louise",3],["La Petite Étoile",1]]},
  {type:'classer',t:"Activité 2 · Service proposé ou pas ?",c:"D'après la ressource R4, Entrechat propose-t-il ce service ?",cats:["Proposé par Entrechat","Pas mentionné"],
   items:[["Livraison en 48 h",0],["Réservation puis retrait en boutique (click & collect)",0],["Visite de la boutique en visioconférence",0],["Paiement par chèque",0],["Ouverture le dimanche",1],["Carte de fidélité",1]]}],
 defi:[
  ["Dans quelle ville se trouve Entrechat ?",["Nancy","Dombasle-sur-Meurthe","Lunéville"],1],
  ["Quels jours la boutique est-elle ouverte ?",["Du lundi au vendredi","Du mardi au samedi","Tous les jours"],1],
  ["Qui tient la boutique ?",["Alexandra, qui l'a reprise","Une grande enseigne nationale","Personne, c'est une boutique en ligne"],0],
  ["Qu'est-ce qui différencie Entrechat des grandes chaînes ?",["Des prix toujours plus bas","Des modèles différents et des nouveautés régulières","Un très grand magasin"],1],
  ["Le click & collect, c'est :",["Réserver un article puis le retirer en boutique","Recevoir son colis en 48 h","Essayer les articles en visio"],0],
  ["Yankee Candle est une marque de :",["Chaussures","Bijoux","Bougies"],2]],
 ann:[
  ["Nom et activité de la boutique","in"],
  ["Adresse et horaires d'ouverture","ta"],
  ["Qui est la gérante ? Quel est son concept ?","ta"],
  ["Les 6 gammes de produits","ta"],
  ["Une marque pour 3 gammes de ton choix","ta","Exemple : Chaussures → …"],
  ["3 services proposés aux clients, expliqués avec tes mots","ta"],
  ["Selon toi, quels clients viennent chez Entrechat ? Justifie ta réponse.","ta","Âge, homme ou femme, ce qu'ils recherchent…"],
  ["Pourquoi un client choisirait Entrechat plutôt qu'une grande chaîne ?","ta"]],
 auto:["Je sais présenter la boutique (activité, adresse, horaires).","Je fais la différence entre une gamme et une marque.","Je connais les services proposés aux clients.","Je sais expliquer ce qui rend la boutique différente.","J'ai travaillé en autonomie."]},
m2:{
 desc:"Tu prends en charge l'accueil : tu reçois les clients en boutique, tu réponds au téléphone et tu prends des messages pour la gérante.",
 alert:"Pense à ce que tu as vécu au <b>Pop-up Christmas Store</b> : tes expériences d'accueil vont t'aider dans cette mission !",
 role:"La gérante te confie l'accueil. En boutique, tu reçois les clients avec le sourire. Au téléphone, tu réponds avec une formule professionnelle et tu prends les messages quand elle est occupée avec une cliente.",
 obj:["Accueillir un client en boutique en suivant les étapes.","Répondre au téléphone avec une formule professionnelle.","Prendre un message complet et le transmettre.","Adopter une attitude et un langage professionnels."],
 todo:["Je lis les ressources R6 à R9.","Je réalise l'atelier (3 activités).","Je relève le défi (6 questions).","Je complète l'annexe 2.","Je fais mon autoévaluation."],
 res:[
  {r:"R6",t:"Les 5 étapes de l'accueil en boutique",h:`<ol><li><b>Saluer</b> avec le sourire et le regard : « Bonjour madame ! »</li><li><b>Mettre à l'aise</b> : « Je vous laisse regarder, n'hésitez pas si vous avez besoin. »</li><li><b>Rester disponible</b> : être attentif sans être pesant.</li><li><b>Découvrir le besoin</b> avec des questions ouvertes : « Que recherchez-vous ? », « C'est pour une occasion particulière ? »</li><li><b>Prendre congé</b> : « Merci de votre visite, très bonne journée ! »</li></ol>`},
  {r:"R7",t:"L'accueil au téléphone",h:`<ul><li>Décrocher <b>avant la 3e sonnerie</b>.</li><li>Se présenter : <b>« Boutique Entrechat, [ton prénom] à votre écoute, bonjour ! »</b></li><li><b>Sourire</b> : au téléphone, le sourire s'entend dans la voix.</li><li><b>Écouter et reformuler</b> la demande.</li><li>Faire patienter poliment : « Je vérifie, ne quittez pas s'il vous plaît. »</li><li>Si tu ne peux pas répondre : <b>prendre un message</b>.</li><li>Conclure : « Merci de votre appel, au revoir ! »</li></ul>`},
  {r:"R8",t:"La fiche message",h:`<p>Quand la personne demandée n'est pas disponible, on note le message sur une fiche :</p><table><tr><th>Qui appelle ?</th><td>Nom et prénom</td></tr><tr><th>Coordonnées</th><td>Numéro de téléphone</td></tr><tr><th>Date et heure</th><td>De l'appel</td></tr><tr><th>Objet</th><td>Pourquoi la personne appelle</td></tr><tr><th>Action à faire</th><td>Rappeler, réserver un article, envoyer une information…</td></tr><tr><th>Pris par</th><td>Ton prénom</td></tr></table>`},
  {r:"R9",t:"L'attitude professionnelle",h:`<ul><li><b>La règle des 4 × 20</b> : tout se joue dans les 20 premières secondes, les 20 premiers mots, les 20 premiers gestes et les 20 cm du visage (le sourire).</li><li><b>Le langage</b> : on vouvoie le client. On évite « ouais », « pas de souci », « je sais pas ». On préfère « oui », « avec plaisir », « je me renseigne ».</li><li><b>La posture</b> : debout, souriant, mains visibles, téléphone personnel rangé.</li></ul>`}],
 atelier:[
  {type:'ordre',t:"Activité 1 · Les étapes de l'accueil en boutique",c:"Une cliente entre chez Entrechat. Clique sur les étapes dans le bon ordre.",
   steps:["Saluer : « Bonjour madame ! »","Mettre à l'aise : « Je vous laisse regarder… »","Rester disponible et attentif","Découvrir le besoin : « Que recherchez-vous ? »","Prendre congé : « Merci de votre visite ! »"],mix:[2,4,0,3,1]},
  {type:'choix',t:"Activité 2 · Au téléphone, que dis-tu ?",c:"Choisis la réponse la plus professionnelle.",
   qs:[["Le téléphone de la boutique sonne. Tu décroches :",["« Allô ? »","« Boutique Entrechat, Léa à votre écoute, bonjour ! »","« Oui, c'est pour quoi ? »"],1],
       ["Une cliente demande si les bottines existent en 38. Tu dois vérifier :",["« Bougez pas. »","« Je vérifie, ne quittez pas s'il vous plaît. »","« Rappelez plus tard. »"],1],
       ["Un client veut parler à la gérante, occupée avec une cliente :",["« Elle est occupée, rappelez. »","« Elle est avec une cliente. Puis-je prendre un message pour qu'elle vous rappelle ? »","Tu raccroches."],1],
       ["Un client demande si la boutique est ouverte le lundi :",["« Oui, bien sûr ! »","« Non, la boutique est ouverte du mardi au samedi, de 9 h 30 à 12 h et de 14 h 30 à 19 h. »","« Je sais pas. »"],1]]},
  {type:'fiche',t:"Activité 3 · Je prends un message",c:"Lis l'appel, puis complète la fiche message. (Personne et numéro fictifs.)",
   texte:"« Bonjour, c'est Mme Nadia Lambert. J'ai vu sur Instagram les bottines Pataugas couleur camel. Je voudrais les réserver en pointure 38 pour venir les chercher samedi matin. La gérante peut me rappeler au 06 12 34 56 78 ? Merci ! »",
   fields:[["Qui appelle ?",["lambert"]],["Numéro de téléphone",["0612345678"]],["Article demandé",["pataugas","bottine"]],["Pointure",["38"]],["Quand vient-elle chercher l'article ?",["samedi"]],["Action à faire",["rappel","reserv"]]]}],
 defi:[
  ["Une cliente entre dans la boutique. Que fais-tu en premier ?",["Je continue mon rangement","Je la salue avec le sourire","J'attends qu'elle me parle"],1],
  ["Pour découvrir le besoin du client, je pose :",["Des questions ouvertes","Aucune question","Des questions sur sa vie privée"],0],
  ["Au téléphone, le client…",["Ne sait pas si tu souris","Entend ton sourire dans ta voix","Ne fait pas attention à ta voix"],1],
  ["Une fiche message contient :",["Seulement le nom","Le nom, les coordonnées, l'objet, la date et l'action à faire","Ton avis sur le client"],1],
  ["Quelle phrase est la plus professionnelle ?",["« Pas de souci ! »","« Avec plaisir, madame. »","« Ouais, d'accord. »"],1],
  ["La règle des 4 × 20 rappelle que…",["Tout se joue dès le premier contact","Il faut 20 minutes par client","On doit faire 20 ventes par jour"],0]],
 ann:[
  ["Ma formule pour décrocher le téléphone chez Entrechat","in"],
  ["Mon script d'accueil : ce que je dis pour saluer et mettre à l'aise","ta"],
  ["Mon script d'accueil : 2 questions ouvertes pour découvrir le besoin","ta"],
  ["Mon script d'accueil : ce que je dis pour prendre congé","in"],
  ["Fiche message : M. Hugo Petit appelle le mardi à 16 h 10. Il veut offrir une bougie WoodWick à sa femme pour Noël et demande si on peut faire un paquet cadeau et l'expédier. Il souhaite être rappelé au 07 98 76 54 32. Complète la fiche (qui, coordonnées, date et heure, objet, action à faire).","ta","Personne et numéro fictifs."],
  ["Au Pop-up Christmas Store, comment as-tu accueilli les clients ? Que ferais-tu mieux maintenant ?","ta"]],
 auto:["J'accueille un client en suivant les 5 étapes.","Je sais décrocher le téléphone avec une formule professionnelle.","Je sais prendre un message complet.","J'utilise un langage professionnel (vouvoiement, formules de politesse).","J'ai travaillé en autonomie."]}
};
const LEX=[
 ["Le magasin","Gamme","Ensemble de produits de même nature (ex. : les chaussures, les bougies)."],
 ["Le magasin","Marque","Nom qui identifie le fabricant ou le créateur d'un produit (ex. : Pataugas)."],
 ["Le magasin","Gérant(e)","Personne qui dirige le magasin au quotidien."],
 ["Le magasin","Concept","Idée qui rend le magasin unique : son offre, son ambiance, son style."],
 ["Le magasin","Service","Ce que le magasin propose en plus du produit : livraison, retrait, conseil…"],
 ["Le magasin","Click & collect","Le client réserve ou commande à distance, puis retire l'article en magasin."],
 ["La clientèle","Clientèle","Ensemble des clients d'un magasin."],
 ["L'accueil","Accueil physique","Accueil du client en face à face, dans le magasin."],
 ["L'accueil","Accueil téléphonique","Prise en charge d'un client au téléphone."],
 ["L'accueil","Découverte du besoin","Étape où l'on pose des questions pour comprendre ce que veut le client."],
 ["L'accueil","Question ouverte","Question à laquelle on ne peut pas répondre par oui ou non (« Que recherchez-vous ? »)."],
 ["L'accueil","Prise de congé","Dernière étape de l'accueil : on remercie et on salue le client."],
 ["L'accueil","Fiche message","Document qui permet de noter un message téléphonique pour le transmettre."],
 ["L'accueil","Règle des 4 × 20","20 secondes, 20 mots, 20 gestes, 20 cm : tout se joue au premier contact."]];

/* ============ ÉTAT ============ */
const KEY='entrechat-v1';
const blankM=()=>({todo:[],at:{},defi:null,ann:{},auto:{}});
let S={name:'',m:{}};
try{const s=JSON.parse(localStorage.getItem(KEY)||'null');if(s&&typeof s==='object'&&s.m)S=s}catch(e){}
const gm=id=>(S.m[id]=S.m[id]||blankM());
const save=()=>{try{localStorage.setItem(KEY,JSON.stringify(S))}catch(e){};ring()};
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const norm=s=>String(s||'').toLowerCase().normalize('NFD').replace(/[̀-ͯ]/g,'').replace(/[\s.\-]/g,'');
const app=document.getElementById('app'),nav=document.getElementById('nav');
let tab={};

function mProg(id){const d=M[id];if(!d)return 0;const s=S.m[id];if(!s)return 0;
  const a=d.ann.filter((x,i)=>(s.ann[i]||'').trim().length>2).length/d.ann.length;
  const df=s.defi?1:0;const au=Object.keys(s.auto).length>=d.auto.length?1:0;
  const at=d.atelier.filter((x,i)=>s.at[i]&&s.at[i].ok===s.at[i].tot).length/d.atelier.length;
  return Math.round((a*.45+at*.2+df*.2+au*.15)*100)}
const ready=MISSIONS.filter(m=>m.ready);
const gProg=()=>Math.round(ready.reduce((t,m)=>t+mProg(m.id),0)/ready.length);
const starsOf=id=>(S.m[id]&&S.m[id].defi)?S.m[id].defi.stars:0;
function ringSVG(p,size=38){const r=15,c=2*Math.PI*r;return `<svg width="${size}" height="${size}" viewBox="0 0 38 38" aria-hidden="true"><circle cx="19" cy="19" r="${r}" fill="none" stroke="#f1e6ea" stroke-width="5"/><circle cx="19" cy="19" r="${r}" fill="none" stroke="var(--rose)" stroke-width="5" stroke-dasharray="${c*p/100} ${c}" transform="rotate(-90 19 19)" stroke-linecap="round"/></svg>`}
function ring(){const r=document.getElementById('ring');if(r)r.innerHTML=ringSVG(gProg())+gProg()+' %'}

/* ============ NAVIGATION ============ */
const ROUTES=[['accueil','Accueil'],['briefing','Briefing'],['pfmp','Ma PFMP'],...MISSIONS.map(m=>[m.id,'M'+m.n]),['lexique','Lexique'],['evaluation','Évaluation'],['bilan','Mon bilan'],['sauvegarde','Sauvegarde']];
function drawNav(cur){nav.innerHTML=`<span class="brand">Entre<i>chat</i></span>`+ROUTES.map(([k,l])=>`<a href="#${k}" class="${k===cur?'on':''}">${l}</a>`).join('')+`<span class="ring" id="ring"></span>`;ring()}
function route(){if(!unlocked){gate();return}let k=(location.hash||'#accueil').slice(1);if(!S.name&&!['accueil','prof'].includes(k))k='accueil';
  drawNav(k);window.scrollTo(0,0);
  const mm=MISSIONS.find(m=>m.id===k);
  if(k==='briefing')briefing();else if(k==='pfmp')pfmp();else if(mm)mission(mm);else if(k==='lexique')lexique();
  else if(k==='evaluation')evaluation();else if(k==='bilan')bilan();else if(k==='sauvegarde')sauvegarde();else if(k==='prof')prof();else accueil()}
window.addEventListener('hashchange',route);

/* ============ MOT DE PASSE DE CLASSE ============ */
const GK='entrechat-acces',GH='f3394f3ca18d6af558c36fceb25cb5728298e3e7b23bd3e334a6b803a37f4556';
async function sha(t){try{const b=await crypto.subtle.digest('SHA-256',new TextEncoder().encode(t));return [...new Uint8Array(b)].map(x=>x.toString(16).padStart(2,'0')).join('')}catch(e){return null}}
let unlocked=false;try{unlocked=localStorage.getItem(GK)===GH||sessionStorage.getItem(GK)===GH}catch(e){}
function gate(){
  nav.innerHTML='<span class="brand">Entre<i>chat</i></span>';
  app.innerHTML=`<div class="gate"><form class="box" id="gf"><h1 style="font-size:44px;margin:0">Entre<span style="color:var(--car)">chat</span></h1><div class="ribbon" style="font-size:18px">Mes premiers pas en boutique !</div>
   <p class="small" style="margin:0">Scénario · Seconde MRC</p>
   <label class="l" for="gp">Mot de passe de la classe</label><input type="text" id="gp" autocomplete="off" spellcheck="false" style="text-transform:uppercase;letter-spacing:.08em">
   <label class="opt" style="margin-top:10px"><input type="checkbox" id="gr" checked><span>Se souvenir sur cet ordinateur</span></label>
   <button class="btn" style="width:100%;margin-top:14px;min-height:52px">Entrer dans le scénario</button><p class="msg ko" id="gm" aria-live="polite"></p>
   <p class="small">Accès réservé aux élèves de la classe. Demande le mot de passe à ton professeur.</p></form></div>`;
  document.getElementById('gp').focus();
  document.getElementById('gf').onsubmit=async e=>{e.preventDefault();const v=document.getElementById('gp').value.trim().toUpperCase();const d=await sha(v);
    if(d===GH){try{(document.getElementById('gr').checked?localStorage:sessionStorage).setItem(GK,GH)}catch(e){};unlocked=true;route()}
    else{document.getElementById('gm').textContent=d===null?'Ce navigateur ne permet pas la vérification : ouvre le scénario avec l\'adresse https.':'Mot de passe incorrect.'}};
}

/* ============ PAGES ============ */
const shopSVG=`<svg class="shop" viewBox="0 0 520 400" role="img" aria-label="Illustration d'une boutique de mode">
 <rect x="10" y="370" width="500" height="20" rx="6" fill="#eadfe2"/>
 <rect x="40" y="90" width="440" height="285" rx="10" fill="#fff" stroke="#5b2a4e" stroke-width="5"/>
 <path d="M30 90 h460 l-20 -50 h-420 z" fill="#5b2a4e"/>
 <path d="M30 90 q28 34 57 0 q28 34 57 0 q28 34 57 0 q28 34 57 0 q28 34 57 0 q28 34 57 0 q28 34 57 0 q28 34 58 0" fill="#d98e48"/>
 <text x="260" y="76" text-anchor="middle" font-family="Outfit" font-weight="800" font-size="30" fill="#fff">ENTRECHAT</text>
 <rect x="70" y="150" width="250" height="200" rx="8" fill="#fbeedf" stroke="#5b2a4e" stroke-width="4"/>
 <line x1="80" y1="195" x2="310" y2="195" stroke="#5b2a4e" stroke-width="3"/>
 <path d="M110 195 v26 l-12 46 h40 l-12 -46 v-26" fill="#c95b7c"/><path d="M180 195 v24 l-14 50 h44 l-14 -50 v-24" fill="#5f9a78"/><path d="M250 195 v26 l-12 46 h40 l-12 -46 v-26" fill="#d98e48"/>
 <rect x="95" y="300" width="42" height="34" rx="6" fill="#5b2a4e"/><path d="M104 300 a12 12 0 0 1 24 0" fill="none" stroke="#5b2a4e" stroke-width="4"/>
 <rect x="160" y="312" width="26" height="22" rx="4" fill="#e9b949"/><rect x="166" y="304" width="2" height="8" fill="#2a1f27"/><path d="M167 296 q4 4 0 8" stroke="#d98e48" stroke-width="3" fill="none"/>
 <path d="M220 334 q0 -20 22 -20 h20 v20 z" fill="#c95b7c"/><path d="M262 334 q0 -16 18 -16 h14 v16 z" fill="#2a1f27"/>
 <rect x="345" y="150" width="105" height="225" rx="6" fill="#f3e6ea" stroke="#5b2a4e" stroke-width="4"/>
 <circle cx="432" cy="265" r="6" fill="#5b2a4e"/>
 <text x="397" y="190" text-anchor="middle" font-family="Nunito" font-weight="800" font-size="15" fill="#5b2a4e">OUVERT</text>
 <circle cx="470" cy="40" r="22" fill="#e9b949"/>
</svg>`;
function accueil(){
  app.innerHTML=`<div class="hero"><div>
   <span class="tag dark">Scénario</span><span class="tag">Seconde MRC</span><span class="tag">7 missions · 3 pôles</span>
   <h1 style="margin-top:8px">Entrechat</h1><div class="ribbon">Mes premiers pas en boutique !</div>
   <p class="lead">Entrechat est une boutique de mode et d'accessoires de Dombasle-sur-Meurthe : chaussures, prêt-à-porter, bijoux, sacs, foulards et bougies. Tu y fais ta PFMP : la gérante te confie des missions à l'accueil, au commerce et à la vente.</p>
   ${S.name?`<p class="lead">Bon retour, <b>${esc(S.name)}</b> !</p><div class="bar"><a class="btn" style="text-decoration:none;padding:11px 20px;border-radius:12px" href="#pfmp">Continuer ma PFMP →</a><button class="btn3" id="chg">Ce n'est pas moi</button></div>`
   :`<form class="field" id="f"><input type="text" id="nm" placeholder="Ton prénom et ton nom" aria-label="Ton prénom et ton nom" required><button class="btn">Commencer ma PFMP →</button></form><p class="small">Tu as déjà commencé sur un autre ordinateur ? Va dans <a href="#sauvegarde" id="goSave">Sauvegarde</a> avec ton code.</p>`}
  </div><div class="card" style="padding:12px">${shopSVG}</div></div>`;
  const f=document.getElementById('f');
  if(f)f.onsubmit=e=>{e.preventDefault();const v=document.getElementById('nm').value.trim();if(!v)return;S.name=v;save();location.hash='#briefing'};
  const g=document.getElementById('goSave');if(g)g.onclick=e=>{e.preventDefault();S.name=S.name||'(à restaurer)';location.hash='#sauvegarde'};
  const c=document.getElementById('chg');if(c)c.onclick=()=>{location.hash='#sauvegarde'};
}
function briefing(){
  app.innerHTML=`<div class="card" style="position:relative;margin-bottom:22px"><small class="small" style="font-weight:800;letter-spacing:.08em">SITUATION PROFESSIONNELLE</small>
   <h2 style="margin-top:6px">Bienvenue chez Entrechat, ${esc(S.name.split(' ')[0])} !</h2>
   <p>Tu commences ta PFMP chez <b>Entrechat</b>, une boutique indépendante de mode et d'accessoires à Dombasle-sur-Meurthe. La boutique propose des modèles différents de ceux des grandes chaînes et renouvelle souvent ses collections.</p>
   <p>Pendant ta PFMP, la gérante te confie <b>7 missions</b> : accueillir les clients, participer au commerce (réception, mise en valeur des produits), puis conseiller, vendre et fidéliser. À la fin, tu lui présentes ton travail.</p>
   <div style="background:var(--plum2);color:#fff;border-radius:16px;padding:18px 22px;margin-top:16px"><small style="font-weight:800;letter-spacing:.08em;color:#f3c9a3">PROBLÉMATIQUE</small><h3 style="margin:6px 0 0;font-size:24px">Comment bien accueillir, servir et fidéliser les clients d'une boutique de proximité comme Entrechat ?</h3></div></div>
   <h2>L'entreprise support</h2><div class="grid2">
   <div class="card"><h3><span class="ico">🏬</span>La boutique</h3><ul class="check"><li>Boutique indépendante de mode et d'accessoires</li><li>6 gammes : chaussures, prêt-à-porter, bijoux fantaisie, maroquinerie, foulards, bougies</li><li>Ouverte du mardi au samedi</li></ul></div>
   <div class="card"><h3><span class="ico">✨</span>Ce qui la rend unique</h3><ul class="check"><li>Des modèles différents des grandes chaînes</li><li>Des nouveautés régulières</li><li>Une ambiance cosy et conviviale</li><li>Des services : livraison, click & collect, shopping en visio</li></ul></div></div>
   <div class="bar" style="margin-top:22px"><a class="btn" style="text-decoration:none;padding:11px 20px;border-radius:12px" href="#pfmp">Voir mes missions →</a></div>`;
}
function pfmp(){
  app.innerHTML=`<h2>Ma PFMP chez Entrechat <span class="small" style="font-family:Nunito;font-weight:700">Clique sur une mission. L'anneau autour du numéro montre ta progression.</span></h2>
  <div class="poles">${POLES.map(p=>`<div class="pole" style="border-top-color:${p.c}"><h3 style="color:${p.c}">Pôle ${p.n}</h3><h4>${p.t} · ${p.d}</h4>
   ${MISSIONS.filter(m=>m.pole===p.n).map(m=>`<a class="mcard ${m.ready?'':'lock'}" href="#${m.id}"><span class="mw">${m.ready?ringSVG(mProg(m.id),66):''}<span class="n" style="background:${p.c}">${m.n}</span></span><span><b>${esc(m.t)}</b><small>${m.ready?(mProg(m.id)>=100?'Terminée':mProg(m.id)>0?'En cours · '+mProg(m.id)+' %':'À faire')+' · '+'★'.repeat(starsOf(m.id))+'☆'.repeat(3-starsOf(m.id)):'Bientôt disponible'}</small></span></a>`).join('')}</div>`).join('')}</div>`;
}

/* ============ MISSION ============ */
const TABS=[['brief','Brief'],['res','Ressources'],['at','Atelier'],['defi','Défi'],['ann','Annexe'],['auto','Autoévaluation']];
function mission(m){
  const p=POLES[m.pole-1];
  if(!m.ready){app.innerHTML=`<div class="mhead pole${m.pole}"><span class="num">${m.n}</span><div><small>PÔLE ${p.n} · ${p.t.toUpperCase()}</small><h1 style="font-size:clamp(28px,4vw,44px)">${esc(m.t)}</h1><p>Cette mission sera bientôt disponible.</p></div></div>`;return}
  const d=M[m.id],s=gm(m.id);const t=tab[m.id]||'brief';
  const done={brief:s.todo.length>=d.todo.length,at:d.atelier.every((x,i)=>s.at[i]&&s.at[i].ok===s.at[i].tot),defi:!!s.defi,ann:d.ann.every((x,i)=>(s.ann[i]||'').trim().length>2),auto:Object.keys(s.auto).length>=d.auto.length};
  app.innerHTML=`<div class="mhead pole${m.pole}"><span class="num">${m.n}</span><div><small>PÔLE ${p.n} · ${p.t.toUpperCase()}</small><h1 style="font-size:clamp(28px,4vw,46px)">${esc(m.t)}</h1><p style="margin:0;max-width:62ch">${d.desc}</p></div></div>
   <div class="tabs" role="tablist">${TABS.map(([k,l])=>`<button role="tab" data-t="${k}" class="${k===t?'on':''}">${k==='ann'?'Annexe '+m.n:l}${done[k]?'<span class="d" title="Fait"></span>':''}</button>`).join('')}</div>
   <div id="tc"></div>`;
  app.querySelectorAll('.tabs button').forEach(b=>b.onclick=()=>{tab[m.id]=b.dataset.t;mission(m)});
  const tc=document.getElementById('tc');
  ({brief:tBrief,res:tRes,at:tAt,defi:tDefi,ann:tAnn,auto:tAuto})[t](tc,m,d,s);
}
function nextTab(m,k){const i=TABS.findIndex(x=>x[0]===k);return i<TABS.length-1?`<div class="bar"><button class="btn2" data-next="${TABS[i+1][0]}">Suivant : ${TABS[i+1][0]==='ann'?'Annexe '+m.n:TABS[i+1][1]} →</button></div>`:`<div class="bar"><a class="btn" style="text-decoration:none;padding:11px 20px;border-radius:12px" href="#pfmp">Retour à ma PFMP →</a></div>`}
function wireNext(el,m){el.querySelectorAll('[data-next]').forEach(b=>b.onclick=()=>{tab[m.id]=b.dataset.next;mission(m)})}
function tBrief(el,m,d,s){
  el.innerHTML=`<div class="alert">${d.alert}</div><div class="grid2"><div class="card"><h3><span class="ico">💼</span>Ton rôle dans la boutique</h3><p>${esc(d.role)}</p></div>
   <div class="card"><h3><span class="ico">🎯</span>Objectifs</h3><ul class="check">${d.obj.map(o=>`<li>${esc(o)}</li>`).join('')}</ul></div></div>
   <h2 style="margin-top:24px">Travail à faire <span class="small" style="font-family:Nunito">Coche chaque étape quand elle est terminée.</span></h2>
   <div class="todo">${d.todo.map((x,i)=>`<label><input type="checkbox" data-i="${i}" ${s.todo.includes(i)?'checked':''}><span>${esc(x)}</span></label>`).join('')}</div>${nextTab(m,'brief')}`;
  el.querySelectorAll('.todo input').forEach(c=>c.onchange=()=>{const i=+c.dataset.i;s.todo=s.todo.filter(x=>x!==i);if(c.checked)s.todo.push(i);save()});
  wireNext(el,m);
}
function tRes(el,m,d){el.innerHTML=`<div class="grid2">${d.res.map(r=>`<div class="card res"><h3><span class="r">${r.r}</span>${esc(r.t)}</h3>${r.h}</div>`).join('')}</div>${nextTab(m,'res')}`;wireNext(el,m)}
function tAt(el,m,d,s){
  el.innerHTML=d.atelier.map((b,bi)=>`<div class="card blk" id="b${bi}"><h3>${esc(b.t)}</h3><p>${esc(b.c)}</p>${atBody(b,bi,s)}<div class="bar"><button class="btn" data-chk="${bi}">Vérifier</button><span class="msg" id="msg${bi}" aria-live="polite"></span></div></div>`).join('')+nextTab(m,'at');
  d.atelier.forEach((b,bi)=>{atWire(b,bi,s,el);const r=s.at[bi];if(r)showAtMsg(bi,r)});
  el.querySelectorAll('[data-chk]').forEach(btn=>btn.onclick=()=>{const bi=+btn.dataset.chk;const r=atCheck(d.atelier[bi],bi,el);s.at[bi]=r;save();showAtMsg(bi,r)});
  wireNext(el,m);
}
function showAtMsg(bi,r){const e=document.getElementById('msg'+bi);if(!e)return;e.className='msg '+(r.ok===r.tot?'ok':'ko');e.textContent=r.ok===r.tot?`${r.ok} / ${r.tot} : bravo, tout est juste !`:`${r.ok} / ${r.tot}. Corrige les réponses en rouge.`}
function atBody(b,bi,s){const v=(s.at[bi]&&s.at[bi].vals)||{};
  if(b.type==='classer')return b.items.map((it,k)=>`<div class="it" id="i${bi}_${k}"><b>${esc(it[0])}</b><select data-b="${bi}" data-k="${k}" aria-label="${esc(it[0])}"><option value="">Choisir…</option>${b.cats.map((c,j)=>`<option value="${j}" ${String(v[k])===String(j)?'selected':''}>${esc(c)}</option>`).join('')}</select></div>`).join('');
  if(b.type==='choix')return b.qs.map((q,k)=>`<div class="q" id="i${bi}_${k}"><p>${k+1}. ${esc(q[0])}</p>${q[1].map((o,j)=>`<label class="opt"><input type="radio" name="r${bi}_${k}" value="${j}" ${String(v[k])===String(j)?'checked':''}><span>${esc(o)}</span></label>`).join('')}</div>`).join('');
  if(b.type==='ordre')return `<div class="pool" id="pool${bi}"></div><ol class="order" id="ord${bi}"></ol><div class="bar"><button class="btn3" data-undo="${bi}">Annuler la dernière</button><button class="btn3" data-clr="${bi}">Tout effacer</button></div>`;
  if(b.type==='fiche')return `<div class="call">📞 ${esc(b.texte)}</div>`+b.fields.map((f,k)=>`<div class="it" id="i${bi}_${k}"><b>${esc(f[0])}</b><input type="text" data-b="${bi}" data-k="${k}" value="${esc(v[k]||'')}" aria-label="${esc(f[0])}"></div>`).join('');
  return ''}
const ORD={};
function atWire(b,bi,s,el){
  if(b.type!=='ordre')return;
  ORD[bi]=((s.at[bi]&&s.at[bi].vals&&s.at[bi].vals.ord)||[]).slice();
  const draw=()=>{const o=ORD[bi];
    el.querySelector('#pool'+bi).innerHTML=b.mix.map(j=>`<button data-j="${j}" ${o.includes(j)?'disabled':''}>${esc(b.steps[j])}</button>`).join('');
    el.querySelector('#ord'+bi).innerHTML=b.steps.map((x,k)=>`<li id="i${bi}_${k}"><span class="nb">${k+1}</span>${o[k]!==undefined?esc(b.steps[o[k]]):'<span class="small">…</span>'}</li>`).join('');
    el.querySelectorAll('#pool'+bi+' button').forEach(x=>x.onclick=()=>{o.push(+x.dataset.j);draw()})};
  draw();
  el.querySelector(`[data-undo="${bi}"]`).onclick=()=>{ORD[bi].pop();draw()};
  el.querySelector(`[data-clr="${bi}"]`).onclick=()=>{ORD[bi].length=0;draw()};
}
function atCheck(b,bi,el){let ok=0,vals={};
  const mark=(k,g)=>{const n=el.querySelector('#i'+bi+'_'+k);if(n){n.classList.remove('ok','ko');n.classList.add(g?'ok':'ko')}};
  if(b.type==='classer')b.items.forEach((it,k)=>{const v=el.querySelector(`select[data-b="${bi}"][data-k="${k}"]`).value;vals[k]=v;const g=v!==''&&+v===it[1];ok+=g;mark(k,g)});
  if(b.type==='choix')b.qs.forEach((q,k)=>{const c=el.querySelector(`input[name="r${bi}_${k}"]:checked`);const v=c?+c.value:null;vals[k]=v;const g=v===q[2];ok+=g;mark(k,g)});
  if(b.type==='ordre'){const o=ORD[bi];vals.ord=o.slice();b.steps.forEach((x,k)=>{const g=o[k]===k;ok+=g;mark(k,g)})}
  if(b.type==='fiche')b.fields.forEach((f,k)=>{const v=el.querySelector(`input[data-b="${bi}"][data-k="${k}"]`).value;vals[k]=v;const n=norm(v);const g=n.length>0&&f[1].some(w=>n.includes(norm(w)));ok+=g;mark(k,g)});
  const tot=b.type==='classer'?b.items.length:b.type==='choix'?b.qs.length:b.type==='ordre'?b.steps.length:b.fields.length;
  return {ok,tot,vals}}
function tDefi(el,m,d,s){
  const res=s.defi;
  el.innerHTML=`<div class="card"><h3><span class="ico">❓</span>Le défi de la mission ${m.n}</h3><p>Réponds aux 6 questions, puis valide. Tu gagnes jusqu'à <b>3 étoiles</b> : 6/6 = 3 étoiles, 4 ou 5 = 2 étoiles, 2 ou 3 = 1 étoile.</p>
   ${res?`<p class="stars" aria-label="${res.stars} étoiles sur 3">${'★'.repeat(res.stars)}<span class="off">${'★'.repeat(3-res.stars)}</span> <span style="font-size:18px;color:var(--ink);font-weight:800">${res.score} / 6</span></p>`:''}
   ${d.defi.map((q,k)=>{const a=res?res.ans[k]:null;const cls=res?(a===q[2]?'ok':'ko'):'';return `<div class="q ${cls}"><p>${k+1}. ${esc(q[0])}</p>${q[1].map((o,j)=>`<label class="opt"><input type="radio" name="d${k}" value="${j}" ${a===j?'checked':''} ${res?'disabled':''}><span>${esc(o)}${res&&j===q[2]?' <b style="color:var(--ok)">✓</b>':''}</span></label>`).join('')}</div>`}).join('')}
   <div class="bar">${res?'<button class="btn3" id="again">Recommencer le défi</button>':'<button class="btn" id="val">Valider mon défi</button>'}<span class="msg ko" id="dm"></span></div></div>${nextTab(m,'defi')}`;
  const v=document.getElementById('val');
  if(v)v.onclick=()=>{const ans=d.defi.map((q,k)=>{const c=el.querySelector(`input[name="d${k}"]:checked`);return c?+c.value:null});
    if(ans.some(a=>a===null)){document.getElementById('dm').textContent='Réponds à toutes les questions avant de valider.';return}
    const score=ans.filter((a,k)=>a===d.defi[k][2]).length;const stars=score===6?3:score>=4?2:score>=2?1:0;s.defi={ans,score,stars};save();tDefi(el,m,d,s)};
  const ag=document.getElementById('again');if(ag)ag.onclick=()=>{s.defi=null;save();tDefi(el,m,d,s)};
  wireNext(el,m);
}
function tAnn(el,m,d,s){
  el.innerHTML=`<div class="card ann"><h3><span class="ico">✏️</span>Annexe ${m.n} · ${esc(MISSIONS[m.n-1].prod.split(' : ')[1]||'')}</h3><p class="small">Tes réponses sont enregistrées automatiquement sur cet ordinateur. À la fin de la séance, pense à créer ton code dans <a href="#sauvegarde">Sauvegarde</a>.</p>
   ${d.ann.map((a,k)=>`<label for="a${k}">${k+1}. ${esc(a[0])}${a[2]?`<br><span class="help">${esc(a[2])}</span>`:''}</label>${a[1]==='in'?`<input type="text" id="a${k}" data-k="${k}" value="${esc(s.ann[k]||'')}">`:`<textarea id="a${k}" data-k="${k}" rows="3">${esc(s.ann[k]||'')}</textarea>`}`).join('')}
   <p class="saved" id="sv" aria-live="polite"></p></div>${nextTab(m,'ann')}`;
  let t;el.querySelectorAll('[data-k]').forEach(f=>f.oninput=()=>{s.ann[f.dataset.k]=f.value;clearTimeout(t);t=setTimeout(()=>{save();document.getElementById('sv').textContent='✓ Enregistré'},400)});
  wireNext(el,m);
}
function tAuto(el,m,d,s){
  const L=['Je ne sais pas encore','Je sais avec de l\'aide','Je sais faire seul(e)'];
  el.innerHTML=`<div class="card"><h3><span class="ico">📊</span>Mon autoévaluation</h3><p>Pour chaque compétence, choisis ce qui te correspond le mieux.</p>
   <div style="overflow-x:auto"><table class="auto"><tr><th>Compétence</th>${L.map(l=>`<th class="c">${l}</th>`).join('')}</tr>
   ${d.auto.map((a,k)=>`<tr><td>${esc(a)}</td>${L.map((l,j)=>`<td class="c"><input type="radio" name="au${k}" value="${j}" aria-label="${esc(a)} : ${l}" ${s.auto[k]===j?'checked':''}></td>`).join('')}</tr>`).join('')}</table></div>
   <p class="saved" id="sv"></p></div>${nextTab(m,'auto')}`;
  el.querySelectorAll('input[type=radio]').forEach(r=>r.onchange=()=>{s.auto[r.name.slice(2)]=+r.value;save();document.getElementById('sv').textContent='✓ Enregistré'});
  wireNext(el,m);
}

/* ============ AUTRES PAGES ============ */
function lexique(){
  const cats=['Tout',...new Set(LEX.map(l=>l[0]))];let cur='Tout',q='';
  app.innerHTML=`<h2>Lexique professionnel <span style="font-family:Nunito;font-size:20px;color:var(--rose);font-weight:800">Je parle comme un professionnel !</span></h2>
   <p>Retourne les cartes pour lire les définitions.</p><div class="field"><input type="text" id="lq" placeholder="Rechercher un mot…" aria-label="Rechercher un mot"></div>
   <div class="tabs" style="margin-top:12px" id="lc"></div><div class="lex" id="lx"></div>`;
  const draw=()=>{document.getElementById('lc').innerHTML=cats.map(c=>`<button class="${c===cur?'on':''}" data-c="${esc(c)}">${esc(c)}</button>`).join('');
    document.querySelectorAll('#lc button').forEach(b=>b.onclick=()=>{cur=b.dataset.c;draw()});
    document.getElementById('lx').innerHTML=LEX.filter(l=>(cur==='Tout'||l[0]===cur)&&norm(l[1]+l[2]).includes(norm(q))).map(l=>`<button class="flip" aria-label="${esc(l[1])} : retourner la carte"><span class="in"><span class="f"><small>${esc(l[0].toUpperCase())}</small><b>${esc(l[1])}</b><span class="small">Retourner ↻</span></span><span class="b">${esc(l[2])}</span></span></button>`).join('')||'<p>Aucun mot trouvé.</p>';
    document.querySelectorAll('.flip').forEach(f=>f.onclick=()=>f.classList.toggle('on'))};
  draw();document.getElementById('lq').oninput=e=>{q=e.target.value;draw()};
}
function evaluation(){
  app.innerHTML=`<h2>Repères et évaluation <span class="small" style="font-family:Nunito">Ce que ton professeur évalue, mission par mission</span></h2>
   <div class="card" style="padding:0;overflow-x:auto"><table><tr><th>Mission</th><th>Durée indicative</th><th>Compétence travaillée</th><th>Production évaluée</th></tr>
   ${MISSIONS.map(m=>`<tr><td><b>M${m.n} · ${esc(m.t)}</b>${m.ready?'':' <span class="small">(bientôt)</span>'}</td><td>${m.dur}</td><td>${esc(m.comp)}</td><td>${esc(m.prod)}</td></tr>`).join('')}</table></div>
   <p class="small">Durées indicatives, à ajuster selon la classe. Total : environ 16 heures. Évaluation par compétences.</p>`;
}
function bilan(){
  const st=ready.reduce((t,m)=>t+starsOf(m.id),0);
  const ann=ready.filter(m=>M[m.id].ann.every((x,i)=>((S.m[m.id]||{ann:{}}).ann[i]||'').trim().length>2)).length;
  app.innerHTML=`<h2>Mon bilan de PFMP</h2><div class="kpi"><div><b>${gProg()} %</b>de progression (missions disponibles)</div><div><b>${st}</b>étoiles gagnées sur ${ready.length*3}</div><div><b>${ann}</b>annexes complètes sur ${ready.length}</div></div>
   ${MISSIONS.map(m=>`<div class="card" style="display:grid;grid-template-columns:minmax(0,1.4fr) minmax(0,1fr) auto auto;gap:16px;align-items:center;margin-bottom:10px"><div><small class="small" style="font-weight:800">PÔLE ${m.pole} · MISSION ${m.n}</small><br><b>${esc(m.t)}</b></div>
    ${m.ready?`<div><span class="small">Progression · ${mProg(m.id)} %</span><div class="prog"><i style="width:${mProg(m.id)}%"></i></div></div><div class="stars" style="font-size:22px">${'★'.repeat(starsOf(m.id))}<span class="off">${'★'.repeat(3-starsOf(m.id))}</span></div><div class="small"><b>${Object.keys((S.m[m.id]||{auto:{}}).auto).length>=M[m.id].auto.length?'Autoévaluation faite':'Autoévaluation à faire'}</b></div>`:'<div class="small">Bientôt disponible</div><div></div><div></div>'}</div>`).join('')}`;
}
const enc=o=>'ENTRECHAT-'+btoa(unescape(encodeURIComponent(JSON.stringify(o))));
const dec=c=>{const t=String(c).trim().replace(/^ENTRECHAT-/,'').replace(/\s/g,'');return JSON.parse(decodeURIComponent(escape(atob(t))))};
function sauvegarde(){
  app.innerHTML=`<h2>Sauvegarder et reprendre mon travail</h2>
   <div class="alert"><b>Important :</b> tes réponses sont enregistrées dans le navigateur de cet ordinateur. <b>À la fin de chaque séance</b>, crée ton code de sauvegarde et garde-le (message sur l'ENT, document, e-mail à toi-même). Avec ce code, tu reprends ton travail sur n'importe quel ordinateur, et ton professeur peut consulter ton travail.</div>
   <div class="grid2"><div class="card"><h3><span class="ico">📋</span>1. Créer mon code</h3><button class="btn" id="mk">Créer mon code de sauvegarde</button><div id="out" style="margin-top:12px"></div></div>
   <div class="card"><h3><span class="ico">📂</span>2. Reprendre avec mon code</h3><textarea id="inp" rows="4" placeholder="Colle ici ton code ENTRECHAT-…" aria-label="Code de sauvegarde"></textarea><div class="bar"><button class="btn2" id="ld">Reprendre mon travail →</button><span class="msg" id="lm"></span></div></div></div>
   <div class="card" style="margin-top:18px"><h3><span class="ico">👥</span>3. Nouvel élève sur cet ordinateur</h3><p>Tu utilises un ordinateur partagé ? Avant de commencer, efface les réponses de l'élève précédent.</p><button class="btn3" id="rz">Effacer et commencer une nouvelle PFMP</button></div>`;
  document.getElementById('mk').onclick=()=>{const c=enc(S);document.getElementById('out').innerHTML=`<code class="k" id="cd">${esc(c)}</code><div class="bar"><button class="btn2" id="cp">Copier mon code</button><span class="msg ok" id="cm"></span></div>`;
    document.getElementById('cp').onclick=async()=>{try{await navigator.clipboard.writeText(c);document.getElementById('cm').textContent='✓ Code copié !'}catch(e){const r=document.createRange();r.selectNodeContents(document.getElementById('cd'));const s=getSelection();s.removeAllRanges();s.addRange(r);document.getElementById('cm').textContent='Le code est sélectionné : fais Ctrl + C.'}}};
  document.getElementById('ld').onclick=()=>{const m=document.getElementById('lm');try{const o=dec(document.getElementById('inp').value);if(!o||!o.m)throw 0;S={name:String(o.name||''),m:o.m};save();m.className='msg ok';m.textContent='✓ Travail restauré, bon retour '+S.name+' !';drawNav('sauvegarde')}catch(e){m.className='msg ko';m.textContent='Code invalide : vérifie que tu l\'as copié en entier.'}};
  let armed=false;const rz=document.getElementById('rz');rz.onclick=()=>{if(!armed){armed=true;rz.textContent='Sûr ? Cliquer encore pour tout effacer';setTimeout(()=>{armed=false;rz.textContent='Effacer et commencer une nouvelle PFMP'},4000);return}
    S={name:'',m:{}};save();location.hash='#accueil'};
}
function prof(){
  drawNav('');
  app.innerHTML=`<h2>Espace enseignant · Lire le travail d'un élève</h2><p>Colle le code de sauvegarde envoyé par l'élève. Le travail s'affiche ici, sans rien modifier sur cet ordinateur.</p>
   <textarea id="pc" rows="4" placeholder="ENTRECHAT-…" aria-label="Code de l'élève"></textarea><div class="bar"><button class="btn" id="pv">Afficher le travail</button><span class="msg ko" id="pm"></span></div><div id="po"></div>`;
  document.getElementById('pv').onclick=()=>{let o;try{o=dec(document.getElementById('pc').value);if(!o||!o.m)throw 0}catch(e){document.getElementById('pm').textContent='Code invalide.';return}
    document.getElementById('pm').textContent='';
    const L=['Pas encore','Avec aide','Seul(e)'];
    document.getElementById('po').innerHTML=`<h2 style="margin-top:20px">${esc(o.name)}</h2>`+ready.map(m=>{const d=M[m.id],s=o.m[m.id]||blankM();
      return `<div class="card" style="margin-bottom:16px"><h3>M${m.n} · ${esc(m.t)}</h3>
       <p><b>Atelier :</b> ${d.atelier.map((b,i)=>esc(b.t.split(' · ')[0])+' '+(s.at[i]?s.at[i].ok+'/'+s.at[i].tot:'non fait')).join(' · ')}<br>
       <b>Défi :</b> ${s.defi?s.defi.score+'/6 · '+'★'.repeat(s.defi.stars):'non fait'}</p>
       <table><tr><th>Annexe ${m.n}</th><th>Réponse de l'élève</th></tr>${d.ann.map((a,i)=>`<tr><td style="width:40%">${esc(a[0])}</td><td style="white-space:pre-wrap">${esc(s.ann[i]||'—')}</td></tr>`).join('')}</table>
       <p style="margin-top:10px"><b>Autoévaluation :</b></p><ul>${d.auto.map((a,i)=>`<li>${esc(a)} : <b>${s.auto[i]!==undefined?L[s.auto[i]]:'—'}</b></li>`).join('')}</ul></div>`}).join('')};
}
route();
}
</script>
</body>
</html>
