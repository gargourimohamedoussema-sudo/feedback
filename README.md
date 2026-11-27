<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Satisfaction – Événement IEEE</title>
  <style>
/* ===== Variables ===== */
:root {
  --primary: #4f46e5;
  --primary-dark: #3730a3;
  --primary-soft: #eef2ff;
  --text: #1e293b;
  --muted: #5b677a;
  --border: #cbd5e1;
  --surface: #ffffff;
  --error: #b91c1c;
  --success: #15803d;
}

/* ===== Base ===== */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  line-height: 1.5;
  color: var(--text);
  background: linear-gradient(135deg, #eef2ff, #f8fafc 50%, #ecfeff);
  min-height: 100vh;
  padding: 2rem 1rem;
}

.container {
  max-width: 640px;
  margin: 0 auto;
  background: var(--surface);
  padding: clamp(1.25rem, 5vw, 2.5rem);
  border-radius: 20px;
  box-shadow: 0 20px 50px rgba(30, 41, 59, 0.12);
}

header { text-align: center; margin-bottom: 2rem; }
h1 { font-size: clamp(1.6rem, 5vw, 2.1rem); line-height: 1.2; }
header p { color: var(--muted); margin-top: .5rem; }

/* ===== Groupes ===== */
fieldset {
  min-width: 0;
  border: 1px solid var(--border);
  border-radius: 14px;
  padding: 1rem 1.25rem 1.25rem;
  margin-bottom: 1.5rem;
}
fieldset:focus-within { border-color: var(--primary); }

legend { font-weight: 700; color: var(--primary-dark); padding: 0 .5rem; }

/* ===== Listes ordonnées ===== */
ol { padding-inline-start: 1.4rem; }
li + li { margin-top: 1rem; }
li::marker { color: var(--primary); font-weight: 700; }

/* ===== Champs ===== */
.field-label { display: block; font-weight: 600; margin-bottom: .35rem; }

input:not([type="radio"]):not([type="range"]),
select,
textarea {
  width: 100%;
  font: inherit;
  color: inherit;
  background: #fff;
  border: 1.5px solid var(--border);
  border-radius: 10px;
  padding: .7rem .85rem;
  transition: border-color .2s, box-shadow .2s;
}

textarea { resize: vertical; }

input:not([type="radio"]):not([type="range"]):focus,
select:focus,
textarea:focus {
  outline: 3px solid transparent;
  border-color: var(--primary);
  box-shadow: 0 0 0 4px rgba(79, 70, 229, .2);
}

