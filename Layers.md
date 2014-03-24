# API layer
## API management
* WSO2 open source ratkaisu. http://wso2.com/platforms/api-management-platform/
* API:en hallinta.
* Oma virtuaalipalvelin
* api.pilvivayla.fi

Portal API

Portaalin RESTful API, jonka kautta

    saa tietoja projekteista, jäsenistä, uutisista yms.
    Datan lisenssi Avoimen datan lisenssi.
        api.portal.pilvivayla.fi

QA API

QA alustan RESTful API, jonka kautta

    saa tietoa kysytyistä kysyksistä ja niiden vastauksista.
    Toteutus samaan tyyliin kuin http://avoindata.net/dashboard/api/v1/
    Datan lisenssi Avoimen datan lisenssi.
        api.qa.pilvivayla.fi

App Store API

RESTful API jonka avulla

    voi rakentaa sovelluksia kaupan päälle
    lisätä, poistaa ja muokata myytäviä sovelluksia ja palveluita.
    kysyä tilastoja ja käyttäjätietoja
    Datan lisenssi Avoimen datan lisenssi.
        api.store.pilvivayla.fi

Service layer
Pilviväylä Portal

Portaali on kokoava palvelu, joka sisältää lisäksi projektinhallintaan tarkoitettuja työkaluja. Näillä näkymin valitsemme pohjaksi Open Atriumin, joka on Drupal distribuutio. https://drupal.org/project/openatrium

    Oma virtuaalipalvelin
        pilvivayla.fi
        API samassa palvelimessa?

Pilviväylä QA

Kysymys-vastaus palvelu. http://www.question2answer.org/

    Integroidaan Portal osaan QA palvelun API:n kautta.
    Toimii myös itsenäisenä palveluna.
    Oma virtuaalipalvelin
        kysy.pilvivayla.fi
        API samassa palvelimessa?

Pilviväylä App Store

Palveluiden myynti ja osto paikka verkossa.

    Drupal verkkokauppasovellus.
    Toimii myös itsenäisenä palveluna.
    Oma virtuaalipalvelin
        store.pilvivayla.fi
        API samassa palvelimessa?

Database layer

Eri palvelut käyttää samaa tietokantapalvelinta.