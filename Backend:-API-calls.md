## Tällä hetkellä toimivat API-kutsut

### Yleiset
``POST /api/user/login/ {email, password}``  
Lähettää sähköpostin ja salasanan, sekä tarkistaa tietokannasta, että löytyykö kyseisillä tiedoilla käyttäjää.
Täytyy lähettää ``JSON`` muodossa.

``GET /api/user/logout/``  
Tuhoaa käyttäjä kohtaisen keksin.  

``GET /api/user/auth`` 
tarkistaa että löytyykö käyttäjälle keksiä vai ei. 

``POST /api/user/sendLink {email, role(optional, default student)}``
lähettää rekisteröintikoodin annettuun sähköpostiosoitteseen

``GET /api/user/validateLink/:code`` 
Tarkistaa että rekisteröintikoodi on oikea, palauttaa json-muodossa rekisteröitävän käyttäjän mailiosoitteen ja roolin
{email, role}

``POST /api/user/register`` {email, firstName, lastName, password, role}``
rekisteröi käyttäjän


``GET /api/common/modules``  
hae lista tutkintoon kuuluvista moduuleista  

``GET /api/common/categories/<**Moduulin ID*>``  
Hae lista moduuliin kuuluvista kategorioista.  
Esimerkiksi ``/api/common/categories/1`` palauttaa 1 moduulin kategoriat.  

## Teacher

``GET /api/teacher/students/``  
palauttaa listan sisäänkirjautuneen opettajan oppilaista.    

``POST /api/teacher/addProblem``  

``POST /api/teacher/addTheory``  
lisää teoria / ongelmanratkaisutehtävän.  

``GET /api/teacher/getAssignmentsForStudentAndCriteria``  
hae tietyn oppilaan kriteerikohtaiset tehtävät, sekä teoria että ongelmanratkaisu.  

``GET /api/teacher/deleteTheory``  


``GET /api/teacher/deleteProblem``  
poista teoria- tai ongelmanratkaisutehtävän.


## student