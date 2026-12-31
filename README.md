w<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Komando: portfolio projektanta gier</title>
<meta name="description" content="Systemy TTRPG, decyzje projektowe i teksty narracyjne.">

<script>
/* ╔══════════════════════════════════════════════════════════════╗
   ║  TREŚĆ STRONY. Zmieniasz tylko ten blok, reszta sama się     ║
   ║  ułoży.                                                      ║
   ║                                                              ║
   ║  • Tekst wpisuj między `odwrócone apostrofy`. Mogą być       ║
   ║    w nim entery, cudzysłowy i myślniki.                      ║
   ║  • Nowa pozycja: skopiuj cały klocek { ... }, i wklej niżej. ║
   ║  • Po każdym polu i po każdym klocku musi być przecinek.     ║
   ║  • Puste pole `` po prostu się nie pokaże.                   ║
   ╚══════════════════════════════════════════════════════════════╝ */
const TRESC = {

  nazwa:   `Komando`,
  opis:    `Projektuję gry fabularne i wideo: mechanikę, świat i opowieści o Rebis; złączeniu przeciwieństw.`,
  cytat:   `Bo piękno na to jest, by zachwycało
Do pracy – praca, by się zmartwychwstało.`,
  zrodlo:  `Cyprian Norwid, Promethidion`,
  kontakt: ``,   // e-mail albo link https://, widoczny na dole strony


  /* ───────────── 1. LINKI DO GOOGLE DOCS ─────────────
     link   – wklej adres z przycisku „Udostępnij” w Google Docs
     tytul  – nazwa dokumentu
     podpis – Twój podpis pod linkiem
     stan   – np. `wersja 0.8`, `w testach` (opcjonalnie)      */
  dokumenty: [
    {
      link:   `https://docs.google.com/document/d/1tvmMF8KMCBUsSNETnbh9d2MB30bjAq5M/edit`,
      tytul:  `Koszt Boskiej Alchemii: podręcznik`,
      podpis: `Taktyczny system TTRPG o alchemii, która zawsze coś zabiera. Klasy, walka, rzemiosło, modyfikacje duszy.`,
      stan:   ``,
    },
    {
      link:   `https://docs.google.com/document/d/1ANBSrAcI5YMY16cA4Ae-iTqGC9grZl1xL1yYmspt0BA/edit?tab=t.0`,
      tytul:  `Koszt Boskiej Alchemii: Księga Lore`,
      podpis: `Świat Primorii spisany głosem Historii, bogini konsekwencji. Bogowie, państwa, mity i archiwa rodziny królewskiej.`,
      stan:   ``,
    },
    {
      link:   `https://docs.google.com/document/d/1rO8T5EjxJLN37Z8u3lgZ_oK83vVkCxhgiouYfi7uUAo/edit?tab=t.0`,
      tytul:  `NecroCore`,
      podpis: `Sakralny dieselpunk o duszach w mechanicznych naczyniach. Świat rozdarty między wieloma rękami, przez każde trzymana.`,
      stan:   ``,
    },
    {
      link:   `https://docs.google.com/document/d/1NkTXmJOFVEs87JkaSLCpzC3f9BQQ5r43sUzU0xyoSgU/edit?tab=t.0`,
      tytul:  `Opowieści`,
      podpis: `Zbiór scen i krótkich historii ze światów Primorii i NecroCore.`,
      stan:   ``,
    },
  ],


  /* ───────────── 2. WYTŁUMACZENIE DESIGNERSKIE ─────────────
     problem – co było do rozwiązania
     decyzja – co zrobiłeś i dlaczego
     cena    – co przez to straciłeś albo co zostało trudne
     tabela  – opcjonalnie, wiersze [ `lewa`, `prawa` ]         */
  wyjasnienia: [
    {
      tytul:   `Ta sama moc, pięć różnych cen`,
      gra:     `Koszt Boskiej Alchemii`,
      problem: `Gracz, który chce być najlepszy w jednej rzeczy, płaci za każdy kolejny punkt coraz więcej: pierwszy kosztuje 75 exp, dziesiąty już 300. Chciałem dać mu skrót, który nie będzie darmowy.`,
      decyzja: `Modyfikacje duszy omijają koszt doświadczenia, ale zabierają coś z ciała, duszy albo swobody postaci. Każdy rodzaj daje podobny zysk i ma inną cenę, więc wybór mówi, kim postać jest gotowa się stać.`,
      tabela: [
        [`Runa`,             `Może zostać zerwana przy trafieniu krytycznym`],
        [`Klątwa`,           `Zabiera inną statystykę`],
        [`Błogosławieństwo`, `Wymaga przysięgi, a złamana odbiera dar`],
        [`Mutacja`,          `Zostawia ślad i obniża redukcję obrażeń`],
        [`Proteza`,          `Potrzebuje paliwa, bez niego osłabia duszę`],
      ],
      cena:    `Pięć podsystemów to więcej zasad do zapamiętania, a cen opartych na fabule nie da się porównać samą liczbą.`,
    },
    {
      tytul:   `Trzy kości zamiast jednej`,
      gra:     `Koszt Boskiej Alchemii i NecroCore`,
      problem: `Na jednej kości każdy wynik jest równie prawdopodobny, więc szczęście łatwo przykrywa plan.`,
      decyzja: `Suma 3d10 skupia się wokół środka: dwie trzecie rzutów wypada między 12 a 21. Skrajne wyniki są rzadkie, więc o powodzeniu częściej decydują przygotowanie, statystyki i pozycja niż sam rzut.`,
      tabela:  [],
      cena:    `Dodawanie trzech kości trwa dłużej, a każdy punkt premii w okolicy środka waży dużo i trzeba go pilnować.`,
    },
    {
      tytul:   `Fikcja koroną, mechanika głową`,
      gra:     `NecroCore`,
      problem: `Lista umiejętności potrafi zamienić się w listę jedynych rzeczy, które wolno zrobić.`,
      decyzja: `Jeśli opis gracza ma sens i postać by to potrafiła, rzut nie jest potrzebny. Działa to też w drugą stronę: Sęp nie znajdzie nic w pustym pokoju, nawet przy trzech dziesiątkach. Akcja bez rzutu nadal kosztuje alchemię, czas, ossaty albo maskę.`,
      tabela:  [],
      cena:    `Więcej zależy od osądu Mistrza Gry, dlatego gracze mają prawo do jednej obiekcji.`,
    },
  ],


  /* ───────────── 3. TEKSTY NARRACYJNE ─────────────
     link  – wklej adres z Google Docs, pojawi się przycisk „Otwórz tekst”
     tytul – nazwa tekstu
     swiat – z jakiego świata lub gry pochodzi
     stan  – np. `szkic`, `piszę`, `do poprawy`, `skończone`
     opis  – jedno lub dwa zdania podpisu
     tekst – opcjonalnie, całość do czytania na stronie
             (pusta linia = nowy akapit)                       */
  teksty: [
    {
      link:  ``,
      tytul: `Warkocz`,
      swiat: `Primoria, Archiwa rodziny królewskiej`,
      stan:  ``,
      opis:  `Tessera przegrała pojedynek z siostrą i uważa, że miłość powinna dawać fory.`,
      tekst: `
Siedziały w pałacu w Augmaterii. Nefertari delikatnie czesała włosy Tessery. Siedemnastoletnia dziewczyna płakała w jej uda.

— Czekaj, aż będziesz gotowa. Wypłacz się, a potem porozmawiamy.

Tessera wytarła nos i oczy w szatę Nefertari. Ta nie zwracała na to uwagi. Podsunęła jedynie poduszkę pod jej kolana.

— Już? Jeszcze trochę, czy chcesz poczekać?

Mówiła delikatnie, układając jej warkocz — identyczny jak ten, który sama nosiła. Przyglądała się włosom, białym od eksperymentów z nigredo.

— Aurora była wredna dla mnie, nie pozwalała mi wygrać. Ciągle dawała mi szablą po nadgarstku.

Uśmiechnęła się delikatnie.

— A gdyby pozwoliła ci wygrać, byłabyś zadowolona?

Tessera odwróciła wzrok, znów wciskając twarz w swoją matkę.

— Przynajmniej byłoby fair.

— Na pewno? Gdyby któryś z żołnierzy miał cel bliżej niż ty, to byłoby fair?

Podniosła oczy i sama lekko się podniosła. Poprawiła suknię. Teraz przytulała się do ręki matki, gdy ta delikatnie masowała jej policzek.

— Raczej nie. Dalszy cel wymaga, by podnieść broń wyżej i przytrzymać oddech. Każdy się stresuje, gdy walczymy na celność.

— Więc teraz — czy Aurora powinna dać ci wygrać?

Ta znów ukryła twarz w jej nogach.

— Gdyby mnie kochała, to by dała.

Tym razem jednak zachichotała, uderzając nogami. Nefertari dalej drapała ją po włosach.

— To idź do niej. Pójdę z wami. Obie was jeszcze czegoś nauczę.
`,
    },
    {
      link:  ``,
      tytul: `Notatki badacza zgnilizny`,
      swiat: `NecroCore`,
      stan:  ``,
      opis:  `Zaraza miała trawić tylko mięso. Na skraju miasta ktoś znajduje ją w pustych rdzeniach, a ona prosi, by ją kochać.`,
      tekst: `
„Nie rozumiem tego. Ponoć zaraza trawiła tylko mięso. A jednak na skrajach miasta, w opuszczonych budynkach, znajduję pustaki z rdzeniami pełnymi zgnilizny. Słyszałem od nich tylko ciche »Chodź, pomogę ci«, »Proszę, czy za mało robię?« i »Daj mi cię kochać«.

Słuchałem raz nagrań z objawień. To brzmiało jak głos Tessery, ale młodszy i powykręcany. Obsesyjny i pusty.

Byli tam też... »kultyści«? Tak mogę ich tylko nazwać, nie wiem, czym byli. Spokojni. Rozmawiałem z nimi, choć brzmiało to jak majaczenie. Pytałem, kogo kochają. Nie umieli odpowiedzieć.”

Synteza rozmów: „Pragnę dać jej dar. Ten, który dała, gdy połączyła absolutną miłość z absolutną mocą. Czy matka pozwoliłaby żyć dziecku w świecie, który go nie chce? Czemu dawać takim istnieć? Oddaj się jej miłości, prawdziwej i absolutnej.”

Notatki znaleziono w spalonych fragmentach. Ciało scholastyka leżało obok pocisku pełnego zgnilizny. W zębach trzymał symbol Tessery.
`,
    },

    /* PUSTY KLOCEK DO SKOPIOWANIA (wklej go nad tym komentarzem)
    {
      link:  ``,
      tytul: ``,
      swiat: ``,
      stan:  `szkic`,
      opis:  ``,
      tekst: `
`,
    },
    */
  ],
};
/* ═══════════════ KONIEC TREŚCI. Niżej jest wygląd i działanie. ═══════════════ */
</script>

