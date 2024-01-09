

INFORMATIKOS FAKULTETAS

**T120B165 Saityno taikomųjų programų projektavimas**

**Projekto „Library“ ataskaita**




<table><tr><th colspan="1" rowspan="2" valign="top"></th><th colspan="1" valign="top">Studentas:</th><th colspan="1" valign="top">Gedas Kambaras, IFF-0/7</th></tr>
<tr><td colspan="1" valign="top">Dėstytojai:</td><td colspan="1" valign="top"><p>Tomas Blažauskas</p><p>Tomas Lukošius</p><p>Baltulionis Simonas</p></td></tr>
</table>


KAUNAS 2024
# Turinys
[1.	Sprendžiamo uždavinio aprašymas	3](#_toc155673234)

[1.1.	Sistemos paskirtis	3](#_toc155673235)

[1.2. Funkciniai reikalavimai	3](#_toc155673236)

[2.	Sistemos architektūra	4](#_toc155673237)

[3.	API specifikacija	4](#_toc155673238)

[3.1.	Miestų API metodai	5](#_toc155673239)

[3.2.	Bibliotekų API metodai	7](#_toc155673240)

[3.3.	Knygų API metodai	9](#_toc155673241)

[3.4.	Prisijungimo API metodai	12](#_toc155673242)

[4.	Sistemos naudotojo sąsaja	13](#_toc155673243)

[4.1.	Sistemos prezentacijos puslapis	13](#_toc155673244)

[4.2.	Sistemos internetinė aplikacija	13](#_toc155673245)

[Išvados	18](#_toc155673246)


1. # <a name="_toc155673234"></a>Sprendžiamo uždavinio aprašymas
   1. ## <a name="_toc155673235"></a>Sistemos paskirtis
Projekto tikslas – paskatinti žmonės skaityti sudarant patogesnę prieigą prie bibliotekoje esamų knygų. Aplikacija sukurs galimybę iš bet kur visiems asmenims matyti knygos prieinamumą ir datą iki kurios norima knyga yra užimta. Užsiregistravę vartotojai galės pasirinkti pasiėmimui norimą knygą arba vėliau ją grąžinti. Administratorius turės papildomas galimybes tvarkyti vartotojų paskyras bei pridėti, šalinti knygas ar redaguoti jau esamos knygos informaciją bei užimtumo statusą. 
## <a name="_toc155673236"></a>1.2. Funkciniai reikalavimai
Neregistruotas naudotojas galės:

1. Pasiekti internetinę aplikaciją.
1. Matyti duomenis apie bibliotekoje esančias knygas.
1. Užsiregistruoti sistemoje.

Prisijungęs vartotojas galės:

1. Prisijungti prie sistemos
1. Atsijungti nuo sistemos
1. Matyti bibliotekos knygas
1. Pasiimti knygą
1. Grąžinti knygą
1. Atlikti knygų paiešką pagal pasirinktus lokaciją
1. Matyti informaciją apie norimą knygą.

Administratorius galės:

1. Redaguoti knygos statusą sistemoje
1. Pašalinti knygas
1. Pridėti naujas kayas


1. # <a name="_toc155673237"></a>Sistemos architektūra
Sistemos sudedamosios dalys:

- Kliento pusė (ang. Front-End) – naudojant Vue.js + Vuex + Vue-router + axios;
- Serverio pusė (angl. Back-End) – naudojant Python Flask framework‘ą . Duomenų bazė – MySql.
  - Pagrindinis servisas – duomenų bazės valdymas, autentifikacija;
  - Pagalbinis servisas – duomenų gavimui iš bibliotekos API , reikiamų užklausų formavimui.

1 pav. pavaizduota kuriamos sistemos diegimo diagrama. Iš diagramos matosi, kad sistemos failų talpinimui yra naudojami Microsoft azure. Kiekviena sistemos dalis yra diegiama atskirame serveryje. Internetinė aplikacija bei prezentacinis puslapis klientams yra pasiekiama per HTTP protokolą. Naudojant Library API yra vykdomas duomenų paėmimas ir manipuliacijos duomenų bazėje.

1 *pav. Sistemos „Library“ diegimo diagrama*
1. # <a name="_toc155673238"></a>API specifikacija
`	`Tam, kad būtų išlaikomas nuoseklumas, sistemos API metodai bus aprašomi lentelėmis (žr. 1 lentelę). Jose pateikiama svarbiausia bei būtina informacija sėkmingam užklausos vykdymui. Taip pat pateikiama informacija apie galimas klaidas, kurios gali iškilti apdorojant tam tikrą API užklausą. Verta paminėti, kad kelias iki metodo yra nurodomas tik parašant URL galutinę dalį, nes domenas, akivaizdu, gali skirtis.

1 *lentelė. API specifikacijos šablonas* 

|API metodas||
| - | - |
|Paskirtis||
|Kelias iki metodo (angl. route)||
|Užklausos struktūra||
|Užklausos „Header“ dalis||
|Atsakymo struktūra||
|Atsakymo kodas||
|Galimi klaidų kodai||

1. ## <a name="_toc155673239"></a>Miestų API metodai
*2 lentelė. Cities get (GET) specifikacija* 

|API metodas|Citites get (GET)|
| - | - |
|Paskirtis|Gauti miestų sąrašą.|
|Kelias iki metodo (angl. route)|/api/cities|
|Užklausos struktūra|-|
|Užklausos „Header“ dalis|-|
|Atsakymo struktūra|<p>[</p><p>`  `{</p><p>`    `"id": "...",</p><p>`    `"name": "...",</p><p>`    `"population": "...",</p><p>`  `}, ...</p><p>]</p>|
|Atsakymo kodas|200 (OK)|
|Galimi klaidų kodai|404 – URL nurodyta prekybos vieta neegzistuoja.|

*3 lentelė. City get (GET) specifikacija* 

|API metodas|City get (GET)|
| - | - |
|Paskirtis|Gauti individualaus miesto informaciją.|
|Kelias iki metodo (angl. route)|/api/cities/{cityID}|
|Užklausos struktūra|-|
|Užklausos „Header“ dalis|-|
|Atsakymo struktūra|<p>`  `{</p><p>`    `"id": "...",</p><p>`    `"name": "...",</p><p>`    `"population": "...",</p><p>`  `},</p>|
|Atsakymo kodas|200 (OK)|
|Galimi klaidų kodai|404 – URL nurodyta prekybos vieta neegzistuoja.|


*4 lentelė. City update (PUT) specifikacija* 

|API metodas|City update (PUT)|
| - | - |
|Paskirtis|Keisti miesto informaciją.|
|Kelias iki metodo (angl. route)|/api/cities/{cityID}|
|Užklausos struktūra|<p>{</p><p>`    `"name": "...",</p><p>`    `"population": "...",</p><p>},</p>|
|Užklausos „Header“ dalis|Authorization: Bearer {token}|
|Atsakymo struktūra|-|
|Atsakymo kodas|201 (OK)|
|Galimi klaidų kodai|<p>401 – jei siunčiamas autorizacijos JWT žetonas yra neteisingas.</p><p>404 – URL nurodyta prekybos vieta neegzistuoja.</p><p>500 – jei iškyla problema/klaida saugant duomenis duomenų bazėje.</p>|

*5 lentelė. City delete (DELETE) specifikacija* 

|API metodas|City delete (DELETE)|
| - | - |
|Paskirtis|Ištrinti miestą.|
|Kelias iki metodo (angl. route)|/api/cities/{cityID}|
|Užklausos struktūra|-|
|Užklausos „Header“ dalis|Authorization: Bearer {token}|
|Atsakymo struktūra|-|
|Atsakymo kodas|200 (OK)|
|Galimi klaidų kodai|<p>401 – jei siunčiamas autorizacijos JWT žetonas yra neteisingas.</p><p>404 – URL nurodyta prekybos vieta neegzistuoja.</p><p>500 – jei iškyla problema/klaida saugant duomenis duomenų bazėje.</p>|

*6 lentelė. City create (POST) specifikacija*

|API metodas|City create (POST)|
| - | - |
|Paskirtis|Sukurti miestą.|
|Kelias iki metodo (angl. route)|/api/cities|
|Užklausos struktūra|<p>`  `{</p><p>`    `"name": "...",</p><p>`    `"population": "...",</p><p>`  `},</p>|
|Užklausos „Header“ dalis|Authorization: Bearer {token}|
|Atsakymo struktūra|<p>`  `{</p><p>`    `"id": "...",</p><p>`    `"name": "...",</p><p>`    `"population": "...",</p><p>`  `},</p>|
|Atsakymo kodas|200 (OK)|
|Galimi klaidų kodai|404 – URL nurodyta prekybos vieta neegzistuoja.|

1. ## <a name="_toc155673240"></a>Bibliotekų API metodai
*7 lentelė. Libraries get (GET) specifikacija* 

|API metodas|Libraries get (GET)|
| - | - |
|Paskirtis|Gauti gauti bibliotekų sąrašą.|
|Kelias iki metodo (angl. route)|/api/cities/{cityID}/libraries|
|Užklausos struktūra|-|
|Užklausos „Header“ dalis|-|
|Atsakymo struktūra|<p>[</p><p>`  `{</p><p>`    `"id": "...",</p><p>`    `"name": "...",</p><p>`    `"address": "...",</p><p>`    `"city\_id": "...",</p><p>`  `}, ...</p><p>]</p>|
|Atsakymo kodas|200 (OK)|
|Galimi klaidų kodai|404 – URL nurodyta prekybos vieta neegzistuoja.|

*8 lentelė. Library get (GET) specifikacija* 

|API metodas|Library get (GET)|
| - | - |
|Paskirtis|Gauti individualią biblioteką.|
|Kelias iki metodo (angl. route)|/api/cities/{cityID}/libraries/{libraryID}|
|Užklausos struktūra|-|
|Užklausos „Header“ dalis|-|
|Atsakymo struktūra|<p>`  `{</p><p>`    `"id": "...",</p><p>`    `"name": "...",</p><p>`    `"address": "...",</p><p>`    `"city\_id": "...",</p><p>`  `}</p>|
|Atsakymo kodas|200 (OK)|
|Galimi klaidų kodai|404 – URL nurodytas užsakymas neegzistuoja.|

*9 lentelė. Library create (POST) specifikacija* 

|API metodas|Library create (POST)|
| - | - |
|Paskirtis|Sukurti naują biblioteką.|
|Kelias iki metodo (angl. route)|/api/cities/{cityID}/libraries|
|Užklausos struktūra|<p>{</p><p>`    `"name": "...",</p><p>`    `"address": "...",</p><p>}</p>|
|Užklausos „Header“ dalis|Authorization: Bearer {token}|
|Atsakymo struktūra|<p>`  `{</p><p>`    `"id": "...",</p><p>`    `"name": "...",</p><p>`    `"address": "...",</p><p>`    `"city\_id": "...",</p><p>`  `}</p>|
|Atsakymo kodas|201 (Created)|
|Galimi klaidų kodai|<p>400 – jei užklausos struktūra nėra teisinga.</p><p>401 – jei siunčiamas autorizacijos JWT žetonas yra neteisingas.</p><p>404 – URL nurodyta prekybos vieta neegzistuoja.</p><p>500 – jei iškyla problema/klaida saugant duomenis duomenų bazėje.</p>|

*10 lentelė. Library delete (GET) specifikacija* 

|API metodas|Library delete (DELETE)|
| - | - |
|Paskirtis|Ištrinti biblioteką.|
|Kelias iki metodo (angl. route)|/api/cities/{cityID}/libraries/{libraryID}|
|Užklausos struktūra|-|
|Užklausos „Header“ dalis|Authorization: Bearer {token}|
|Atsakymo struktūra|-|
|Atsakymo kodas|200 (OK)|
|Galimi klaidų kodai|<p>401 – jei siunčiamas autorizacijos JWT žetonas yra neteisingas.</p><p>404 – URL nurodytas užsakymas neegzistuoja.</p>|

*11 lentelė. Library edit (GET) specifikacija* 

|API metodas|Library edit (PUT)|
| - | - |
|Paskirtis|Redaguoti biblioteką.|
|Kelias iki metodo (angl. route)|/api/cities/{cityID}/libraries/{libraryID}|
|Užklausos struktūra|<p>{</p><p>`    `"name": "...",</p><p>`    `"address": "...",</p><p>}</p>|
|Užklausos „Header“ dalis|Authorization: Bearer {token}|
|Atsakymo struktūra|<p>`  `{</p><p>`    `"id": "...",</p><p>`    `"name": "...",</p><p>`    `"address": "...",</p><p>`    `"city\_id": "...",</p><p>`  `}</p>|
|Atsakymo kodas|200 (OK)|
|Galimi klaidų kodai|<p>401 – jei siunčiamas autorizacijos JWT žetonas yra neteisingas.</p><p>404 – URL nurodytas užsakymas neegzistuoja.</p>|

1. ## <a name="_toc155673241"></a>Knygų API metodai
*12 lentelė. Order products index (GET) specifikacija* 

|API metodas|Books get (GET)|
| - | - |
|Paskirtis|Gauti knygų sąrašą.|
|Kelias iki metodo (angl. route)|/api/cities/{cityID}/libraries/{libraryID}/books|
|Užklausos struktūra|-|
|Užklausos „Header“ dalis|-|
|Atsakymo struktūra|<p>[</p><p>`  `{</p><p>`    `"id": "...",</p><p>`    `"library\_id": "...",</p><p>`    `"author": "...",</p><p>`    `"name": "...",</p><p>`    `"pages": ...,</p><p>`    `"print\_year": ...,</p><p>`    `"taken\_by": "..."</p><p>`  `}, ...</p><p>]</p>|
|Atsakymo kodas|200 (OK)|
|Galimi klaidų kodai|404 – URL nurodytas užsakymas neegzistuoja.|

*13 lentelė. Order product get (GET) specifikacija* 

|API metodas|Book get (GET)|
| - | - |
|Paskirtis|Gauti knygos informaciją.|
|Kelias iki metodo (angl. route)|/api/cities/{cityID}/libraries/{libraryID}/books/{bookID}|
|Užklausos struktūra|-|
|Užklausos „Header“ dalis|-|
|Atsakymo struktūra|<p>`  `{</p><p>`    `"id": "...",</p><p>`    `"library\_id": "...",</p><p>`    `"author": "...",</p><p>`    `"name": "...",</p><p>`    `"pages": ...,</p><p>`    `"print\_year": ...,</p><p>`    `"taken\_by": "..."</p><p>`  `},</p>|
|Atsakymo kodas|200 (OK)|
|Galimi klaidų kodai|404 – URL nurodytas užsakymas arba užsakymo prekė neegzistuoja.|

*14 lentelė. Book update (PUT) specifikacija* 

|API metodas|Book update (PUT)|
| - | - |
|Paskirtis|Redaguoti knygą.|
|Kelias iki metodo (angl. route)|/api/cities/{cityID}/libraries/{libraryID}/books/{bookID}|
|Užklausos struktūra|<p>`  `{</p><p>`    `"author": "...",</p><p>`    `"name": "...",</p><p>`    `"pages": ...,</p><p>`    `"print\_year": ...,</p><p>`    `"taken\_by": "..."</p><p>`  `},</p>|
|Užklausos „Header“ dalis|Authorization: Bearer {token}|
|Atsakymo struktūra|-|
|Atsakymo kodas|204 (No Content)|
|Galimi klaidų kodai|<p>401 – jei siunčiamas autorizacijos JWT žetonas yra neteisingas.</p><p>404 – URL nurodytas užsakymas arba užsakymo prekė neegzistuoja.</p><p>500 – jei iškyla problema/klaida saugant duomenis duomenų bazėje.</p>|

*15 lentelė. Book delete (DELETE) specifikacija* 

|API metodas|Book delete (DELETE)|
| - | - |
|Paskirtis|Book delete.|
|Kelias iki metodo (angl. route)|/api/cities/{cityID}/libraries/{libraryID}/books/{bookID}|
|Užklausos struktūra|-|
|Užklausos „Header“ dalis|Authorization: Bearer {token}|
|Atsakymo struktūra|-|
|Atsakymo kodas|204 (No Content)|
|Galimi klaidų kodai|<p>401 – jei siunčiamas autorizacijos JWT žetonas yra neteisingas.</p><p>404 – URL nurodytas užsakymas arba užsakymo prekė neegzistuoja.</p><p>500 – jei iškyla problema/klaida saugant duomenis duomenų bazėje.</p>|

*16 lentelė  Book create (POST) specifikacija*

|API metodas|Book create (POST)|
| - | - |
|Paskirtis|Book create.|
|Kelias iki metodo (angl. route)|/api/cities/{cityID}/libraries/{libraryID}/books|
|Užklausos struktūra|<p>`  `{</p><p>`    `"id": "...",</p><p>`    `"library\_id": "...",</p><p>`    `"author": "...",</p><p>`    `"name": "...",</p><p>`    `"pages": ...,</p><p>`    `"print\_year": ...,</p><p>`    `"taken\_by": "..."</p><p>`  `},</p>|
|Užklausos „Header“ dalis|Authorization: Bearer {token}|
|Atsakymo struktūra|-|
|Atsakymo kodas|201 (CREATED)|
|Galimi klaidų kodai|<p>401 – jei siunčiamas autorizacijos JWT žetonas yra neteisingas.</p><p>404 – URL nurodytas užsakymas arba užsakymo prekė neegzistuoja.</p><p>500 – jei iškyla problema/klaida saugant duomenis duomenų bazėje.</p>|

1. ## <a name="_toc155673242"></a>Prisijungimo API metodai
*17 lentelė. LOGIN (POST) specifikacija* 

|API metodas|Login (POST)|
| - | - |
|Paskirtis|Prisijungimas|
|Kelias iki metodo (angl. route)|/api/login|
|Užklausos struktūra|<p>{</p><p>"name":"...",</p><p>"password":"..."</p><p>}</p>|
|Užklausos „Header“ dalis|-|
|Atsakymo struktūra|<p>{</p><p>"access\_token":"...",</p><p>}</p>|
|Atsakymo kodas|200 (OK)|
|Galimi klaidų kodai|401 – jei blogi kredencialai.|

*18 lentelė. Logout (POST) specifikacija* 

|API metodas|Organizations create (POST)|
| - | - |
|Paskirtis|Sukurti nauja organizaciją.|
|Kelias iki metodo (angl. route)|/api/logout|
|Užklausos struktūra|<p>-</p><p></p>|
|Užklausos „Header“ dalis|-|
|Atsakymo struktūra|-|
|Atsakymo kodas|200 (OK)|
|Galimi klaidų kodai|404 – (error\_|

1. # <a name="_toc155673243"></a>Sistemos naudotojo sąsaja
`	`Kaip ir apibrėžta funkciniuose reikalavimuose bei sistemos architektūroje, pačią sistemą sudaro dvi naudotojo sąsajos dalys – svetainės prezentacijos puslapis bei internetinė aplikacija.
1. ## <a name="_toc155673244"></a>Sistemos prezentacijos puslapis
`	`Sistemos prezentacijos puslapis yra skirtas supažindinti pirminiam sistemos vaizdui. Iš šio “Home” puslapio vartotojai gales išskleisti ikoną esančią dešinėje ir prisijungti arba registruotis arba eiti į kitą puslapį.

2 *pav. Prezentacijos puslapis*

1. ## <a name="_toc501148309"></a><a name="_toc155673245"></a>Sistemos internetinė aplikacija

Puslapis tiesiogiai neves į bibliotekų ar knygų puslapį, o privers vartotoją pagal sąsajų eiliškumą eiti per miestą, tada pasirinkti knygyną, ir tik tada pasiūlyti jam atitinkamas knygas. 

Miestų puslapyje bus pateika informacija apie miestus, o teises turintiems vartotojams juos redaguoti, pašalinti ar pridėti naujus. Paspaudus ant miesto, bus nueinama į puslapį, kuriame rodys tame mieste esančias bibliotekas.

*pav. 3 Cities page*


*pav. 4 Libraries page*

Knygų puslapyje dar bus galima ir prisijungusiam vartotojui pasiimti knygą skaitymui, taip nereikalaujama bus papildomo žmogaus įsikišimo ir Sistema veiks pasitikėjimo principu.

*pav. 5 Books page*

Pasirinkus ištrynimo opciją, naudotojui bus pateikiamas papildomas langas, kuriame jis turės patvirtinti norimą veiksmą. 

*pav. 6 Delete prompt.*



Kai vartotojas atsijungs, jis pus nuvestas atgal į prisijungimo puslapį. Į jį vartotojas	gali nueiti iš iš home puslapio. 

*pav. 7 Login page*

Kai kuriama ar redaguoja viena iš esybių, bus išmetamas modalinis langas, kuriame reikės supildyti informaciją arbą ją pakoreguoti. Neatlikus pakeitimų arba nepraėjus validacijos, pakeitimai nebus išsaugomi duomenų bazėje.

*pav. 8 Edit/Create modal*


# <a name="_toc155673246"></a>Išvados

Projektą pavyko atlikti sėkmingai. Sunkumų kilo implementuojant autorizacijos token’o atnaujinimą ir naudojantis Microsoft Azure talpykla, kadangi tai buvo nauji dalykai su kuriais susidūriau praktikoje. Projekto eigoje paruoštas dizainas ne 100% atitiko planuoto dizaino viziją dėl implementacinių apribojimo sugebėjimo galimybių. Darbas patalpintas github talpykloje adresu https://github.com/gedas42/Saityno-Pagrindai.
18