/* Retour visuel affiché après l'interaction de l'utilisateur */
form:not([novalidate]) input:not([type="radio"]):user-valid { border-color: var(--success); }
form:not([novalidate]) input:not([type="radio"]):user-invalid { border-color: var(--error); background: #fef2f2; }

.hint { display: block; font-size: .85rem; color: var(--muted); margin-top: .3rem; }
input:user-invalid + .hint { color: var(--error); font-weight: 600; }

.required::after { content: " *"; color: var(--error); }
.note { font-size: .9rem; color: var(--muted); margin-bottom: 1rem; }

/* ===== Boutons radio ===== */
.card-types { margin-bottom: 0; }
.options { display: flex; flex-wrap: wrap; gap: .75rem; }
ol.options { display: block; }
ol.options li { margin-top: .5rem; }
ol.options .choice { display: flex; }

.choice {
  display: inline-flex;
  align-items: center;
  gap: .5rem;
  min-height: 44px;
  padding: .5rem 1rem;
  border: 1.5px solid var(--border);
  border-radius: 10px;
  cursor: pointer;
  transition: border-color .2s, background .2s;
}
.choice:hover { border-color: var(--primary); }
.choice:has(input:checked) { border-color: var(--primary); background: var(--primary-soft); font-weight: 600; }
.choice:has(input:focus-visible) { outline: 3px solid var(--primary); outline-offset: 2px; }
.options > .choice { flex: 1; justify-content: center; }

input[type="radio"] { width: 1.1rem; height: 1.1rem; accent-color: var(--primary); }

/* ===== Curseur ===== */
.range-row { display: flex; align-items: center; gap: .75rem; font-weight: 600; }
input[type="range"] { flex: 1; min-width: 0; height: 44px; accent-color: var(--primary); cursor: pointer; }

/* ===== Boutons ===== */
.actions { display: flex; flex-wrap: wrap; gap: .75rem; }

.btn {
  flex: 1 1 180px;
  font: inherit;
  font-weight: 700;
  padding: .85rem 1.5rem;
  border: 2px solid var(--primary);
  border-radius: 12px;
  cursor: pointer;
  transition: background .2s, transform .15s, box-shadow .2s;
}
.btn-primary { background: var(--primary); color: #fff; }
.btn-primary:hover { background: var(--primary-dark); box-shadow: 0 8px 20px rgba(79, 70, 229, .3); }
.btn-secondary { background: transparent; color: var(--primary-dark); }
.btn-secondary:hover { background: var(--primary-soft); }
.btn:hover { transform: translateY(-1px); }
.btn:active { transform: translateY(0); }
.btn:focus-visible { outline: 3px solid var(--text); outline-offset: 3px; }

/* ===== Accessibilité ===== */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
}

@media (prefers-reduced-motion: reduce) {
  * { transition: none !important; }
}

/* =========================================================
   Améliorations visuelles et composants interactifs
   ========================================================= */
[hidden] { display: none !important; }

:root { color-scheme: light; --bg: linear-gradient(135deg, #e0e7ff, #f8fafc 50%, #cffafe); --field: #fff; --heading: var(--primary-dark); }

:root[data-theme="dark"] {
  color-scheme: dark;
  --primary-soft: #312e81;
  --text: #e2e8f0;
  --muted: #a5b4c8;
  --border: #475569;
  --surface: #182235;
  --field: #0f172a;
  --heading: #c7d2fe;
  --error: #fca5a5;
  --success: #4ade80;
  --bg: linear-gradient(135deg, #0f172a, #1e1b4b 55%, #083344);
}

body { background: var(--bg) fixed; }
.container { animation: appear .5s ease both; }
legend { color: var(--heading); }
input:not([type="radio"]):not([type="range"]), select, textarea { background: var(--field); }
.btn-secondary { color: var(--heading); }

input.is-valid, textarea.is-valid, select.is-valid { border-color: var(--success) !important; }
input.is-invalid, textarea.is-invalid, select.is-invalid,
:root[data-theme="dark"] input:user-invalid { border-color: var(--error) !important; background: var(--field) !important; }
.error { display: block; color: var(--error); font-size: .85rem; font-weight: 600; margin-top: .25rem; }
.error:empty { margin: 0; }

/* Bouton de thème */
.toolbar { display: flex; justify-content: flex-end; margin-bottom: 1rem; }
.theme-btn { font: inherit; font-size: .85rem; color: var(--text); background: transparent; border: 1px solid var(--border); border-radius: 999px; padding: .5rem 1rem; cursor: pointer; }
.theme-btn:hover { border-color: var(--primary); }

/* Progression */
.progress-box { position: sticky; top: 0; z-index: 2; background: var(--surface); padding: .6rem 0; margin-bottom: 1rem; }
.progress-box span { font-size: .85rem; color: var(--muted); }
progress { display: block; width: 100%; height: 8px; appearance: none; border: 0; border-radius: 99px; overflow: hidden; background: var(--border); }
progress::-webkit-progress-bar { background: var(--border); }
progress::-webkit-progress-value { background: linear-gradient(90deg, #4f46e5, #06b6d4); border-radius: 99px; transition: width .35s ease; }
progress::-moz-progress-bar { background: #4f46e5; }

/* Aperçu de la carte */
.card-preview {
  --from: #4338ca; --to: #0e7490;
  max-width: 340px; aspect-ratio: 1.7; margin: 0 auto 1.5rem;
  display: flex; flex-direction: column; justify-content: space-between;
  padding: 1.25rem; border-radius: 18px; color: #fff;
  background: linear-gradient(135deg, var(--from), var(--to));
  box-shadow: 0 15px 30px rgba(15, 23, 42, .3);
  transition: transform .3s;
}
.card-preview:hover { transform: translateY(-4px) rotate(-1deg); }
.card-preview[data-type="visa"] { --from: #172554; --to: #1d4ed8; }
.card-preview[data-type="amex"] { --from: #064e3b; --to: #0f766e; }
.card-preview[data-type="mastercard"] { --from: #7c2d12; --to: #b91c1c; }
.card-top { display: flex; justify-content: space-between; align-items: center; font-weight: 800; letter-spacing: .08em; }
.chip { width: 42px; height: 30px; border-radius: 6px; background: linear-gradient(135deg, #fde68a, #d97706); }
#preview-number { font: 700 clamp(1.1rem, 5vw, 1.5rem) ui-monospace, monospace; letter-spacing: .12em; }
#preview-name { font-size: .9rem; letter-spacing: .08em; overflow-wrap: anywhere; }

/* Score et curseur */
.score { display: block; text-align: center; font-size: 1.25rem; font-weight: 700; margin-bottom: .5rem; }
.js-range { --fill: 30%; appearance: none; background: transparent; }
.js-range::-webkit-slider-runnable-track { height: 10px; border-radius: 99px; background: linear-gradient(90deg, var(--primary) var(--fill), var(--border) var(--fill)); }
.js-range::-webkit-slider-thumb { appearance: none; width: 26px; height: 26px; margin-top: -8px; border-radius: 50%; background: #fff; border: 5px solid var(--primary); box-shadow: 0 3px 8px rgba(0,0,0,.25); }
.js-range::-moz-range-track { height: 10px; border-radius: 99px; background: var(--border); }
.js-range::-moz-range-progress { height: 10px; border-radius: 99px; background: var(--primary); }
.js-range::-moz-range-thumb { width: 18px; height: 18px; border-radius: 50%; background: #fff; border: 5px solid var(--primary); }
.js-range:focus-visible { outline: 3px solid var(--primary); border-radius: 8px; }

/* Fenêtre de confirmation */
dialog { margin: auto; width: min(92vw, 420px); padding: 2rem; border: 0; border-radius: 20px; background: var(--surface); color: var(--text); text-align: center; box-shadow: 0 25px 60px rgba(0,0,0,.35); }
dialog[open] { animation: appear .3s ease; }
dialog::backdrop { background: rgba(15, 23, 42, .65); backdrop-filter: blur(4px); }
.check { width: 64px; height: 64px; margin: 0 auto 1rem; display: grid; place-items: center; border-radius: 50%; background: #15803d; color: #fff; font-size: 2rem; }
dl { display: grid; grid-template-columns: auto 1fr; gap: .5rem 1rem; margin: 1.25rem 0; text-align: left; }
dt { color: var(--muted); }
dd { font-weight: 600; text-align: right; overflow-wrap: anywhere; }
dialog .btn { width: 100%; }

.shake { animation: shake .4s; }
@keyframes appear { from { opacity: 0; transform: translateY(14px); } }
@keyframes shake { 25% { translate: -6px 0; } 75% { translate: 6px 0; } }

@media (prefers-reduced-motion: reduce) {
  * { animation: none !important; transition: none !important; }
}

/* ===== Langues ===== */
.toolbar { flex-wrap: wrap; align-items: center; gap: .6rem; }
.lang-picker, .lang-choices { display: flex; flex-wrap: wrap; gap: .4rem; }
[data-lang] { font: inherit; font-size: .85rem; min-height: 40px; padding: .4rem .8rem; color: var(--text); background: transparent; border: 1.5px solid var(--border); border-radius: 999px; cursor: pointer; }
[data-lang]:hover { border-color: var(--primary); }
[data-lang][aria-pressed="true"] { background: #4f46e5; border-color: #4f46e5; color: #fff; font-weight: 700; }
.lang-choices { flex-direction: column; margin-top: 1.25rem; }
.lang-choices [data-lang] { min-height: 52px; font-size: 1.05rem; border-radius: 12px; }
.lang-choices [aria-pressed="true"] { font-weight: 700; }
dt { text-align: start; }
dd { text-align: end; }
[dir="rtl"] body { font-family: "Segoe UI", Tahoma, "Noto Sans Arabic", system-ui, sans-serif; }
[dir="rtl"] input[dir="ltr"] { text-align: right; }

#recap dd { white-space: pre-line; }
  </style>
</head>
<body>
  <main class="container">
    <div class="toolbar">
      <div hidden class="lang-picker" role="group" aria-label="Langue / Language / اللغة">
        <button type="button" data-lang="fr" lang="fr">Français</button>
        <button type="button" data-lang="en" lang="en">English</button>
        <button type="button" data-lang="ar" lang="ar">العربية</button>
      </div>
      <button type="button" id="theme" class="theme-btn" hidden></button></div>
    <header>
      <h1>Satisfaction – Événement IEEE</h1>
      <p>Votre avis nous aide à améliorer nos prochains événements.</p>
    </header>

        <div class="progress-box" hidden>
      <span id="progress-text">0 % complété</span>
      <progress id="progress" max="100" value="0" aria-labelledby="progress-text"></progress>
    </div>

    <form id="vote" action="#" method="get">
      <fieldset>
        <legend>1- Quelle activité avez-vous préférée ?</legend>
        <label class="sr-only" for="activite">Activité préférée</label>
        <select id="activite" name="activite">
          <option value="" selected>Choisissez une activité</option>
          <option value="conference">Conférence</option>
          <option value="atelier">Atelier technique</option>
          <option value="competition">Compétition</option>
          <option value="networking">Réseautage</option>
        </select>
      </fieldset>

      <fieldset>
        <legend>2- Votre degré de satisfaction est :</legend>
        <output id="score" class="score" for="satisfaction" hidden></output>
        <div class="range-row" dir="ltr">
          <span aria-hidden="true">0%</span>
          <input type="range" id="satisfaction" class="js-range" name="satisfaction" min="0" max="100" value="30" aria-label="Degré de satisfaction, de 0 à 100 %">
          <span aria-hidden="true">100%</span>
        </div>
      </fieldset>

      <fieldset>
        <legend>3- Souhaitez-vous participer à un prochain événement IEEE ?</legend>
        <div class="options">
          <label class="choice"><input type="radio" name="participation" value="oui"> Oui</label>
          <label class="choice"><input type="radio" name="participation" value="non"> Non</label>
        </div>
      </fieldset>

      <fieldset>
        <legend>4- Vos commentaires et suggestions (facultatif)</legend>
        <label class="sr-only" for="commentaire">Commentaires et suggestions</label>
        <textarea id="commentaire" name="commentaire" rows="4" maxlength="500" dir="auto" placeholder="Qu'avez-vous aimé ? Que pouvons-nous améliorer ?"></textarea>
      </fieldset>

      <p class="error" id="vote-erreur" role="alert"></p>

      <div class="actions">
        <button type="submit" class="btn btn-primary">Envoyer</button>
        <button type="reset" class="btn btn-secondary">Annuler</button>
      </div>
    </form>
  </main>

  <dialog id="modal" aria-labelledby="modal-title">
    <div class="check" aria-hidden="true">✓</div>
    <h2 id="modal-title">Réponses validées</h2>
    <p>Démonstration : voici le récapitulatif, aucune donnée n'est envoyée.</p>
    <dl id="recap"></dl>
    <form method="dialog">
      <button class="btn btn-primary">Fermer</button>
    </form>
  </dialog>

  <dialog id="lang-modal" aria-labelledby="lang-title">
    <h2 id="lang-title" dir="ltr">🌐 Choisissez votre langue</h2>
    <p lang="en" dir="ltr">Choose your language</p>
    <p lang="ar" dir="rtl">اختر لغتك</p>
    <div class="lang-choices" role="group" aria-label="Langue / Language / اللغة">
      <button type="button" data-lang="fr" lang="fr">Français</button>
      <button type="button" data-lang="en" lang="en">English</button>
      <button type="button" data-lang="ar" lang="ar">العربية</button>
    </div>
  </dialog>

  <script>
'use strict';

/* Chaque ligne : texte français : [anglais, arabe] */
const TRANSLATIONS = {
  'Formulaire de paiement': ['Payment form', 'استمارة الدفع'],
  'Complétez vos informations pour finaliser l\'achat.': ['Enter your details to complete your purchase.', 'أكمل بياناتك لإتمام عملية الشراء.'],
  'Les champs marqués d\'un astérisque (*) sont obligatoires.': ['Fields marked with an asterisk (*) are required.', 'الحقول المميزة بعلامة (*) إجبارية.'],
  'Vos détails': ['Your details', 'بياناتك'],
  'Nom et prénom': ['Full name', 'الاسم واللقب'],
  'Votre nom et prénom ici': ['Your full name here', 'اكتب اسمك ولقبك هنا'],
  '25 caractères maximum.': ['25 characters maximum.', '25 حرفًا على الأكثر.'],
  'Email': ['Email', 'البريد الإلكتروني'],
  'Date de naissance': ['Date of birth', 'تاريخ الميلاد'],
  'Téléphone': ['Phone', 'الهاتف'],
  'Format : indicatif-numéro (ex. 216-24159357).': ['Format: country code-number (e.g. 216-24159357).', 'الصيغة: رمز البلد-الرقم (مثال: ⁦216-24159357⁩).'],
  'Adresse de livraison': ['Delivery address', 'عنوان التوصيل'],
  'Adresse': ['Address', 'العنوان'],
  'Code postal': ['Postal code', 'الترقيم البريدي'],
  '4 chiffres.': ['4 digits.', '4 أرقام.'],
  'Ville': ['City', 'المدينة'],
  'Sfax': ['Sfax', 'صفاقس'],
  'Sousse': ['Sousse', 'سوسة'],
  'Tunis': ['Tunis', 'تونس'],
  'Gabès': ['Gabes', 'قابس'],
  'Détails de la carte': ['Card details', 'بيانات البطاقة'],
  'Type de carte': ['Card type', 'نوع البطاقة'],
  'Numéro de carte': ['Card number', 'رقم البطاقة'],
  '8 chiffres.': ['8 digits.', '8 أرقام.'],
  'Code de sécurité': ['Security code', 'رمز الأمان'],
  'Nom sur la carte': ['Name on card', 'الاسم على البطاقة'],
  'Nom exact comme sur la carte': ['Name exactly as on the card', 'الاسم كما هو على البطاقة'],
  'Acheter': ['Buy', 'شراء'],
  'Formulaire validé': ['Form validated', 'تم التحقق من الاستمارة'],
  'Démonstration : aucun paiement n\'est effectué et aucune donnée n\'est envoyée.': ['Demo: no payment is made and no data is sent.', 'عرض تجريبي: لا يتم أي دفع ولا تُرسل أي بيانات.'],
  'Fermer': ['Close', 'إغلاق'],

  'Satisfaction – Événement IEEE': ['Satisfaction – IEEE Event', 'استبيان الرضا – فعالية IEEE'],
  'Votre avis nous aide à améliorer nos prochains événements.': ['Your feedback helps us improve our future events.', 'يساعدنا رأيك على تحسين فعالياتنا القادمة.'],
  '1- Quelle activité avez-vous préférée ?': ['1- Which activity did you like best?', '1- ما هو النشاط الذي أعجبك أكثر؟'],
  'Activité préférée': ['Favourite activity', 'النشاط المفضل'],
  'Choisissez une activité': ['Choose an activity', 'اختر نشاطًا'],
  'Conférence': ['Conference', 'محاضرة'],
  'Atelier technique': ['Technical workshop', 'ورشة تقنية'],
  'Compétition': ['Competition', 'مسابقة'],
  'Réseautage': ['Networking', 'التواصل وبناء العلاقات'],
  '4- Vos commentaires et suggestions (facultatif)': ['4- Your comments and suggestions (optional)', '4- ملاحظاتك واقتراحاتك (اختياري)'],
  'Commentaires et suggestions': ['Comments and suggestions', 'الملاحظات والاقتراحات'],
  'Qu\'avez-vous aimé ? Que pouvons-nous améliorer ?': ['What did you like? What can we improve?', 'ما الذي أعجبك؟ وما الذي يمكننا تحسينه؟'],
  '2- Votre degré de satisfaction est :': ['2- Your satisfaction level is:', '2- درجة رضاك هي:'],
  'Degré de satisfaction, de 0 à 100 %': ['Satisfaction level, from 0 to 100%', 'درجة الرضا من 0 إلى 100%'],
  '3- Souhaitez-vous participer à un prochain événement IEEE ?': ['3- Would you like to attend another IEEE event?', '3- هل ترغب في المشاركة في فعالية قادمة لـ IEEE؟'],
  'Oui': ['Yes', 'نعم'],
  'Non': ['No', 'لا'],
  'Envoyer': ['Send', 'إرسال'],
  'Annuler': ['Reset', 'إلغاء'],
  'Réponses validées': ['Answers validated', 'تم التحقق من الإجابات'],
  'Démonstration : voici le récapitulatif, aucune donnée n\'est envoyée.': ['Demo: here is your summary. No data is sent.', 'عرض تجريبي: هذا ملخص إجاباتك، ولا تُرسل أي بيانات.'],

  /* Textes générés par script.js */
  '☀️ Mode clair': ['☀️ Light mode', '☀️ الوضع الفاتح'],
  '🌙 Mode sombre': ['🌙 Dark mode', '🌙 الوضع الداكن'],
  '{n} % complété': ['{n}% complete', 'اكتمل {n}%'],
  '{n} / 25 caractères': ['{n} / 25 characters', 'عدد الأحرف: ⁦{n} / 25⁩'],
  'Saisissez votre nom et prénom.': ['Enter your full name.', 'أدخل اسمك ولقبك.'],
  'Saisissez un email valide, ex. nom@domaine.com.': ['Enter a valid email, e.g. name@domain.com.', 'أدخل بريدًا إلكترونيًا صحيحًا، مثل name@domain.com'],
  'Format attendu : 216-24159357.': ['Expected format: 216-24159357.', 'الصيغة المطلوبة: ⁦216-24159357⁩'],
  'Le code postal contient 4 chiffres.': ['The postal code has 4 digits.', 'يتكون الترقيم البريدي من 4 أرقام.'],
  'Le numéro de carte contient 8 chiffres.': ['The card number has 8 digits.', 'يتكون رقم البطاقة من 8 أرقام.'],
  'Le code de sécurité contient 4 chiffres.': ['The security code has 4 digits.', 'يتكون رمز الأمان من 4 أرقام.'],
  'Saisissez le nom écrit sur la carte.': ['Enter the name written on the card.', 'أدخل الاسم المكتوب على البطاقة.'],
  'Valeur invalide.': ['Invalid value.', 'قيمة غير صحيحة.'],
  'VOTRE NOM': ['YOUR NAME', 'اسمك'],
  'CARTE': ['CARD', 'بطاقة'],
  'Nom': ['Name', 'الاسم'],
  'Carte': ['Card', 'البطاقة'],
  'Très insatisfait': ['Very dissatisfied', 'غير راضٍ إطلاقًا'],
  'Insatisfait': ['Dissatisfied', 'غير راضٍ'],
  'Neutre': ['Neutral', 'محايد'],
  'Satisfait': ['Satisfied', 'راضٍ'],
  'Très satisfait': ['Very satisfied', 'راضٍ جدًا'],
  'Répondez à la question 3 avant d\'envoyer.': ['Answer question 3 before sending.', 'أجب عن السؤال 3 قبل الإرسال.'],
  'Satisfaction': ['Satisfaction', 'درجة الرضا'],
  'Répondez à la question 1 avant d\'envoyer.': ['Answer question 1 before sending.', 'أجب عن السؤال 1 قبل الإرسال.'],
  'Prochaine participation': ['Attend again', 'المشاركة القادمة'],
  'Commentaire': ['Comment', 'الملاحظة']
};

const LANGS = ['fr', 'en', 'ar'];
let lang = 'fr';

/* t('texte français', { n: 5 }) renvoie le texte dans la langue choisie */
function t(text, values = {}) {
  const row = TRANSLATIONS[text];
  const result = lang === 'fr' || !row ? text : row[lang === 'en' ? 0 : 1];
  return result.replace(/\{(\w+)\}/g, (match, key) => values[key]);
}

/* Mémoriser les textes français de la page avant toute modification */
const textNodes = [];
const walker = document.createTreeWalker(document.documentElement, NodeFilter.SHOW_TEXT);
while (walker.nextNode()) {
  const node = walker.currentNode;
  const key = node.textContent.trim();
  if (TRANSLATIONS[key]) textNodes.push({ node, key, original: node.textContent });
}
const attributes = [];
['placeholder', 'aria-label'].forEach(name => {
  document.querySelectorAll(`[${name}]`).forEach(el => {
    const key = el.getAttribute(name);
    if (TRANSLATIONS[key]) attributes.push({ el, name, key });
  });
});

function applyLanguage(next) {
  lang = LANGS.includes(next) ? next : 'fr';
  document.documentElement.lang = lang;
  document.documentElement.dir = lang === 'ar' ? 'rtl' : 'ltr';
  textNodes.forEach(({ node, key, original }) => {
    node.textContent = original.replace(key, () => t(key));
  });
  attributes.forEach(({ el, name, key }) => el.setAttribute(name, t(key)));
  // script.js met à jour les textes dynamiques
  document.dispatchEvent(new Event('languagechange'));
}

  </script>
  <script>
'use strict';

const $ = (s, el = document) => el.querySelector(s);
const $$ = (s, el = document) => [...el.querySelectorAll(s)];
const form = $('form');

/* ===== Thème clair / sombre ===== */
const themeBtn = $('#theme');
function setTheme(theme) {
  document.documentElement.dataset.theme = theme;
  themeBtn.textContent = t(theme === 'dark' ? '☀️ Mode clair' : '🌙 Mode sombre');
}
let saved;
try { saved = localStorage.getItem('theme'); } catch (e) {}
setTheme(saved || (matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light'));
themeBtn.hidden = false;
themeBtn.addEventListener('click', () => {
  const next = document.documentElement.dataset.theme === 'dark' ? 'light' : 'dark';
  setTheme(next);
  try { localStorage.setItem('theme', next); } catch (e) {}
});

/* ===== Fenêtre de confirmation ===== */
const modal = $('#modal');
function showModal(rows) {
  const list = $('#recap');
  list.replaceChildren();
  rows.forEach(([key, value]) => {
    const dt = document.createElement('dt');
    const dd = document.createElement('dd');
    dt.textContent = t(key);
    dd.textContent = value; // textContent : aucune injection HTML possible
    dd.dir = 'auto';
    list.append(dt, dd);
  });
  modal.showModal();
}

/* ===== Barre de progression ===== */
function setProgress(done, total) {
  const percent = Math.round((done / total) * 100);
  $('#progress').value = percent;
  $('#progress-text').textContent = t('{n} % complété', { n: percent });
}
$('.progress-box').hidden = false;

/* ===================== Exercice 1 : paiement ===================== */
if (form.id === 'payment') {
  form.noValidate = true; // la validation HTML reste active si JavaScript est désactivé
  const fields = $$('input:not([type="radio"]), textarea, select', form);
  const required = fields.filter(f => f.required);

  const messages = {
    nom: 'Saisissez votre nom et prénom.',
    email: 'Saisissez un email valide, ex. nom@domaine.com.',
    tel: 'Format attendu : 216-24159357.',
    cp: 'Le code postal contient 4 chiffres.',
    numero: 'Le numéro de carte contient 8 chiffres.',
    code: 'Le code de sécurité contient 4 chiffres.',
    titulaire: 'Saisissez le nom écrit sur la carte.'
  };

  fields.forEach(field => {
    const error = document.createElement('small');
    error.className = 'error';
    error.id = field.id + '-erreur';
    error.setAttribute('aria-live', 'polite');
    field.closest('li').append(error);
    const described = field.getAttribute('aria-describedby');
    field.setAttribute('aria-describedby', [described, error.id].filter(Boolean).join(' '));
  });

  const isValid = f => f.checkValidity() && !(f.required && !f.value.trim());

  function validate(field) {
    const ok = isValid(field);
    const filled = field.value.trim() !== '';
    field.classList.toggle('is-invalid', !ok);
    field.classList.toggle('is-valid', ok && filled);
    field.setAttribute('aria-invalid', String(!ok));
    $('#' + field.id + '-erreur').textContent = ok ? '' : t(messages[field.id] || 'Valeur invalide.');
    return ok;
  }

  /* Filtrage des saisies numériques */
  const digits = (value, max) => value.replace(/\D/g, '').slice(0, max);
  ['cp', 'numero', 'code'].forEach(id => {
    const el = $('#' + id);
    const max = el.maxLength;
    el.removeAttribute('maxlength'); // évite de tronquer un collage contenant des espaces
    el.addEventListener('input', () => { el.value = digits(el.value, max); });
  });

  /* Téléphone : tiret ajouté automatiquement après l'indicatif */
  const tel = $('#tel');
  tel.addEventListener('input', () => {
    const d = digits(tel.value, 11);
    tel.value = d.length > 3 ? d.slice(0, 3) + '-' + d.slice(3) : d;
  });

  /* Compteurs de caractères */
  ['nom', 'titulaire'].forEach(id => {
    const el = $('#' + id);
    const counter = $('#' + id + '-aide');
    el.addEventListener('input', () => renderCounter(el, counter));
  });
  function renderCounter(el, counter) {
    counter.textContent = el.value
      ? t('{n} / 25 caractères', { n: el.value.length })
      : t('25 caractères maximum.');
  }

  /* Aperçu de la carte */
  function updateCard() {
    const number = $('#numero').value.padEnd(8, '•');
    $('#preview-number').textContent = number.replace(/(.{4})(?=.)/g, '$1 ');
    $('#preview-name').textContent = $('#titulaire').value.toUpperCase() || t('VOTRE NOM');
    const type = $('input[name="type_carte"]:checked', form);
    $('#preview-type').textContent = type ? type.parentElement.textContent.trim() : t('CARTE');
    $('.card-preview').dataset.type = type ? type.value : '';
  }
  $('.card-preview').hidden = false;

  function refresh() {
    setProgress(required.filter(isValid).length, required.length);
    updateCard();
  }

  fields.forEach(field => {
    field.addEventListener('blur', () => validate(field));
    field.addEventListener('input', () => {
      if (field.classList.contains('is-invalid') || field.classList.contains('is-valid')) validate(field);
    });
  });
  form.addEventListener('input', refresh);
  form.addEventListener('change', refresh);

  form.addEventListener('submit', event => {
    event.preventDefault();
    const invalid = fields.filter(f => !validate(f));
    if (invalid.length) {
      invalid[0].focus();
      form.classList.remove('shake');
      void form.offsetWidth; // relance l'animation
      form.classList.add('shake');
      return;
    }
    showModal([
      ['Nom', $('#nom').value],
      ['Email', $('#email').value],
      ['Ville', $('#ville').selectedOptions[0].textContent],
      ['Carte', '•••• ' + $('#numero').value.slice(-4)]
    ]);
  });

  modal.addEventListener('close', () => {
    form.reset();
    fields.forEach(f => {
      f.classList.remove('is-valid', 'is-invalid');
      f.removeAttribute('aria-invalid');
      $('#' + f.id + '-erreur').textContent = '';
    });
    ['nom', 'titulaire'].forEach(id => renderCounter($('#' + id), $('#' + id + '-aide')));
    refresh();
  });

  document.addEventListener('languagechange', () => {
    ['nom', 'titulaire'].forEach(id => renderCounter($('#' + id), $('#' + id + '-aide')));
    fields
      .filter(f => f.classList.contains('is-valid') || f.classList.contains('is-invalid'))
      .forEach(validate);
    refresh();
  });

  refresh();
}

/* ===================== Exercice 2 : vote ===================== */
if (form.id === 'vote') {
  const range = $('#satisfaction');
  const output = $('#score');
  const formError = $('#vote-erreur');
  let rated = false;
  let errorKey = '';
  output.hidden = false;

  const getAnswer = () => $('input[name="participation"]:checked', form);

  function updateScore() {
    const v = Number(range.value);
    const [emoji, label] =
      v < 20 ? ['😠', 'Très insatisfait'] :
      v < 40 ? ['🙁', 'Insatisfait'] :
      v < 60 ? ['😐', 'Neutre'] :
      v < 80 ? ['🙂', 'Satisfait'] : ['🤩', 'Très satisfait'];
    output.textContent = `${emoji} ${v} % · ${t(label)}`;
    range.style.setProperty('--fill', v + '%');
    range.setAttribute('aria-valuetext', `${v} %, ${t(label)}`);
  }

  function updateProgress() {
    // le commentaire est facultatif : il n'est pas compté
    setProgress(($('#activite').value ? 1 : 0) + (rated ? 1 : 0) + (getAnswer() ? 1 : 0), 3);
  }

  range.addEventListener('input', () => { rated = true; updateScore(); updateProgress(); });
  form.addEventListener('change', () => { formError.textContent = ''; updateProgress(); });

  form.addEventListener('submit', event => {
    event.preventDefault();
    const activity = $('#activite');
    if (!activity.value) {
      errorKey = 'Répondez à la question 1 avant d\'envoyer.';
      formError.textContent = t(errorKey);
      activity.focus();
      return;
    }
    const answer = getAnswer();
    if (!answer) {
      errorKey = 'Répondez à la question 3 avant d\'envoyer.';
      formError.textContent = t(errorKey);
      $('input[name="participation"]', form).focus();
      return;
    }
    const rows = [
      ['Activité préférée', activity.selectedOptions[0].textContent],
      ['Satisfaction', range.value + ' %'],
      ['Prochaine participation', t(answer.value === 'oui' ? 'Oui' : 'Non')]
    ];
    const comment = $('#commentaire').value.trim();
    if (comment) rows.push(['Commentaire', comment]);
    showModal(rows);
  });

  form.addEventListener('reset', () => {
    // attendre que le navigateur restaure les valeurs par défaut
    setTimeout(() => { rated = false; formError.textContent = ''; updateScore(); updateProgress(); });
  });

  modal.addEventListener('close', () => form.reset());

  document.addEventListener('languagechange', () => {
    if (formError.textContent) formError.textContent = t(errorKey);
    updateScore();
    updateProgress();
  });

  updateScore();
  updateProgress();
}

/* ===== Choix de la langue (après l'initialisation de la page) ===== */
const langModal = $('#lang-modal');
const langButtons = $$('[data-lang]');
document.addEventListener('languagechange', () => {
  setTheme(document.documentElement.dataset.theme);
  langButtons.forEach(b => b.setAttribute('aria-pressed', String(b.dataset.lang === lang)));
});

let savedLang;
try { savedLang = localStorage.getItem('lang'); } catch (e) {}
$('.lang-picker').hidden = false;
applyLanguage(savedLang);

langButtons.forEach(button => {
  button.addEventListener('click', () => {
    applyLanguage(button.dataset.lang);
    try { localStorage.setItem('lang', lang); } catch (e) {}
    if (langModal.open) langModal.close();
  });
});

// Première visite : demander à l'utilisateur de choisir
if (!LANGS.includes(savedLang)) langModal.showModal();

  </script>
</body>
</html>
