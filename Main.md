### Komanda
KTU informatikos inžinerijos studentai:
* IFIN-2/1 Modestas Litvinas,
* IFIN-2/1 Žilvinas Šmuilys,
* IFIN-2/3 Gediminas Viliūnas.

### Techninė užduotis
Sukurti mobiliąją aplikaciją, kuri naudotojui suteiktų galimybę realiu laiku matyti svarbiausius įvykius žemėlapyje. Šios programėlės naudotojai gali perspėti kitus naudotojus apie įvairiausius įvykius, įvertinti / parašyti nuomonę apie aplankytas vietoves lankytinus objektus ir kt. Kiekvienas vartotojas turi savo profilio langą, kuriame saugoma jo informacija (vardas, pavardė ir tel. nr.) bei jo parašyti įrašai. Naudodami implementuotą "smeigtuko" funkciją vartotojai gali palikti atsiliepimus, kurie atsidurs jo profilyje, o aktualiausia informacija - atsiliepimų lange. 


### Naudotojo dokumentacija
Programa veikia gana intuityviai, pagrinde visi veiksmai atliekami žemėlapio - "Map" lange. Būtent šis langas ir yra atidaromas iš kart paleidus programą.

<img width="216" alt="Screenshot_20240524-111552" src="https://github.com/GedasUps/Agurkeliai/assets/83981291/4eb70eba-bb07-40a2-8c22-6492b718834f">

Šis langas - "Google maps" žemėlapis, kuriuo galima naudotis beveik taip pat, kaip ir populiariąją "Google Maps" programa, tačiau skirtumas toks, jog mūsų aplikacija pritaikyta ne navigacijai, o vietovių atsiliepimams ir įvertinimams rašyti, paliekant ant žemėlapio "smeigtuką".

<img width="216" alt="Screenshot_20240524-111606" src="https://github.com/GedasUps/Agurkeliai/assets/83981291/ba0c25a8-d6f3-4ef8-8094-31956ab41a42">

Pakartotinai spaudžiant ant naujo smeigtuko atsiras langas, kuriame galima palikti komentarą. Šie smeigtukai ir bus naudojimai susieti specifiniai vietovei su vartotojo komentaru.

<img width="216" alt="Screenshot_20240524-111615" src="https://github.com/GedasUps/Agurkeliai/assets/04062eb8-5f35-4733-b471-e9d92e269bd0">

Programa neleidžia rankiniu būdu vartotojui pakeisti šiame lange savo vardo - tai turi būti atliekama "profile" lange ir tik tada vartotojo vardas ir šiame lange pasikeis.

<img width="216" alt="Screenshot_20240524-111615" src="https://github.com/GedasUps/Agurkeliai/assets/83981291/37b5d5ac-44af-4274-ba49-3fdfa6cc2bde">

Pakartotinai paleidus programą šie smeigtukai ant žemėlapio atsiras automatiškai, o ant jų paspaudus bus galima pamatyti ankščiau paliktą komentarą.

<img width="216" alt="Screenshot_20240524-111928" src="https://github.com/GedasUps/Agurkeliai/assets/83981291/e98450d3-af77-4e8f-844b-884c1ac87d80">

Kadangi smeigtukų gali "prisigeneruoti" labai daug, vartotojui bus rodomi tik aktualiausi t.y. nutolę nuo vartotojo lokacijos ne didesniu, kaip 20 km. spinduliu.
Taipogi visus savo sukurtus komentarus / smeigtukus vartotojas gali pamatyti "profile" lange, kur kiekvienas smeigtukas turi laiko žyma, jūsų vardą ("username") ir problemos aprašą. Šiame lange vartotojas gali pakeisti ir savo telefono numerį, el. pašto adresą, vartotojo vardą bei vartotojo nuotrauką/paveikslėlį.

<img width="216" alt="Screenshot_20240524-113139" src="https://github.com/GedasUps/Agurkeliai/assets/83981291/36fbebff-2778-4834-b91b-ebfbd62ba5e5">

Jeigu vartotojas nuspręstu pamatyti visų aktualių smeigtukų sąrašą t.y. visi smeigtukai sukurti per pastarasis 24 val., tai galėtų padaryti nuėjęs į "reviews" sekcija/langą. Jame vartotojas turėtų išvysti tokią pat informaciją, kaip ir "profile" lange apie smeigtukus, tačiau smeigtukai bus pateikiami sukurti visų programos vartotojų per paskutiniais 24val.

<img width="216" alt="share_3443476165938184788" src="https://github.com/GedasUps/Agurkeliai/assets/83981291/7f1459d1-4144-4df1-b34e-08b24bd61266">

### Testavimas ir jo rezultatai

Klaidingos lokacijos įvedimas


### Architektūra



