# Vaatimusmäärittely

## Yleistä tietoa projektista
Ohjelmistoprojektina on toteuttaa nettisivut ryhmälle liiketalouden opiskelijoita, jotka ovat suunnitelleet toimistotiloihin viherkasveja myyvän ja kasveille huoltavaa ylläpitopalvelua tarjoavan yrityksen. Nettisivuilla tulisi olla mahdollista tarkastella yrityksen tietoja, sen tuotevalikoimaa ja varata tapaamisaika yrityksen kanssa.

## Tekniset vaatimukset
Projektissa käytetään PERN stackiä.

### Frontend
React 18.2.0

Vite 4.4.5
### Backend
Express 4.18.2

Nodejs

Nodemon 8.11.3
### Database
PostgreSQL

## Funktionaaliset vaatimukset

### Ominaisuus 1 / Käyttäjätarina 1: Sivuston selailu
Käyttäjä haluaa selata nettisivuja. Ominaisuus sisältää sivuston toiminnallisuuden nappien painamisesta ja toimivan sivuston hakemisessa

Ominaisuuden kokoluokka on XL. 
Issues-linkki

### Ominaisuus 2 / Käyttäjätarina 2: Sisäänkirjautuminen
Käyttäjä haluaa kirjautua sisään. Käyttäjän sisäänkirjautuminen toteutetaan Google-autentikoinnin kautta, jolloin erillistä näkymää tilin luomiseen ei tarvita. Sisäänkirjautuneelle käyttäjälle paljastuu uusia näkymiä sivustolle, kuten mahdollisuus tehdä ajanvaraus, tilaus ja myöhemmin tarkastella tehtyä tilausta. 
Issues-linkki

### Ominaisuus 3 / Käyttäjätarina 3: Ajanvaraus
Käyttäjä haluaa tehdä ajanvarauksen nettisivujen kautta. Käyttäjä painaa nettisivuilla olevaa BOOK-nappia, joka vie käyttäjän erilliseen näkymään. Mikäli käyttäjä ei ole sisäänkirjautunut, sivusto kehottaa käyttäjää tekemään niin. Sisäänkirjautuneelle käyttäjälle avautuu näkymä tarjolla olevista pakettipalveluista, joista hän voi valita tarpeelleen sopivimman sekä valikoima päivämääristä.

Issues-linkki