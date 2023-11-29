# Vaatimusmäärittely
Ohjelmistoprojektina on toteuttaa nettisivut "asiakkaalle" eli ryhmälle liiketalouden opiskelijoita, jotka ovat suunnitelleet toimistotiloihin viherkasveja myyvän ja kasveille huoltavaa ylläpitopalvelua tarjoavan yrityksen. Nettisivuilla tulisi olla mahdollista tarkastella yrityksen tietoja, sen tuotevalikoimaa ja varata tapaamisaika yrityksen kanssa. Kurssin alussa vaatimuksiksi saatiin oikeastaan vain se, että mitä eri sivuja nettisivut tulisivat sisältää. Yhtenä toiminnallisuutena asiakkaalle ehdotettiin admin-käyttäjää, joka voisi sisäänkirjauduttuaan lisätä ja poistaa kasveja sivuilla. Asiakkaille tämä oli ok, joten se toteutettiin. Kurssin puolivälin jälkeen asiakkaat tuottivat suunnitelman nettisivujen designista kuvien muodossa. Itse toiminnallisuuksista saatiin tietoa melko vähän. Viimeisillä viikoilla saatiin vielä käyttäjän profiilisivuista sekä ajanvaraussivusta suunnitelma, mutta aikaa niiden tekemiseen ei enää riittänyt. Tämän vuoksi käyttäjätarinat 3 ja 4 eivät toteutuneet. 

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

### Ominaisuus / Käyttäjätarina 2: Sisäänkirjautuminen
Käyttäjä haluaa kirjautua sisään. Käyttäjän sisäänkirjautuminen toteutetaan Google-autentikoinnin kautta, jolloin erillistä näkymää tilin luomiseen ei tarvita. Sisäänkirjautuneelle käyttäjälle paljastuu uusia näkymiä ja toimintoja, kuten mahdollisuus tehdä ajanvaraus ja tarkastella tehtyä tilausta. Jos käyttäjä kirjautuu ulos, näkymä palautuu Ominaisuuden 1 mukaiseksi.

### Ominaisuus / Käyttäjätarina 3: Ajanvaraus
Käyttäjä haluaa tehdä ajanvarauksen nettisivujen kautta. Käyttäjä painaa nettisivuilla olevaa BOOK-nappia, joka vie käyttäjän erilliseen näkymään. Mikäli käyttäjä ei ole sisäänkirjautunut, sivusto kehottaa käyttäjää tekemään niin. Sisäänkirjautuneelle käyttäjälle avautuu näkymä tarjolla olevista kasveista ja palvelupaketeista sekä valikoima päivämääristä. Tilauksen lähettämisen jälkeen käyttäjälle tulee varmistus onnistuneesta lähetyksestä ja hänen on mahdollista tarkastella lähetyksensä tietoja oman profiilin sivulla.

### Ominaisuus / Käyttäjätarina 4: Oman tilauksen tarkastaminen
Käyttäjä haluaa tarkistaa juuri tekemänsä tilauksen yksityiskohdat. Käyttäjä menee Oma profiili -näkymän Omat tilaukset -kohtaan, josta näkyy käyttäjän valitsemat kasvit, palvelupaketti ja aika. 


## Ei-toiminnalliset vaatimukset
* Lait
* Turvallisuus
Käyttäjän syöttämät tiedot eli käyttäjänimi, sähköpostiosoite ja salasana suojataan bcryptin, UUID:n ja Json Web Tokenin avulla. 

* GDPR 
* Organisaatio

## Käyttöliittymät
* APIt 
* Muut projektiin yhdistetyt sovellukset