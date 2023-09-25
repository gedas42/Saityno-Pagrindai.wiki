
#### T120B165 Saityno taikomųjų programų projektavimas

#### Projekto „City library“ ataskaita

Entities

Miestas->Biblioteka->Knyga

### 1.	Sprendžiamo uždavinio aprašymas

1.1.	Sistemos paskirtis
Projekto tikslas – paskatinti žmonės skaityti sudarant patogesnę prieigą prie bibliotekoje esamų knygų.
Aplikacija sukurs galimybę iš bet kur visiems asmenims matyti knygos prieinamumą ir datą iki kurios norima knyga yra užimta. Užsiregistravę vartotojai galės pasirinkti pasiėmimui norimą knygą arba vėliau ją grąžinti. Administratorius turės papildomas galimybes tvarkyti vartotojų paskyras bei pridėti, šalinti knygas ar redaguoti jau esamos knygos informaciją bei užimtumo statusą.
1.2.	Funkciniai reikalavimai

Neregistruotas naudotojas galės:
1.	Pasiekti internetinę aplikaciją.
2.	Matyti duomenis apie bibliotekoje esančias knygas.
3.	Užsiregistruoti sistemoje.

Prisijungęs vartotojas galės:
1.	Prisijungti prie sistemos
2.	Atsijungti nuo sistemos
3.	Matyti bibliotekos knygas
4.	Redaguoti savo profilį
5.	Pasiimti knygą
6.	Grąžinti knygą
7.	Atlikti knygų paiešką pagal pasirinktus kriterijus
8.	Matyti išsamią informaciją apie norimą knygą.

Administratorius galės:
1.	Pašalinti vartotoją
2.	Redaguoti knygos statusą sistemoje
3.	Pašalinti knygas
4.	Pridėti naujas knygas

 
 ### 2.	Sistemos architektūra

Sistemos dalys:

•	Kliento pusė (ang. Front-End) – naudojant vue.js;

•	Serverio pusė (angl. Back-End) – naudojant Python Flask. Duomenų bazė – MySQL.

![yuouo](https://github.com/gedas42/Saityno-Pagrindai/assets/61142327/e3c002dd-8456-4687-92ec-d6ff81d35e73)

pav. 1 UML deployment diagrama
