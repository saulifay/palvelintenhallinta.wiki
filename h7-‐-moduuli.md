# Moduulin toteutus

Halusin luoda moduulin, joka tekisi automaattisesti perusasetukset kuntoon koneelle sekä asentaisi oleellisimmat toiminnot eli Apachen ja Pythonin käyttöön. Moduuli toimii herra-orja-arkkitehtuurilla Vagrantilla. Tutustuin useisiin erilaisiin moduuleihin, ja omaa käyttöäni ajatellen tällainen ”perusmoduuli” tuntui sopivalta omiin käyttötarkoituksiin jatkossa. Tässä moduulissa käytössäni on 3 Linuxin debian-konetta, yksi näistä herra ja kaksi orjaa.

# Moduulin ajo eli pikaohjeet

* Asennetaan ensin herrakoneelle `sudo apt-get install git` & `sudo apt-get install openssh-server`. Kloonaa komennolla `git clone git@github.com:saulifay/moduuli.git` repository koneelle.
* Sen jälkeen ajetaan orjakoneella: `bash aloitus.sh`, joka asentaa koneen käyttöön palomuurin, curlin ja micron sekä tietysti oleellisimmat päivitykset.
* Seuraavaksi ajetaan herrakoneella `sudo salt ’*’ state.apply apache` & `sudo salt ’*’ state.apply python`
* Toimiiko? Ajetaan orajkoneella `bash testaus.sh`, joka testaa Apachen toiminnan, kotisivut, palomuurin tilanteen sekä kertoo käyttäjälle, että Pythonia voi testata komennolla ”python3” (tälle en valitettavasti keksinyt tapaa, millä voisin testata suoraan toimintakykyä).

***

# Ensin käsin, sitten automatisoiden

Testasin ensin Apachen, micron, curlin ja palomuurien asennusta käsin. Näiden kanssa on kurssin aikana tehty jo ennenkin töitä, joten komentojen ajaminen oli tuttua. Nämä testasin tyhjällä koneella ja kun nämä toimivat halutusti, uskalsin lähteä suorittamaan automatisointia. Tässä vielä malliksi;

* sudo apt-get update
* sudo salt '*' state.single pkg.installed apache2
* sudo salt '*' state.single pkg.installed python3
* sudo apt-get install tree (tätä en lopulta laittanut mukaan lopulliseen moduuliin orjien käyttöön, mutta halusin herra-koneella nähdä mitä oli minkä alla)
* sudo apt-get install micro
* sudo apt-get install curl

Moduulissa meinasi tulla haasteita vastaan, kun palomuuri/tulimuuri ei ollut kunnossa ja portteja ei oltu avattu käyttöön. Näillä komennoilla vielä nämäkin tuli testattua ja laitettua mukaan automatisointiin;

* sudo apt-get install ufw -y (palomuuri käyttöön)
* sudo ufw enable (palomuuri päälle)
* sudo ufw allow 80/tcp (http-liikenne)
* sudo ufw allow 22/tcp (ssh-yhteys)
* sudo ufw allow 4506/tcp (salt-yhteys)

Sitten mennään!

***

Tree-komennon näkymä lopullisessa vaiheessa. Näistä moduuli-kansio oli alkukokeilujani, joita en tähän lopulliseen moduuliin tuonut mukaan. 

![kuva5](https://github.com/saulifay/palvelintenhallinta/assets/142906219/dbc3052b-5bef-4950-a5bf-826361e002d2)



![kuva4](https://github.com/saulifay/palvelintenhallinta/assets/142906219/630399c3-6d13-4edd-9bf3-15ca5cd535d6)

Valmiit kansiot /srv/salt/.

![kuva3](https://github.com/saulifay/palvelintenhallinta/assets/142906219/b536f564-4a74-4204-ac1f-f2c1c9fcb166)

Pythonin asennus orjille.

![kuva2](https://github.com/saulifay/palvelintenhallinta/assets/142906219/4fcd4fe8-458f-43e1-bd12-fb329fe8bfa5)

Aloitus-kansion ajaminen.

![kuva1](https://github.com/saulifay/palvelintenhallinta/assets/142906219/391a0478-1d3b-496a-966e-f618b9d66d62)

Aloitus.sh -skriptin sisältö. Echolla ohjeet käyttäjälle, eli "missä mennään"

## Testaus

Testataan orjakoneella lopuksi `bash testaus.sh` ja hyvin pelittää.

![kuva7](https://github.com/saulifay/palvelintenhallinta/assets/142906219/54fb43f1-bb2d-4039-a4e8-c4e3e5fbb29e)

***

# Moduuli Githubiin

Seurasin [omia ohjeitani](https://github.com/saulifay/palvelintenhallinta/wiki/h3#online) aiempien tehtävien osalta tässä kohtaa, mutta pikaisella silmäyksellä näin: Latasin ensin gitin komennolla `sudo apt-get install git` & `sudo apt-get install openssh-server`. Aiempia tehtäviä hyödyntäen loin uuden SSH-avaimen ja tein uuden repositoryn Githubiin nimellä moduuli. Kloonasin komennolla `git clone git@github.com:saulifay/moduuli.git` repositoryn koneelleni ja tätä kautta sitten /srv/salt-kansion sisällön talteen Githubiin komennolla `cp -r /srv/salt /home/vagrant/moduuli`. 

Kuvasta poiketen poistin vielä turhan moduuli-kansion, sitä kun ei tässä tarvita.

![kuva6](https://github.com/saulifay/palvelintenhallinta/assets/142906219/391acd68-391a-4727-ae35-4a2be5283f09)

[Täältä löytyy!](https://github.com/saulifay/moduuli/tree/main/salt)

## TOP.sls

Tämä ei sisälly Githubissa olevaan moduuliin, mutta loin vielä lopuksi top.sls -tiedoston, jolla saisin kaikki komennot ajettua kerralla maaliin. Top.sls -tiedoston sisältö ensimmäisessä kuvassa (kansiona /srv/salt) sekä komennolla `sudo salt '*' state.apply` ajetaan koko systeemi toimintaan. Tämäkin näytti toimivan tuloksista päätellen, eli jotain on ehkä kuitenkin tällä kurssilla opittu, jippii!

![kuva8](https://github.com/saulifay/palvelintenhallinta/assets/142906219/43ae971d-ea0f-4a8c-9416-0d41bba31f62)

![kuva9](https://github.com/saulifay/palvelintenhallinta/assets/142906219/544f76f3-5d7d-4921-9db3-67b464e8f3bb)

