### Agurkai
### Komanda
KTU informatikos inžinerijos studentai:
* IFIN-2/1 Modestas Litvinas,
* IFIN-2/1 Žilvinas Šmuilys,
* IFIN-2/3 Gediminas Viliūnas.

### Techninė užduotis
Sukurti mobiliąją aplikaciją, kuri naudotojui suteiktų galimybę realiu laiku matyti svarbiausius įvykius žemėlapyje. Šios programėlės naudotojai gali perspėti kitus naudotojus apie įvairiausius įvykius, įvertinti / parašyti nuomonę apie aplankytas vietoves lankytinus objektus ir kt. Kiekvienas vartotojas turi savo profilio langą, kuriame saugoma jo informacija (vardas, pavardė ir tel. nr.) bei jo parašyti įrašai. Naudodami implementuotą "smeigtuko" funkciją vartotojai gali palikti atsiliepimus, kurie atsidurs jo profilyje, o aktualiausia informacija - atsiliepimų lange. 

### Architektūra

Programos funkcionavimas susideda iš 3 pagrindinių komponenčių - programos langų. Kekvienas programos langas atsakingas už skirtingas funkcijas, visų jų funkcijos ir paskirtis išvardytos žemiau
* "Map" - žemėlapio langas
* "Review" - žemėlapio smeigtukų informacijos langas. Šiame darbiniame lange vartotojas gali pamatyti visus per pastarąsias 24val. sukurtus žemėlapio smeigtukus.
* "Profile" - asmeninio profilio langas. Šiame lange saugomi vartojo kontaktiniai duomenys bei jo nuotrauka. Vartotojas pasikeitus šiems duomenims visada turi galimybę juos atnaujinti. Taip pat vartotojas šiame lange gali matyti visus( per visą programos gyvavimo laiką) sukurtus žemėlapio smeigtukus.

Kaip jau buvo galima suprasti šie langai tarpusavyje yra susije. Ši sąsaja pavaizduota paveikliuke žemiau
<img width="431" alt="image" src="https://github.com/GedasUps/Agurkeliai/assets/83981291/f7634b79-32d3-4105-8c53-1fb3d723f00e">

Iš aukščiau pateiktos schemos galime suprati, jog atsiliepimai tiek "profile" tiek "review" lange užkraunami iš tos pačios duomenų bazės. Šioje duomenų bazėje saugoma informacija apie vartotojo sukurtus žemėlapio smeigtukus. Reiktu atkreipti dėmėsi, jog duomenų bazėje informacija apie pati vartotoją nėra saugoma, tam naudojama specialus "SharedPreferences" objektas([plačiau apie "SharedPreferences"](https://developer.android.com/training/data-storage/shared-preferences) ), kuris prieinamas visuose programos languose.

Pats programos pagrindas yra MainActivity.java klasėje, OnCreate funkcijoje:
` protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        binding = ActivityMainBinding.inflate(getLayoutInflater());
        setContentView(binding.getRoot());
        sp = getSharedPreferences("Login", MODE_PRIVATE);//puts
        // mySql data base tried
        myDb = new ConnectioHelper(MainActivity.this);
        // Connect();
        ed = sp.edit();// init local data storing
        AndroidThreeTen.init(this);
        // Initialize the map fragment
        replaceFragment(new MapFragment());
        binding.bottomNavigationView.setOnItemSelectedListener(item -> {
            if (item.getItemId() == R.id.map) {
                // Do nothing if already on map
                replaceFragment(new MapFragment());
            } else if (item.getItemId() == R.id.review) {
                replaceFragment(new ReviewFragment());
            } else if (item.getItemId() == R.id.profile) {
                replaceFragment(new ProfileFragment());
            }
            return true;
        });
    }`
Būtent čia įvykdomos visos pagrindinės programos funkcijos. Kaip matome kodo fragmente, šioje funkcijoje yra palaikomas duomenų bazės veikimas ir apatinės naršymo juostos implementacija, kuri paleidžia pagrindius šios programos langos bei funkcijas ('Map', 'Reviews', 'Profile').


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
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>
<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File href="file:///C:/Users/ADMINI~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List href="file:///C:/Users/ADMINI~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;}
.xl66
	{text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl67
	{border:.5pt solid windowtext;}
img
	{width: 200px;
	height: 200px;
	object-fit: cover;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">

Žingsnis | Veiksmas | Rezultatas | Nuotrauka
-- | -- | -- | --
1 | Paspaudžiame ant paieškos lango | Įsijungia paieškos funkcija | ![image](https://github.com/GedasUps/Agurkeliai/assets/160856666/0c0e41e2-d58a-4272-a24b-cd8429037840)
2 | Įrašome neteisingą miesto pavadinimą | - | ![image](https://github.com/GedasUps/Agurkeliai/assets/160856666/a9720144-b093-4f9c-88d1-28e582f261b1)
3 | Randame reikiamą miestą | Surandamas miestas su panašiu pavadinimu | ![image](https://github.com/GedasUps/Agurkeliai/assets/160856666/dd3e2ddc-69be-4710-bd8e-13a275b60b6c)

</body>
</html>

"Smeigtuko" atsiradimo testavimas
<head>
<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File href="file:///C:/Users/ADMINI~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List href="file:///C:/Users/ADMINI~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;}
.xl66
	{text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl67
	{border:.5pt solid windowtext;}
img
	{width: 200px;
	height: 200px;
	object-fit: cover;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">

Žingsnis | Veiksmas | Rezultatas | Nuotrauka
-- | -- | -- | --
1 | Sukuriame smeigtuką už 2km | Smeigtukas atsiranda žemėlapyje| ![image](https://github.com/GedasUps/Agurkeliai/assets/160856666/b4af5c05-2ceb-4d6e-8126-003f03674800)
2 | Sukuriame smeigtuką už 30km | Smeigtukas atsiranda žemėlapyje | ![image](https://github.com/GedasUps/Agurkeliai/assets/160856666/71b0d30f-0a5e-43eb-94a4-ac84f5af30a0)
3 | Perkrauname programą | Lieka tik aktualūs smeigtukai (<20 km)| ![image](https://github.com/GedasUps/Agurkeliai/assets/160856666/f3d94f75-784e-44d6-955e-848d1f40878f)

</body>
</html>
### Architektūra



