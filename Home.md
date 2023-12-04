# vNNro veebileht
Tere tulemast vNNro-rühma [veebilehe](https://kodu.ut.ee/~annasulg/index.html) vikisse!

## Repositooriumi kaustastruktuur
Põhilised lehed lähevad juurkausta. `src`-kaustas asuvad .js-failid, `css`-kaustas .css failid ja `md`-kaustas .md failid.
Kasutame Markdowni retseptide kirjeldamiseks, pärast veebilehel kuvame neid html-kujul kasutades Javascripti teeki Showdown.

## Menüüd
Saidi kolmel lehel on kõigil näha menüü, mille kaudu saab nende vahel liikuda. See on adapteeritud [Codepenist leitud disainist](https://codepen.io/jstn/pen/mdoOZJ), mille autor on @jst.

## Retseptide lehekülg
Sellel leheküljel on meie projekti "liha ja kartulid" - päris kasutatavad retseptid ja süsteem nende kuvamiseks.

### Retseptide valimine
Kasutajal on õigus retsepte siltide süsteemi järgi valida. Siltide peale klõpsates need aktiveeruvad (elemendi klasside listi lisandub "vajutatud" ja sildi sõne lisatakse valitud siltide massiivi) ja külgribale tekivad retseptide pealkirjad, millede peale klõpsates kuvatakse retsept.

Sildid on salvestatud tekstifaili, kust need mälusse laetakse retseptide lehe laadimisel. Sildid on salvestatud objekti (pm sõnastikku), kus võti on retsepti nimi ja väärtus massiiv siltidest.

Külgribale retseptide pealkirjade kuvamine toimub tsükli käigus, mis kontrollib, et retsepti sildid oleks valitud siltide hulgas, ja alles siis lisab HTMLi lehele.

### Retseptide laadimine
Kui kasutaja vajutab retsepti pealkirjale nimekirjas, laaditakse vastava nimega .md fail ja muudetakse Javascripti [Showdown](https://showdownjs.com/) teeki kasutades HTML-sõneks, mis lisatakse vastava id-ga div-elemendi sisse. Md-faile kasutades saame defineerida teksti, pilte, nimekirju ja muud.

## Mobiilisõbralikkus
css-failidess on reeglid, mis peaks mobiilikasutajatele saidil käimise mugavamaks tegema. Retseptide lehel järjestuvad elemendid üksteise alla, peamenüü muutub väiksemaks ja külgribad kaovad.
