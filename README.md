<!DOCTYPE html>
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

  nazwa:   `Michał G.`,
  opis:    `Projektuję mechanikę i narrację gier. Autor dwóch systemów TTRPG: Koszt Boskiej Alchemii i NecroCore.`,
  omnie:   `Od 2 lat uczę się designu mechanik, narracji, psychologii gier oraz kultury.`,
  kontakt: `+48 793 698 988`,   // e-mail albo link https://, widoczny na dole strony


  /* ───────────── 1. LINKI DO GOOGLE DOCS (na górze strony) ─────────────
     link   – wklej adres z przycisku „Udostępnij” w Google Docs
     tytul  – nazwa dokumentu
     podpis – Twój podpis pod linkiem
     stan   – np. `wersja 0.8`, `w testach` (opcjonalnie)      */
  dokumenty: [
    {
      link:   `https://docs.google.com/document/d/1tvmMF8KMCBUsSNETnbh9d2MB30bjAq5M/edit`,
      tytul:  `Koszt Boskiej Alchemii: podręcznik`,
      podpis: `Taktyczny system TTRPG o alchemii, która zawsze coś zabiera. Klasy, walka, rzemiosło, modyfikacje duszy.`,
      stan:   `0.8`,
    },
    {
      link:   `https://docs.google.com/document/d/1ANBSrAcI5YMY16cA4Ae-iTqGC9grZl1xL1yYmspt0BA/edit?tab=t.0`,
      tytul:  `Koszt Boskiej Alchemii: Księga Lore`,
      podpis: `Świat Primorii spisany głosem Historii, bogini konsekwencji. Bogowie, państwa, mity i archiwa rodziny królewskiej.`,
      stan:   `0.6`,
    },
    {
      link:   `https://docs.google.com/document/d/1rO8T5EjxJLN37Z8u3lgZ_oK83vVkCxhgiouYfi7uUAo/edit?tab=t.0`,
      tytul:  `NecroCore`,
      podpis: `Sakralny dieselpunk o duszach w mechanicznych naczyniach. Świat rozdarty między wieloma rękami, przez każde trzymana.`,
      stan:   `0.4`,
    },
    {
      link:   `https://docs.google.com/document/d/1NkTXmJOFVEs87JkaSLCpzC3f9BQQ5r43sUzU0xyoSgU/edit?tab=t.0`,
      tytul:  `Opowieści`,
      podpis: `Zbiór scen i krótkich historii ze światów Primorii i NecroCore.`,
      stan:   `Ciagle rośnie`,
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
      tytul: `Haron:Stalowy diabeł`,
      swiat: `NecroCore, Złamana Waga`,
      stan:  ``,
      opis:  `Moją największą bronią jest zrozumienie.`,
      tekst: `
Siedział w barze, ordery za długość odbytej służby. Tylko to, nic więcej.
— Czemu niby miałbym to zrobić?
— Bo masz wybór, możesz czekać w szeregu. Trubadurom dobrze się płaci. Ale czy sądzisz, że kapitan da ci miejsce obok siebie?
— Nie wiem, mam tam wielu przyjaciół. I kapitan chyba mnie docenia. Dostaję ordery co jakiś czas.
Haron pstryknął, pustak nalał mu kolejkę. Jedwabnik za nim przygotował narzędzia i fiolki.
— Przyjaciół, ordery. Nie, masz przyjaciół, dopóki nie będzie dojścia do rury, która karmi kapitana. Myślisz, że ordery, które dostajesz, są od niego?
Trubadur wyciągnął rękę, pijąc.
— Wszędzie jest rywalizacja, czemu niby nie ma być u ciebie?
— Bo nie jesteś trubadurem. Jesteś Kamro, pamiętam naszą rozmowę. Nie byłeś pewien, szybko dobyłeś broni.
Zaśmiał się lekko, wziął kolejną szklankę.
— Cóż, jestem strzelcem oddziału.
— I to jakim, ponoć wygrałeś kiedyś zawody. Zawsze z tyłu, patrząc innym na plecy. Chroni pan każdego, a pana?
Spojrzał na niego, celownik w masce przyjrzał się masce z monetami zamiast oczu.
— Skąd to wiesz?
Nim się podniósł, ręce Jedwabnika weszły powoli pod plecy i zaczęły masować. Chciał protestować.
— Bo byłem ciekaw, doceniam nie tylko wynik i potencjał. Nie patrzę na to, ilu postrzeliłeś, ale na twoją dyscyplinę, gdy wyciągnięcie broni powoduje deeskalację.
Oparł znowu ręce.
— W sumie liczyli celne strzały. Ale nawet nie mam kiedy. Marna biurokracja.
— Marna, zaiste. Pamiętam, jak nie dostawałem urlopu przez wypadki na początku.
— No tak jest, nic się chyba nie zmieniło.
Haron położył rękę na jego barku.
— Panie Kamro.
Wyciągnął srebrny kciuk, Kamro spojrzał na niego. Niepewnie.
— Nie wiem.
— Tyle akasu, jeszcze nic. Będziesz czekał na mój znak, będziesz dalej u siebie. Nie musisz go zakładać. Jak będziesz gotowy… Na mój znak wykonasz moje polecenie.
— Ale…
— Ale odrzucą cię za błąd, nie patrząc na służbę. Złamana Waga przechyla się zawsze dla swoich.
Odszedł. Kamro delikatnie obracał palec, gdy Jedwabnik zaczął swoją pracę.
`,
    },
    {
      link:  ``,
      tytul: `Sak'Ran'Termi'Nok`,
      swiat: `Primoira, Alchemicy`,
      stan:  ``,
      opis:  `Jak zły jest diabeł po naszej stronie?`,
      tekst: `
Pazuzu
„Smutnym widzieć istotę tak złą i nie do pogardy. Czy gdyby stanął przed mym obliczem to w Lete bym wrzuciła za uratowanie życia? Czy skróciła każdą głowę po kolei? Zgrzytem to jest, czy zła intencją dobry czyn?”
„Kryje się w kanałach, niczym szczur”
„Ma trzy głowy, każda kusi inną mocą”
„Król sztucznych żyć, czart o złotym języku”
„Nie zabija, zaledwie pasożyt, który karmi się kapiącą krwią”
„Powiedz mi więc: czy diabeł taki zły, jak go malują?”
„Orzecz mi więc: czy to zło zawrzeć pakt, który taki łaskawy?”
„Wyagituj mi więc: czy w kryzysie pomóc i zyskać to grzech?”
„Gdy trzy głosy, a żaden nie kłamie, wyciągną rękę za trochę gorszy świat, który przeżyje?”
Pazuzu, król szczurów, demotus wiedzy. Nie jest najstarszym ani najsilniejszym ze znanych mu podobnych. Ale zna go wielu: trzy głowy, które oddał w zamian za wiedzę. Nikt do końca nie wie, czy to trzy osoby, czy któraś jest prawdziwa, czy to może iluzja.
Pojawia się w miastach król szczurów, mieszkający w kanałach. Zawsze szuka okazji do zdobycia siły lub tragedii, by jej zapobiec. Nie pragnie zagłady, wydaje mu się błaha.
W miastach krążą pogłoski, że trzy głowy posłały swój miot: sztuczne życia o trzech rogach. To agenci króla, którzy jak puste marionetki wykonują każdą misję. Każde z nich imituje czarta, bo kto przed szczurem się uniży?
„Wypalić! Wykurzyć! Głowy odciąć!”
„Dzieci zjada! Starców zabija!”
„Zarazy nosiciel! Sam żem widział!”
A jednak w sekrecie zatrzymał wiele katastrof. Żerował zaś na kryminalistach czy biednych.
„Jedni niechciani, drudzy niewidziani. Nikt nie płacze, gdy ich mniej.”
Największym jego dokonaniem była udaremnienie zamachu na władcę Sylvaenoru. Gdy królowie na balu życia się nie bali, wybuchł krzyk.
„Demon! Pomocy!”
A ten tylko stał, rzucił głowę zabójcy i plan zamachu.
„Ciesz się, że korona twa wiedzy niewarta. Każ straży broń upuścić. A w płacz dziecię twe obrócę.”
I tak wrócił król szczurów. Bo tylko one doceniały skrawki ciał, które zostawiał.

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
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Alegreya:wght@400&family=Alegreya+Sans:wght@400;700&family=Limelight&display=swap">
<style>
/* Kolory całej strony */
:root{--zloto:#d9ae4a;--czern:#0b0b0b;--linia:#343434;--szary:#a9a9a9;--jasny:#ededed}
*{box-sizing:border-box;min-width:0}
html{scroll-behavior:smooth;background:var(--czern)}
body{margin:0;background:var(--czern);color:var(--jasny);color-scheme:dark;font:18px/1.55 "Alegreya Sans",system-ui,sans-serif;overflow-x:clip}
h1,h2{font-family:Limelight,Georgia,serif;font-weight:400;line-height:1.1;margin:0}
h2{font-size:clamp(28px,3.4vw,36px);margin-bottom:28px}
h3{font-size:21px;font-weight:700;line-height:1.25;margin:0}
p{margin:0}a{color:inherit;text-underline-offset:4px}
[hidden]{display:none!important}
.srodek{max-width:1080px;margin-inline:auto;padding-inline:max(20px,4vw)}
section{padding-block:clamp(48px,6vw,80px)}
.mala{font-size:16px;line-height:1.4;color:var(--szary)}
:focus-visible{outline:2px solid var(--zloto);outline-offset:4px}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}*{transition:none!important}}

/* Góra strony: kim jestem i linki do dokumentów */
#gora{border-bottom:1px solid var(--zloto)}
#gora .srodek{display:grid;grid-template-columns:minmax(0,1fr) 300px;gap:0 72px;min-height:min(800px,100vh)}
.lewa{padding-block:18px 48px;display:flex;flex-direction:column}
nav{display:flex;flex-wrap:wrap;gap:0 26px;font-size:17px;color:var(--szary);margin-bottom:clamp(20px,4vh,44px)}
nav a{display:inline-flex;align-items:center;min-height:44px;text-decoration:none}
nav a:hover{color:var(--zloto)}
h1{font-size:clamp(42px,5vw,60px)}
#opis{font-size:21px;line-height:1.45;max-width:46ch;margin-top:14px}
#omnie{text-wrap:balance;margin-top:8px;color:var(--szary)}
#dokumenty{margin-top:clamp(26px,4vh,40px)}
.dok{display:block;padding:14px 0 15px;border-top:1px solid var(--linia);text-decoration:none}
.dok:last-child{border-bottom:1px solid var(--linia)}
.dok h3{color:var(--zloto)}.dok .mala{margin-top:3px}
a.dok:hover h3{text-decoration:underline;text-decoration-thickness:1px}
#wieza{align-self:end;width:100%;height:min(700px,88vh);display:block}
@media(max-width:860px){#gora .srodek{grid-template-columns:minmax(0,1fr);min-height:0}#wieza{height:260px}}

/* Decyzje projektowe */
.wyj{display:grid;grid-template-columns:minmax(0,4fr) minmax(0,8fr);gap:16px 48px;padding-block:32px;border-top:1px solid var(--linia)}
.wyj:last-child{padding-bottom:0}
.wyj .mala{margin-top:6px}
dl{margin:0}dt{font-weight:700;font-size:16px;color:var(--zloto)}dd{margin:0 0 18px;max-width:64ch}
.wyj dl:last-child>dd:last-child{margin-bottom:0}
/* #projekt na początku i jawne tła: style platformy, na której stoi strona, nie przemalują tabeli */
#projekt .ceny{display:table;width:100%;border-collapse:collapse;margin:0 0 20px;font-size:17px;line-height:1.35;background:transparent}
#projekt .ceny tr,#projekt .ceny tr:nth-child(2n){background:transparent;border:0}
#projekt .ceny th,#projekt .ceny td{padding:9px 0;text-align:left;vertical-align:baseline;border:0;border-top:1px solid var(--linia);background:transparent}
#projekt .ceny tr:last-child>*{border-bottom:1px solid var(--linia)}
#projekt .ceny th{font-weight:700;width:32%;padding-right:16px;color:var(--jasny)}
#projekt .ceny td{color:var(--szary)}
@media(max-width:860px){.wyj{grid-template-columns:minmax(0,1fr)}}
@media(max-width:480px){#projekt .ceny th{width:42%}}

/* Teksty narracyjne */
#teksty{border-top:1px solid var(--linia)}
.op{padding-block:26px;border-top:1px solid var(--linia)}
.op .mala{margin:4px 0 8px}
.op>p:not(.mala){max-width:64ch}
.op .guzik,summary{display:inline-flex;align-items:center;min-height:44px;margin-right:24px;color:var(--zloto);font-weight:700;cursor:pointer;text-decoration:underline;text-decoration-thickness:1px;text-underline-offset:5px;list-style:none}
.op .guzik:hover,summary:hover{color:var(--jasny)}
summary::-webkit-details-marker{display:none}
summary::before{content:"Czytaj"}[open]>summary::before{content:"Zwiń"}
.tekst{padding-top:14px;font:19px/1.7 Alegreya,Georgia,serif;max-width:64ch}.tekst p{margin-bottom:1em}
footer{border-top:1px solid var(--linia);font-size:17px;color:var(--szary)}
footer .srodek{display:flex;flex-wrap:wrap;gap:8px 30px;justify-content:space-between;padding-block:26px}
#blad{background:#f8d7c8;color:#4a0f06;padding:20px;font:18px/1.5 system-ui,sans-serif}
</style>
</head>
<body>
<div id="blad" role="alert" hidden>W bloku TREŚĆ jest błąd, więc strona nie mogła się ułożyć. Najczęściej brakuje przecinka po polu lub klocku albo zamykającego znaku `. Dokładną linię pokaże konsola przeglądarki (F12).</div>

<header id="gora"><div class="srodek">
  <div class="lewa">
    <nav aria-label="Działy"><a href="#projekt">Decyzje projektowe</a><a href="#teksty">Teksty narracyjne</a></nav>
    <h1 id="nazwa"></h1><p id="opis"></p><p id="omnie"></p>
    <div id="dokumenty" role="group" aria-label="Dokumenty"></div>
  </div>
  <svg id="wieza" viewBox="70 0 420 900" preserveAspectRatio="xMidYMax meet" aria-hidden="true"></svg>
</div></header>
<main>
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
  $('opis').textContent = TRESC.opis || '';
  $('omnie').textContent = TRESC.omnie || '';
  document.title = TRESC.nazwa + ': portfolio projektanta gier';
  const k = (TRESC.kontakt || '').trim(), mail = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(k), kl = mail ? 'mailto:' + k : /^https:/i.test(k) ? adres(k) : '';
  $('kontakt').innerHTML = kl ? `<a href="${esc(kl)}" rel="noopener noreferrer">${esc(k)}</a>` : esc(k);

  $('dokumenty').innerHTML = (TRESC.dokumenty || []).map(d => {
    const l = adres(d.link), srodek = `<h3>${esc(d.tytul)}</h3><p class="mala">${esc(d.podpis)}</p>${mala(d.stan)}`;
    return l ? `<a class="dok" href="${esc(l)}" target="_blank" rel="noopener noreferrer">${srodek}</a>` : `<div class="dok">${srodek}<p class="mala">Link pojawi się wkrótce</p></div>`;
  }).join('');

  const pole = (nazwa, t) => String(t ?? '').trim() ? `<dt>${nazwa}</dt><dd>${esc(t)}</dd>` : '';
  lista('l-wyj', TRESC.wyjasnienia, w => `<article class="wyj"><div><h3>${esc(w.tytul)}</h3>${mala(w.gra)}</div><div><dl>${pole('Problem', w.problem)}${pole('Decyzja', w.decyzja)}</dl>${w.tabela?.length ? `<table class="ceny">${w.tabela.map(([a, b]) => `<tr><th scope="row">${esc(a)}</th><td>${esc(b)}</td></tr>`).join('')}</table>` : ''}<dl>${pole('Co za to płacę', w.cena)}</dl></div></article>`);

  lista('l-op', TRESC.teksty, o => {
    const l = adres(o.link), t = akapity(o.tekst);
    return `<article class="op"><h3>${esc(o.tytul)}</h3>${mala(o.swiat, o.stan)}<p>${esc(o.opis)}</p>${l ? guzik(l, 'Otwórz tekst', o.tytul) : t ? '' : '<p class="mala">Link pojawi się wkrótce</p>'}${t ? `<details><summary aria-label="Tekst: ${esc(o.tytul)}"></summary><div class="tekst">${t}</div></details>` : ''}</article>`;
  });

  // Wieżowiec art deco narysowany cienką złotą linią
  {
    const X = 280, f = n => n.toFixed(1);
    // [y szczytu, połowa szerokości, wysokość łuku, liczba okien]
    const luki = [[128, 34, 100, 1], [196, 58, 130, 3], [276, 86, 160, 5], [368, 118, 190, 7], [472, 152, 215, 9], [588, 190, 235, 11]];
    const luk = (y, w, h) => `M${X - w} 900V${y + h}A${w} ${h} 0 0 1 ${X + w} ${y + h}V900`;
    let g = `<path d="M${X} 0v128"/>`;
    luki.forEach(([y, w, h, okna]) => {
      const cy = y + h, p = (k, r) => f(X + Math.sin(k) * w * r) + ' ' + f(cy - Math.cos(k) * h * r);
      const kat = okna > 1 ? 1.32 / ((okna - 1) / 2) : .5, pol = kat * .28;
      g += `<path d="${luk(y, w, h)}" fill="#0b0b0b"/>`;
      for (let o = -(okna - 1) / 2; o <= (okna - 1) / 2; o++) g += `<path d="M${p(o * kat - pol, .68)}L${p(o * kat, .91)}L${p(o * kat + pol, .68)}Z"/>`;
    });
    g += `<path d="${luk(735, 112, 112)}" fill="#0b0b0b"/><path d="M${X - 24} 900v-46a24 24 0 0 1 48 0v46Z" fill="#d9ae4a"/>`;
    $('wieza').innerHTML = `<g fill="none" stroke="#d9ae4a" stroke-width="1.8" stroke-linejoin="round">${g}</g>`;
  }

  if (location.hash) document.getElementById(location.hash.slice(1))?.scrollIntoView();
}
}
</script>
</body>
</html>
