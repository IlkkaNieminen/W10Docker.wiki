## Vituaalikone ja sen asetukset.

```
Käyttöjärjestelmä: Windows 10 Enterprise

Keskusmuisti:8GB

Prosessori ytimet: 4

Kovalevy: 60GB

Verkkokortti:NAT
```

Virtuaalikoneen asennuksessa Intel VT-d otettu käyttöön.

## Docker-asennus.

Docker-työpöytäsovelluksen lataus osoitteesta:

`www.docker.com`

Työpöytäsovellusta asennettaessa virtualisoinnin käyttöönotto pitää olla merkittynä.
Tarvittaessa virtualisoinnin voi tarkistaa tai ottaa käyttöön Windowsin "Hyper-V Manager" hallinnasta.

Sovellus antaa mahdollisuuden tutustua tuotteeseen alussa ja tutoriaali on hyvä käydä läpi.
Siinä on joitakin valmiita komentoja, jotka voidaan sovelluksessa suoraan ajaa komentorivillä.
Hyvänä esimerkkinä komento:

```docker run -d -p 80:80 docker/getting-started```

Mene selaimella osoitteeseen:

```http://localhost/```

Sieltä saa nyt lisää tietoa.

## Docker-asetukset.

Työpöytäsovelluksessa voi asetuksista hallita käytettäviä resursseja.

Esimekkinä asetuksista --> Resources --> Advanced:

```
CPUs:2
Memory: 4.00GB
Swap: 2 GB
Disc image size: 64GB
```

Docker:n suositus on vähintään 4GB muistia.

## Docker sisällön lisääminen.

Lisätään esimerkkinä ubuntu.

Avaa komentokehote ja syötä komento:

```docker pull ubuntu```

Nyt Ubuntu on lisätty. Syötä komento:

```run -it ubuntu```

Olet nyt sisällä Ubuntussa.

Kokeile vaikka komentoa ```ls```

Sisällöt löytää myös työpöytäsovelluksesta.














