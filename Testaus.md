## Testaus strategia
Testaus strategiana on tehdä testauksesta mahdollisimman automaattista. Testit tullaan tekemään ainakin kaikkein kriittisimpiin kohtiin ja myös vähemmän kriittisiin, jos aikaa riittää. Kuitenkin tavoitteena on, että jokaisen toteutuksen jälkeen testit ajettaisiin automaattisesti ja voitaisiin olla varmoja, että kaikkien kriittisimmät kohdat toimivat oikein.

Testejä ehdittiin tekemään vain backendin puolelle. Yksikkötestit on suunniteltu varmistamaan Plant API -palvelun oikea toiminta eri tilanteissa. Testeissä käytetään Jest-testikehystä ja Supertest-kirjastoa HTTP-pyyntöjen tekemiseen. Testit varmistavat suurimman osan CRUD toiminnoista. 

## Työkalut

### Backend
Yksikkötestit: Jest ja Supertest