<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Alegreya:wght@400;700&family=Alegreya+Sans:wght@400;700&family=Limelight&display=swap">
<style>
/* Kolory całej strony */
:root{--jasne:#f2c555;--pole:#c4933a;--noc:#0a0a0a;--grafit:#2b2b2b;--kosc:#f3f0e8}
*{box-sizing:border-box;min-width:0}
html{scroll-behavior:smooth;background:var(--noc)}
body{margin:0;background:var(--noc);color:var(--kosc);color-scheme:dark;font:18px/1.6 Alegreya,Georgia,serif;overflow-x:clip}
h1,h2,h3{font-family:Limelight,Georgia,serif;font-weight:400;line-height:1.1;margin:0;text-wrap:balance;overflow-wrap:break-word}
h2{font-size:clamp(32px,5vw,50px);margin-bottom:clamp(26px,4vw,46px)}
h3{font-size:clamp(23px,2.6vw,29px)}
p{margin:0}a{color:inherit;text-underline-offset:4px}
[hidden]{display:none!important}
.srodek{max-width:1200px;margin-inline:auto;padding-inline:max(18px,4vw)}
section{padding-block:clamp(52px,7vw,92px)}
.mala,.guzik,label,nav,dt,summary,footer{font-family:"Alegreya Sans",system-ui,sans-serif}
.mala{font-size:16px;line-height:1.4}
.guzik{display:inline-flex;align-items:center;justify-content:center;min-height:46px;padding:9px 20px;background:var(--jasne);color:var(--noc);font-size:17px;font-weight:700;text-decoration:none}
.guzik:hover{background:var(--kosc)}
:focus-visible{outline:3px solid var(--kosc);outline-offset:3px}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}*{transition:none!important}}

