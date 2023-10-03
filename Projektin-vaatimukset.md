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

### Ominaisuus / Käyttäjätarina 1: Sivuston selailu
Käyttäjä haluaa selata nettisivuja. Ominaisuus sisältää sivuston ulkoasun näyttämisen lisäksi toiminnallisuudet kuten nappien painallukset ja navigoinnin oikeille sivuille. Jokainen sivustolla klikattava ominaisuus toimii halutulla tavalla johdattaen käyttäjän haluttuun näkymään.
Ominaisuuden kokoluokka on XL.

Issues-linkki

### Ominaisuus / Käyttäjätarina 2: Sisäänkirjautuminen
Käyttäjä haluaa kirjautua sisään. Käyttäjän sisäänkirjautuminen toteutetaan Google-autentikoinnin kautta, jolloin erillistä näkymää tilin luomiseen ei tarvita. Sisäänkirjautuneelle käyttäjälle paljastuu uusia näkymiä ja toimintoja, kuten mahdollisuus tehdä ajanvaraus ja tarkastella tehtyä tilausta. Jos käyttäjä kirjautuu ulos, näkymä palautuu Ominaisuuden 1 mukaiseksi.
Ominaisuuden kokoluokka on L.

Issues-linkki

### Ominaisuus / Käyttäjätarina 3: Ajanvaraus
Käyttäjä haluaa tehdä ajanvarauksen nettisivujen kautta. Käyttäjä painaa nettisivuilla olevaa BOOK-nappia, joka vie käyttäjän erilliseen näkymään. Mikäli käyttäjä ei ole sisäänkirjautunut, sivusto kehottaa käyttäjää tekemään niin. Sisäänkirjautuneelle käyttäjälle avautuu näkymä tarjolla olevista kasveista ja palvelupaketeista sekä valikoima päivämääristä. Tilauksen lähettämisen jälkeen käyttäjälle tulee varmistus onnistuneesta lähetyksestä ja hänen on mahdollista tarkastella lähetyksensä tietoja oman profiilin sivulla.
Ominaisuuden kokoluokka on L.

Issues-linkki

### Ominaisuus / Käyttäjätarina 4: Oman tilauksen tarkastaminen
Käyttäjä haluaa tarkistaa juuri tekemänsä tilauksen yksityiskohdat. Käyttäjä menee Oma profiili -näkymän Omat tilaukset -kohtaan, josta näkyy käyttäjän valitsemat kasvit, palvelupaketti ja aika. 
Ominaisuuden kokoluokka on M.

Issues-linkki

## Ei-toiminnalliset vaatimukset
* Lait
* Turvallisuus
* GDPR 
* Organisaatio

## Käyttöliittymät
* APIt 
* Muut projektiin yhdistetyt sovellukset