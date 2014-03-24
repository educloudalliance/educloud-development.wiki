On this page you will find EduCloud service described as layers.

# API layer

## API management
* WSO2 open source ratkaisu. http://wso2.com/platforms/api-management-platform/
* API:en hallinta.
* Oma virtuaalipalvelin
* api.pilvivayla.fi

## Portal API
* Portaalin RESTful API, jonka kautta
* saa tietoja projekteista, jäsenistä, uutisista yms.
* Datan lisenssi Avoimen datan lisenssi.
* api.portal.pilvivayla.fi

## QA API
* QA alustan RESTful API, jonka kautta
* saa tietoa kysytyistä kysyksistä ja niiden vastauksista.
* Toteutus samaan tyyliin (mutta pythonilla) kuin http://avoindata.net/dashboard/api/v1/
* Datan lisenssi Avoimen datan lisenssi.
* api.qa.pilvivayla.fi

## Basaar API
* RESTful API jonka avulla
* voi rakentaa sovelluksia kaupan päälle
* lisätä, poistaa ja muokata myytäviä sovelluksia ja palveluita.
* kysyä tilastoja ja käyttäjätietoja
* Datan lisenssi Avoimen datan lisenssi.
* api.store.pilvivayla.fi

# Service layer

## Pilviväylä Portal
* Portaali on kokoava palvelu, joka sisältää lisäksi projektinhallintaan tarkoitettuja työkaluja. 
* Pohjalla Open Atrium, joka on Drupal distribuutio. https://drupal.org/project/openatrium
* Oma virtuaalipalvelin
* Domain: pilvivayla.fi
* API samassa palvelimessa

## Pilviväylä QA - kysy 
* Kysymys-vastaus palvelu. 
* Based on http://www.question2answer.org/
* Integroidaan Portal osaan QA palvelun API:n kautta.
* Toimii myös itsenäisenä palveluna.
* Oma virtuaalipalvelin
* Domain: kysy.pilvivayla.fi
* API samassa palvelimessa

## EduCloud Basaar
* Palveluiden myynti ja osto paikka verkossa.
* Platform not selected yet
* Toimii myös itsenäisenä palveluna.
* Oma virtuaalipalvelin
* Domain: basaar.pilvivayla.fi and store.pilvivayla.fi
* API samassa palvelimessa

# Database layer
* All services use same database server
* Own virtual server
* Domain: no publicly accessible domain name