/* Góra strony: wieżowiec art deco w czerni, złocie i szarości */
#gora{position:relative;background:linear-gradient(#0a0a0a 0,#232323 40%,#4a4a4a 60%,#363636 72%,#161616 100%);padding-top:20px;border-bottom:6px solid var(--jasne);overflow:hidden}
#gora .srodek{position:relative;z-index:1;min-height:min(840px,96vh);display:flex;flex-direction:column}
nav{display:flex;flex-wrap:wrap;gap:0 26px;font-size:17px}
nav a{display:inline-flex;align-items:center;min-height:44px}
.lewa{width:54%;margin-block:auto;padding-block:36px 56px}
h1{font-size:clamp(48px,6.4vw,84px)}
#opis{font-size:20px;line-height:1.45;max-width:38ch;margin-top:14px}
figure{margin:clamp(40px,6vw,72px) 0 0}
blockquote{margin:0;font:400 clamp(26px,3vw,38px)/1.25 Limelight,Georgia,serif;color:var(--jasne);text-wrap:balance}
blockquote span{display:block}blockquote span+span{margin-top:12px}
figcaption{margin-top:18px;font:700 18px/1.4 "Alegreya Sans",system-ui,sans-serif}
#wieza{position:absolute;bottom:0;right:max(-30px,calc(50% - 640px));width:46%;height:100%;display:block}
@media(max-width:860px){#gora .srodek{min-height:0}.lewa{width:auto;padding-block:26px 20px}#wieza{position:static;width:100%;height:480px;margin-top:10px}}

/* Dokumenty */
.dok{display:grid;grid-template-columns:minmax(0,5fr) minmax(0,6fr) 190px;gap:10px 36px;align-items:center;padding-block:26px;border-top:1px solid #4a4a4a}
.dok:last-child{border-bottom:1px solid #4a4a4a}
.dok h3{color:var(--jasne)}.dok .mala{margin-top:6px;color:#bdbdbd}
.dok>:last-child{justify-self:end}
.brak{color:#bdbdbd}
@media(max-width:860px){.dok{grid-template-columns:minmax(0,1fr)}.dok>:last-child{justify-self:start;margin-top:6px}}

/* Wytłumaczenie designerskie */
#projekt{background:var(--pole);color:var(--noc)}
#projekt :focus-visible{outline-color:var(--noc)}
.wyj{display:grid;grid-template-columns:minmax(0,4fr) minmax(0,8fr);gap:18px 56px;padding-block:38px;border-top:6px double var(--noc)}
.wyj:last-child{padding-bottom:0}
.wyj h3{font-size:clamp(26px,3vw,36px)}.wyj .mala{margin-top:10px}
dl{margin:0}dt{font-weight:700;font-size:17px}dd{margin:2px 0 20px;max-width:66ch}
.wyj dl:last-child>dd:last-child{margin-bottom:0}
.ceny{width:100%;border-collapse:collapse;margin:0 0 22px;background:var(--noc);color:var(--kosc);line-height:1.35}
.ceny th,.ceny td{padding:12px 18px;text-align:left;vertical-align:baseline;border-top:1px solid #454545}
.ceny tr:first-child>*{border-top:0}.ceny th{font:400 20px/1.2 Limelight,Georgia,serif;color:var(--jasne);width:34%}
@media(max-width:860px){.wyj{grid-template-columns:minmax(0,1fr)}}
@media(max-width:560px){.ceny th,.ceny td{display:block;width:auto;padding:12px 16px 0}.ceny td{border:0;padding:2px 16px 12px}}

/* Teksty narracyjne */
#teksty{background:var(--grafit)}
.op{max-width:860px;margin-inline:auto;padding-block:30px;border-top:1px solid #6e6e6e}
#teksty h2{max-width:860px;margin-inline:auto}
.op h3{color:var(--jasne);font-size:clamp(26px,3vw,34px)}
.op .mala{margin:8px 0 12px;color:#cfcfcf}
.op>p:not(.mala){font-size:20px;line-height:1.5}
summary{display:inline-flex;align-items:center;min-height:46px;padding:8px 20px;margin-top:18px;border:2px solid var(--jasne);color:var(--jasne);font-size:17px;font-weight:700;cursor:pointer;list-style:none}
summary::-webkit-details-marker{display:none}
summary:hover{background:var(--jasne);color:var(--noc)}
summary::before{content:"Czytaj"}[open]>summary::before{content:"Zwiń"}
.tekst{padding-top:26px;font-size:19px;line-height:1.7;max-width:66ch}.tekst p{margin-bottom:1em}
.op .guzik{margin:18px 12px 0 0}
footer .srodek{display:flex;flex-wrap:wrap;gap:8px 30px;justify-content:space-between;padding-block:28px;font-size:17px}
#blad{background:#f8d7c8;color:#4a0f06;padding:20px;font:18px/1.5 system-ui,sans-serif}
</style>
</head>
<body>
<div id="blad" role="alert" hidden>W bloku TREŚĆ jest błąd, więc strona nie mogła się ułożyć. Najczęściej brakuje przecinka po polu lub klocku albo zamykającego znaku `. Dokładną linię pokaże konsola przeglądarki (F12).</div>

<header id="gora"><div class="srodek">
  <nav aria-label="Działy"><a href="#dokumenty">Dokumenty</a><a href="#projekt">Decyzje projektowe</a><a href="#teksty">Teksty narracyjne</a></nav>
  <div class="lewa">
    <h1 id="nazwa"></h1><p id="opis"></p>
    <figure id="motto"><blockquote id="cytat"></blockquote><figcaption id="zrodlo"></figcaption></figure>
  </div></div>
  <svg id="wieza" viewBox="0 0 560 900" preserveAspectRatio="xMidYMax meet" aria-hidden="true"></svg>
</header>
<main>
<section id="dokumenty"><div class="srodek"><h2>Dokumenty</h2><div id="l-dok"></div></div></section>
<section id="projekt"><div class="srodek"><h2>Dlaczego tak to zaprojektowałem</h2><div id="l-wyj"></div></div></section>
<section id="teksty"><div class="srodek"><h2>Teksty narracyjne</h2><div id="l-op"></div></div></section>
</main>
<footer><div class="srodek"><span id="stopka"></span><span id="kontakt"></span><a href="#gora">Na górę</a></div></footer>

<script>
{
const $ = id => document.getElementById(id);
if (typeof TRESC === 'undefined') $('blad').hidden = false;
else {
  // Zamienia znaki specjalne, żeby treść nigdy nie zadziałała jak kod HTML
  const esc = s => String(s ?? '').trim().replace(/[&<>"']/g, c => '&#' + c.charCodeAt(0) + ';');
  // Przepuszcza tylko poprawne adresy https
  const adres = s => {
    s = String(s ?? '').trim();
    if (!s) return '';
    if (!/^[a-z][a-z0-9+.-]*:/i.test(s)) s = 'https://' + s;
    try { const u = new URL(s); return u.protocol === 'https:' ? u.href : ''; } catch { return ''; }
  };
  const guzik = (link, napis, tytul) => `<a class="guzik" href="${esc(link)}" target="_blank" rel="noopener noreferrer" aria-label="${esc(napis + ': ' + tytul)}">${napis}</a>`;
  const mala = (...t) => { t = t.map(esc).filter(Boolean); return t.length ? `<p class="mala">${t.join(', ')}</p>` : ''; };
  const akapity = t => String(t ?? '').trim().split(/\n\s*\n/).filter(Boolean).map(p => `<p>${esc(p).replace(/\n/g, '<br>')}</p>`).join('');
  const lista = (id, dane, wzor) => { $(id).innerHTML = (dane || []).map(wzor).join(''); $(id).closest('section').hidden = !(dane || []).length; document.querySelector(`nav a[href="#${$(id).closest('section').id}"]`).hidden = !(dane || []).length; };

  $('nazwa').textContent = $('stopka').textContent = TRESC.nazwa;
  $('opis').textContent = TRESC.opis;
  document.title = TRESC.nazwa + ': portfolio projektanta gier';
  const k = (TRESC.kontakt || '').trim(), mail = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(k), kl = mail ? 'mailto:' + k : /^https:/i.test(k) ? adres(k) : '';
  $('kontakt').innerHTML = kl ? `<a href="${esc(kl)}" rel="noopener noreferrer">${esc(k)}</a>` : esc(k);

  lista('l-dok', TRESC.dokumenty, d => {
    const l = adres(d.link);
    return `<article class="dok"><div><h3>${esc(d.tytul)}</h3>${mala(d.stan)}</div><p>${esc(d.podpis)}</p>${l ? guzik(l, 'Otwórz dokument', d.tytul) : '<span class="mala brak">Link pojawi się wkrótce</span>'}</article>`;
  });

  const pole = (nazwa, t) => String(t ?? '').trim() ? `<dt>${nazwa}</dt><dd>${esc(t)}</dd>` : '';
  lista('l-wyj', TRESC.wyjasnienia, w => `<article class="wyj"><div><h3>${esc(w.tytul)}</h3>${mala(w.gra)}</div><div><dl>${pole('Problem', w.problem)}${pole('Decyzja', w.decyzja)}</dl>${w.tabela?.length ? `<table class="ceny">${w.tabela.map(([a, b]) => `<tr><th scope="row">${esc(a)}</th><td>${esc(b)}</td></tr>`).join('')}</table>` : ''}<dl>${pole('Co za to płacę', w.cena)}</dl></div></article>`);

  lista('l-op', TRESC.teksty, o => {
    const l = adres(o.link), t = akapity(o.tekst);
    return `<article class="op"><h3>${esc(o.tytul)}</h3>${mala(o.swiat, o.stan)}<p>${esc(o.opis)}</p>${l ? guzik(l, 'Otwórz tekst', o.tytul) : t ? '' : '<p class="mala">Link pojawi się wkrótce</p>'}${t ? `<details><summary aria-label="Tekst: ${esc(o.tytul)}"></summary><div class="tekst">${t}</div></details>` : ''}</article>`;
  });

  // Cytat: każda linia z bloku TRESC to osobny wers
  $('cytat').innerHTML = String(TRESC.cytat || '').trim().split('\n').map(w => `<span>${esc(w)}</span>`).join('');
  $('zrodlo').textContent = TRESC.zrodlo || '';
  $('motto').hidden = !String(TRESC.cytat || '').trim();

  // Wieżowiec: łuki rysowane od najwyższego do najniższego, każdy kolejny zasłania poprzedni
  {
    const X = 280, f = n => n.toFixed(1);
    // [y szczytu, połowa szerokości, wysokość łuku, liczba okien]
    const luki = [[128, 34, 100, 3], [196, 58, 130, 5], [276, 86, 160, 5], [368, 118, 190, 7], [472, 152, 215, 9], [588, 190, 235, 11]];
    const luk = (y, w, h) => `M${X - w} 900V${y + h}A${w} ${h} 0 0 1 ${X + w} ${y + h}V900Z`;
    let g = `<defs><linearGradient id="swiatlo" gradientUnits="userSpaceOnUse" x1="0" y1="110" x2="0" y2="900"><stop offset="0" stop-color="#bdb39a"/><stop offset=".4" stop-color="#e3b852"/><stop offset=".75" stop-color="#ffd76a"/><stop offset="1" stop-color="#d99a2b"/></linearGradient>
      <linearGradient id="stal"><stop offset="0" stop-color="#0d0d0d"/><stop offset=".25" stop-color="#6a6a6a"/><stop offset=".5" stop-color="#2a2a2a"/><stop offset=".78" stop-color="#7a7a7a"/><stop offset="1" stop-color="#0d0d0d"/></linearGradient></defs>
      <path d="M${X - 2} 0h4l5 60 9 80h-32l9-80Z" fill="url(#stal)"/><path d="M${X} 6v110" stroke="#f2c555" stroke-width="2"/>`;
    luki.forEach(([y, w, h, okna], i) => {
      const cy = y + h, p = (k, r) => [f(X + Math.sin(k) * w * r), f(cy - Math.cos(k) * h * r)];
      const ramka = 8 + i * 1.6;
      g += `<path d="${luk(y - ramka, w + ramka, h + ramka * .4)}" fill="url(#stal)"/><path d="${luk(y, w, h)}" fill="url(#swiatlo)"/>`;
      // płyty: promienie i pierścienie
      let d = '';
      for (let k = -90; k <= 90; k += 180 / (14 + i * 4)) d += `M${p(k * Math.PI / 180, .3)}L${p(k * Math.PI / 180, 1)}`;
      for (const r of [.9, .78, .66]) d += `M${f(X - w * r)} ${cy}A${f(w * r)} ${f(h * r)} 0 0 1 ${f(X + w * r)} ${cy}`;
      g += `<path d="${d}" fill="none" stroke="#8a5a12" stroke-opacity=".5" stroke-width="1"/>`;
      // trójkątne okna
      const kat = 1.32 / ((okna - 1) / 2), pol = kat * .3;
      for (let o = -(okna - 1) / 2; o <= (okna - 1) / 2; o++) {
        const k = o * kat;
        g += `<path d="M${p(k - pol, .66)}L${p(k, .92)}L${p(k + pol, .66)}Z" fill="#0d0d0d" stroke="#fff0b8" stroke-width="1.6"/>`;
      }
    });
    // dolna brama i boczne uskoki
    g += `<path d="${luk(728, 122, 122)}" fill="#fff0b8"/><path d="${luk(735, 115, 115)}" fill="#8a5a12"/><path d="${luk(745, 105, 105)}" fill="#1c1c1c"/>`;
    g += `<path d="M${X - 24} 900v-46a24 24 0 0 1 48 0v46Z" fill="#f2c555"/><path d="M${X} 830v70M${X - 24} 862h48M${X - 12} 834v66M${X + 12} 834v66" stroke="#1c1c1c" stroke-width="3"/>`;
    for (const x of [-78, -52, 34, 60]) g += `<path d="M${X + x} 852h18v26h-18Z" fill="#d99a2b"/>`;
    for (const z of [-1, 1]) g += [[204, 26, 800], [230, 26, 836], [256, 22, 868]].map(([x, sz, y]) => `<path d="M${X + z * x} 900V${y}h${z * sz}V900Z" fill="url(#stal)"/><path d="M${X + z * (x + sz / 2)} 900V${y + 12}" stroke="#d99a2b" stroke-width="3"/>`).join('');
    $('wieza').innerHTML = g;
  }

  if (location.hash) document.getElementById(location.hash.slice(1))?.scrollIntoView();
}
}
</script>
</body>
</html>
