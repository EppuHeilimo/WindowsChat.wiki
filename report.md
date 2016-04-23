# Loppu dokumentaatio

### Sisältö
* **1. Johdanto**
* **2. Asennus**
  * 2.1. Järjestelmävaatimukset
  * 2.2 Huomioitavaa
* **3. SimpleChat**
  * 3.1. Ominaisuudet
  * 3.2. Tulevaisuuden ominaisuudet
  * 3.3 Kuvia
* **4. Ongelmat, bugit ja jatkokehitys**
    * 3.1.1. Ongelmat
    * 3.1.2. Bugit
    * 3.1.3. Jatkokehitys
* **5. Ajankäyttö**
* **6. Analyysi**
* **7. Itsearviointi**

***

## 1. Johdanto
SimpleChat on Windows-ohjelmointi kurssilla tehty harjoitustyö. SimpleChat on WPF:ää käyttäen luotu teksti chatti ohjelma, jolla voidaan lähettää viestejä kahden tai useamman käyttäjän kesken.

## 2. Asennus
### 2.1 Järjestelmävaatimukset
SimpleChat vaatii internet yhteyden yhdistääkseen valitulle palvelimelle, jos palvelin ei sijaitse lähiverkossa tai localhostissa. SimpleChat on toteutettu WPF:ää käyttäen, joten ohjelma vaatii Microsoft windows -käyttöjärjestelmän ja .net Frameworkin. 

### 2.2 Huomioitavaa
SimpleChat ohjelma sisältää palvelimen luomisen, mutta palvelimen pyörittäminen vaatii portin avausta (Port forwarding), jotta toiset käyttäjät voivat yhdistäytyä palvelimeen. Portin avaukseen ohjeet löytyy sivustolta: http://portforward.com/ . Avaus on erilainen jokaisella reitittimellä, joten ohjeita ei lisätä tähän dokumenttiin erikseen. 

## 3. SimpleChat
### 3.1 Ominaisuudet
SimpleChat ohjelma mahdollistaa oman kanavan avaamisen. Kanavan avaus tapahtuu painamalla + nappia välilehtien vieressä (Katso Kuva 1). ConnectWindow -ikkunassa on mahdollista valita portti, johon kanava halutaan avata (tämä portti pitää olla avattu TCP yhteyksille, katso kuva 2). Käyttäjän painaessa "New Server" nappia,  ohjelma avaa käyttäjän ipv4 osoitteeseen valittuun porttiin TCP kuuntelu säikeen, joka odottaa toisten käyttäjien yhdistämistä.   

Kanavalle yhdistäminen tapahtuu samasta näppäimestä kuin kanavan luominen. Yhdistämiseen tarvitaan kanavan ipv4 osoite ja portti. "Channel name" on clientin puoleinen nimi mistä käyttäjä voi tunnistaa kyseisen kanavan. "Nickname" on nimi joka on uniikki käyttäjälle kyseisen kanavan sisällä, useita saman nimisiä käyttäjiä ei voi yhdistää samaan kanavaan. Käyttäjän painaessa "Connect" -nappia ohjelma yrittää lähettää valitulle kanavalle paketin joka sisältää käyttäjän nimen. Jos yhdistys onnistuu, kanava tiedottaa kaikille käyttäjille käyttäjän yhdistymisestä. Ohjelma avaa uuden säikeen odottamaan viestejä palvelimen puolelta. 

Käyttäjä voi lähettää kanavalle viestejä jotka palvelin lähettää kaikille käyttäjille, jotka ovat yhdistäneet kanavalle (katso kuva 3).
