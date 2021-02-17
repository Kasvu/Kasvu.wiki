# Käyttäjät & Käyttötapaukset

## Opettaja
### Lisää kriteerin alle teoriatehtävän
`api: Post /api/teacher/addTheory`  
`kentät: criteria_id: kriteeri johon tehtävä kuuluu`  
`submission: tiedosto (ei pakollinen)`  
`text: tehtävä tekstimuodossa`  
Tehtävä annetaan joko tiedostona tai tekstimuotoisena. Teksti voi olla myös linkki.

### Lisää kriteerin alle ongelmanratkaisutehtävän

`api: Post /api/teacher/addProblem`  
`Kentät: `  
`criteria_id: kriteeri johon tehtävä kuuluu`   
`submission: tiedosto (ei pakollinen)`  
`text: tehtävä tekstimuodossa`  
Tehtävä annetaan joko tiedostona tai tekstimuotoisena. Teksti voi olla myös linkki.

### Kutsuu opiskelijan (tai työpaikkaohjaajan) järjestelmään
Näytetään lomake, johon syötetään kutsuttavan sähköpostiosoite

`api: Post /api/user/sendLink`  
`email: kutsuttavan sähköpostiosoite`  
`role`: kutsuttavan rooli, joko `student` tai `instructor` (ei pakollinen, jos puuttuu niin `student`)

Sovellus lähettää sähköpostina opiskelijalle linkin, jonka kautta hän pääsee rekisteröitymään järjestelmään.

### Määrää opiskelijalle moduulin (tutkinnon osan) teoriatehtävät
`api: Post /api/teacher/addStudentToModule`  
`student_id: opiskelijan id`  
`module_id: moduulin id`  
`task_type: T niinkuin teoria tai P niinkuin Problem`  

### Määrää opiskelijalle moduulin (tutkinnon osan) ongelmanratkaisutehtävät
Kts. yllä.

### Hakee kriteeri- ja oppilaskohtaisesti tehtävien palautukset 

`api: Get /api/teacher/getProblemAssignmentsForStudentAndCriteria/?criteria=?&student=?`  
`student: opiskelijan id`  
`criteria: kriteerin id`  
Jos opiskelijan ongelmanratkaisutehtävät on määrännyt joku muu (eli työpaikkaohjaaja), niin vastaus sisältää tämän nimen, roolin, ja user_id:n.

### Arvioi teoria- tai ongelmanratkaisutehtävän palautuksen
`POST api/teacher/addEvaluationForProblem/:id`  
`POST api/teacher/addEvaluationForTheory/:id`  



## Työpaikkaohjaaja

### Rekisteröityy järjestelmään opiskelijalta tai opettajalta saadulla linkillä
`api: POST api/user/register/:code`  
`password: salasana`  
`firstName: etunimi`  
`lastName: sukunimi`  
`role: rooli`  
Käyttäjä klikkaa sähköpostiin tullutta linkkiä, jonka lopussa on rekisteröitymiskoodi. Koodi sisältää käyttäjän roolin ja sähköpostiosoitteen. Käyttäjälle näytetään lomake, johon syötetään etunimi, sukunimi, salasana sekä salasanan varmistus. Kun kaikki kentät on täytetty ja salasanat täsmäävät, käyttäjä voi painaa `lähetä`-painiketta ja rekisteröityä järjestelmään.

### Lisää opiskelijalle arvioinnin toiminnasta työpaikalla

`post: api/instructor/evaluateStudent/`  
`criteria_id: kriteeri`  
`student_id: opiskelija`  
`evaluation_text: arviointi`  
Työpaikalla tapahtuvaa jatkuvaa arviointia.



### Lisää kriteerin alle ongelmanratkaisutehtävän

`api: Post /api/teacher/addProblem`  
`Kentät: `  
`criteria_id: kriteeri johon tehtävä kuuluu`   
`submission: tiedosto (ei pakollinen)`  
`text: tehtävä tekstimuodossa`  
Tehtävä annetaan joko tiedostona tai tekstimuotoisena. Teksti voi olla myös linkki.


### Määrää opiskelijalle moduulin (tutkinnon osan) ongelmanratkaisutehtävät

### Hakee kriteeri- ja oppilaskohtaisesti tehtävien palautukset 

### Arvioi ongelmanratkaisutehtävän palautuksen

`api/teacher/addEvaluationForProblem/:id`

## Opiskelija

### Avaa kriteerikohtaisen tehtävälistauksen
`GET api/teacher/getAssignmentsForCriteria/:id`  
`id: kriteeri`
Opiskelijalle näytetään hänelle määrätyt arvostelukriteerikohtaiset tehtävät sekä mahdollisesti hänen tekemänsä palautukset sekä opettajan antamat arvostelut.

### Avaa teoria- tai ongelmanratkaisutehtävän

### Palauttaa tehtävän (tiedosto, teksti tai linkki)
`POST api/student/submitTheory/:id`  
`POST api/student/submitProblem/:id`  
`id: tehtävä`  
`text: palautuksen teksti`
`submission: tiedosto (pdf, excel, doc, powerpoint)`  
Tehtävän id on pakollinen. Teksti tai tiedosto (jompikumpi tai molemmat) on pakollinen. 

 
### Palauttaa teoriatehtävän itsearvioinnin

### Lukee tehtävän arvioijan arvion

### Lukee työpaikkaohjaajan arvioinnin