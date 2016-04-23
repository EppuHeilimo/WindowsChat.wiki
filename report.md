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

Käyttäjä voi lähettää kanavalle viestejä jotka palvelin lähettää kaikille käyttäjille, jotka ovat yhdistäneet kanavalle (katso kuva 3). Käyttäjä voi poistua kanavalta kirjoittamalla /quit, /disconnect tai /exit jolloin palvelin poistaa käyttäjän listoiltaan ja ilmoittaa muille käyttäjille poistumisesta. Poistumisesta ilmoitetaan myös jos "Close event" käsitellään. (Katso kuva 4)

### 3.2 Tulevaisuuden ominaisuudet
Ohjelmasta puuttuu useita ominaisuuksia joita ohjelmaan oli tarkoitus tehdä. Tulevaisuuden ominaisuuksia:
* Kirjainmerkit
* Historia
* Teema asetukset 

### 3.3 Kuvia
![Kuva 1](http://student.labranet.jamk.fi/~H8566/SimpleChat/Connect.PNG)   
Kuva 1, Yhdistäminen ja kanavan luonti

![Kuva 2](http://student.labranet.jamk.fi/~H8566/SimpleChat/ConnectWindow.PNG)   
Kuva 2, ConnectWindow   


![Kuva 3](http://student.labranet.jamk.fi/~H8566/SimpleChat/UserConnected%20and%20sent%20message.PNG)   
Kuva 3, Viestin saaminen   


![Kuva 4](http://student.labranet.jamk.fi/~H8566/SimpleChat/Disconnect.PNG)   
Kuva 4, Disconnect

## 4. Ongelmat, bugit, jatkokehitys
### 4.1 Ongelmat
Ohjelmistoa tehdessä suurin ongelma oli TCP yhteyden luominen usealle käyttäjälle yhteen palvelimeen. C#:sta löytyi asynkroninen BeginAcceptTCPClient funktio, jolla yhteyksiä saatiin asynkronisesti yhdistettyä, mutta toteutus tapa aiheutti ongelman serverin sammuttamisessa. Kun TCPListener sammutetaan kyseinen funktio aiheuttaa exceptionin, eikä kyseisellä funktiolla ole yksinkertaista lopettamiskeinoa. Lopullinen toteutus nappaa exceptionin, ja ei tee sillä mitään. Tämä tiedettävästi aiheuta suurempia ongelmia ([Stackoverflow](http://stackoverflow.com/questions/1173774/stopping-a-tcplistener-after-calling-beginaccepttcpclient)). 

### 4.2 Bugit
Ohjelman viimeisimmässä versiossa ei ole löytynyt bugeja. 

### 4.3 Jatkokehitys
Jatkokehitysideoita on paljon, mutta tässä on keskeisimmät joita saatan joskus tehdä:
* Kirjainmerkit
* Historia
* Teema asetukset 
* Mahdollisuus luoda SQLite kanta johon tallennetaan käyttäjiä
* Voice chat

### 5. Ajankäyttö

| Viikko | Mitä tehtiin | Aika (saattoi mennä enemmänkin) |
|:----:|:----:|:-----:|
| 11 | Käyttöliittymä | 5h |
| 12 | Käyttöliittymän funktionaalisuus (paljon aikaa meni saada nappi toimimaan oikein tabcontrollissa) | 8h |
| 13 | Client funktionaalisuus, tcp yhteyden luominen ja testaus, pakettien luominen ja lähettäminen (yritin keksiä kuinka paketteja voitaisiin kategorisoida ja tunnistaa) | 15h |
| 14 | Client ja Serveri puolen korjaaminen, uudelleenkirjoittaminen | 16h |
| 15 | Bugien etsimistä ja korjaamista | 6h |

### 6. Analyysi
Projektin aikana opin wpf controllien tyylien muuttamista, kun yritin saada Buttonin toimimaan TabControllin sisällä ilman että TabItemissa on reunat joista painaessa TabItem valitaan päälimmäiseksi. Tarkoitus oli siis muuttaa TabItem pelkäksi napiksi josta painamalla ei vaihdeta lehteä vaan aiheutetaan Click event.   
Olen ennen kirjoittanut UDP:ta käyttäen soketti ohjelmia Javalla, mutta tässä projektissa lähdin käyttämään TCP sokettia joka aiheutti paljon hämmästelyä, jonka vuoksi opin UDP ja TCP -protokollien erot.   
Olen hyvin kiinostunut sokettien ohjelmoinnista mm. peleissä, joten tulevaisuudessa tulen opettelemaan lisää sokettien ohjelmointia.    
Lisäksi pitäisi opetella enemmän Data bindingia, jota ohjelmassa ei käytetty. 

### 7. Itsearviointi
Ohjelmassa ei käytetty kaikkia kurssilla opetettuja ominaisuuksia. Keskityin myös ehkä hieman liikaa sokettien ohjelmointiin, joka vei 70% ajasta jolloin 55 tuntia hupeni hyvin nopeasti. Ohjelmassa alkuperäisesti olisi ollut useampi ikkuna kuin kaksi ja lopullinen ohjelma on tästä syystä hieman tynkä. Opin kuitenkin harjoitustyön aikana paljon uutta. En osaa sanoa tarkkaa pisteytystä ohjelmasta. Aikaa ohjelmaan on käytetty kuitenkin yli 50 tuntia. Jos 30 pistettä on täydet niin kyllä uskoisin että yli puolet siitä kuuluisi ohjelmalla saada. 

