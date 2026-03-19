# Autókölcsönző (AutoKolcsonzo2)

Rövid demo projekt Bootstrap 5-tel és néhány egyedi CSS-sel.

## Mi ez

- Egyszerű reszponzív weboldal autók listázásához és új autó felvételéhez.
- A projekt Bootstrap forrásai lokálisan vannak a `bootstrap/` mappában.

## Fájlok fontosabb részei

- `index.html` — kezdőoldal, középre helyezett hívógombok.
- `autok_listaja.html` — a navigáció és autók listázása.
- `uj_auto.html` — új autó felvételére szolgáló űrlap (Bootstrap formok).
- `style.css` — saját stílusok (fejléc, `.index-nav`, egyedi gombok).
- `bootstrap/css/bootstrap.min.css` és `bootstrap/js/bootstrap.bundle.min.js` — letöltött Bootstrap.

## Gyors indítás (lokálisan)

1. Nyisd meg a projekt mappáját a terminálban:

```bash
cd VizsgaGyak/AutoKolcsonzo2
```

2. Indíts egyszerű HTTP szervert (ajánlott, hogy a relatív útvonalak és JS működjenek):

```bash
python3 -m http.server 8000
```

3. Nyisd meg a böngészőt: `http://localhost:8000/index.html`

Alternatívaként közvetlenül megnyithatod az HTML fájlokat is fájlként, de bizonyos funkciók (fetch, modul importok) nem fognak működni így.

## Gyakori beállítások / tippek

- Fehér navbar szöveg: használd a Bootstrap `navbar-dark bg-dark` osztályokat a `<nav>`-on.
- Linkek középre: helyezd a nav tartalmát `container`-be, vagy használd `justify-content-center` és `w-100` osztályokat a collapse elemre.
- Évjárat és Napi díj egy sorban: a `uj_auto.html`-ben `row` + két `col-md-6` osztályt alkalmaztam.
- Teljes szélességű gomb: használd a Bootstrap `w-100` osztályt a `button`-on.
- Ha a `.index-nav` belső padding-top-ja eltolja a header többi részét, használj `position: absolute`-ot vagy `transform: translateY(...)`-t a vizuális eltoláshoz.

## Szerkesztés

- Szerkeszd a `style.css`-t a saját stílusokhoz.
- A Bootstrap fájlokat helyben megtalálod a `bootstrap/` mappában; cserélheted őket CDN hivatkozásra is, ha szeretnéd.

## Licenc

Ez egy oktatási/demo projekt — szabadon használható és módosítható.
