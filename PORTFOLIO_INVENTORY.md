# Keturių projektų inventorizacija — 2026-12-25
Bendra taisyklė: kiekvienam projektui Web, Android, iOS; jokių mokamų paslaugų be savininko sutikimo. Naujos funkcijos stabdomos iki inventorizacijos. Nieko netrinti.

## GOLD MINE PRO
GitHub ryytis-cloud/gold-mine-pro, main. Vieša V2 https://gold-mine-pro.onrender.com/; originali V3 https://gold-mine-pro-v3-rytis.blondtune8193.chatgpt.site; Sites appgprj_6b281b6503d88191bec225de4540b007. index.html V2.7, v3-preview.html, design-lab.html. PROJECT_STATUS.md — paleidimo planas. Originalaus fono šaltinis neatgautas; savininkas pateikė du ekrano vaizdus. Realūs naršyklės testai ir AdSense sprendimas nepatvirtinti.

## RM Market
GitHub ryytis-cloud/rm-market. Patikrintos šakos main, rm-market-standalone, rm-market-v0.2, rm-market-v0.3, rm-market-v0.4, rm-market-v0.5, rm-market-v0.6, rm-market-v0.7, rm-market-v0.8, rm-market-v0.8.1. Main tik v0.1. Standalone README dokumentuoja DB, vaidmenis, tiekėjų patvirtinimą, užsakymus, demo 3% komisinį, pokalbius, vertinimus, moderavimą, nuotraukas. Tikri mokėjimai nėra įdiegti pagal dokumentaciją. Funkcijų ir diegimo testai dar nepatvirtinti. Nustatyti naujausią šaką pagal kodą ir commit istoriją.

## RM Ride
GitHub ryytis-cloud/rm-ride, main. README nurodo V0.26 vietinį prototipą, uždarą Kauno pilotą, PWA, žemėlapius, saugumą ir mokėjimus kaip prioritetus. package.json pagrindiniame kataloge nerastas. Atgauti visą prototipą, patikrinti failus ir testus.

## RM Estimate Pro
Atskira GitHub saugykla tarp prieinamų nerasta. Ankstesnė ataskaita: V11.6, RM_ESTIMATE_PRO_V11_6_BETA.zip, RM_PASIULYMAS_V11_6.pdf, 117 testų; testai nepakartoti. Bibliotekoje rastas V11.6 PDF ir V11.5 tęsinio dokumentas, nurodantis 129 failus. ZIP dar neatgautas. Vidaus įrengimo specialybės, ne vien GKP. Atgauti archyvą, patikrinti turinį, išsaugoti atskiroje saugykloje.

## Atviri klausimai
Originalūs grafikos failai; visų šakų failų inventorius; RM Ride ir Estimate archyvai; diegimų būklė; realūs testai; atskiri projektų tęsinio dokumentai. Inventorizacija nebaigta. Šis registras yra laikinas bendras indeksas, ne kitų projektų kodo perkėlimas.

## Papildoma patikra 2026-12-25
GitHub rekursiniai medžiai netrumpinti: RM Ride main 12 įrašų, 10 failų, įskaitant RM_RIDE_V026-1.zip, demo.py, pricing.py, routing.py, tris testų failus ir CI. Archyvas rastas, turinys dar nepatikrintas. RM Market standalone 198 medžio įrašai, DB, krepšelio optimizavimo, kainų palyginimo, paieškos, atsarginių kopijų, CI ir testų failai. GOLD MINE PRO main 9 failai; atskiro originalaus grafikos failo nėra.
Render: RM Market pilot srv-dcm3mp6k1f9s73cnb730 live commit e531ad17266a9c2d3628e96ade8da727603011fe 2026-12-25 10:27 UTC; commit aprašyme 1000 kontrolinių krepšelio optimizavimo atvejų, rezultatai nepatikrinti. GOLD MINE PRO srv-dcgr6slbedkc73c9c6v0 live commit dee50384f05ac1d0d95e2edb0f0b623efd5ed009 15:03 UTC, design-lab paskelbtas. Live statusas nėra funkcijų testas. Kitų dviejų projektų Render paslaugų šiame workspace nerasta. Inventorizacija tęsiama.

## CI ir versijų patikra
RM Market standalone HEAD 0d0b4580f66b8fae9ea2ad7e315773a234204bc5, naujesnis už Render live e531ad17266a9c2d3628e96ade8da727603011fe. Naujausias CI 51770627888 success, paskutiniai penki success. HEAD pridėjo pristatymo slenksčius ir pradinį manifestą. RM Ride HEAD 3126c378402ff9c63e34c35b06d671b02903d288; paskutiniai penki CI failure. Run 51781231810: Verify source is present failure, Run tests skipped. Workflow reikalauja pilot.py ir test_pilot.py, kurių nėra main medyje; patikrinti ZIP prieš taisant. GOLD MINE PRO Actions runs 0. Jokie testai šios inventorizacijos metu nebuvo naujai paleisti. 

## RM Ride ZIP patikra
Iš GitHub gautas RM_RIDE_V026-1.zip (51302 baitai), perskaitytas ZIP centrinis katalogas. Jame yra pilot.py ir test_pilot.py, server.py, accounts.py, dispatch.py, rides.py, routing.py, reservations.py, payment_gateway.py, finance.py, admin_api.py, schema.sql, demo.html, pilot.html ir kiti moduliai bei testai. Trūkstami CI failai archyve rasti. Archyvo failų turinys, CRC ir testų veikimas dar nepatikrinti; archyvas neišskleistas į repo. Kitas veiksmas: saugiai išskleisti atskiroje šakoje ir paleisti testus, neperrašant main.

## Bibliotekos archyvų patikra
Bibliotekos metaduomenų sąraše rastas /RM_ESTIMATE_PRO_V11_6_BETA.zip (file_0000000023548210b802f0e241d8cea4). Originalūs baitai atgauti: 323673 baitai, 132 ZIP įrašai, Python zipfile.testzip() grąžino None (CRC klaidų nėra). Rasti Python ir JS testų failai. Testai dar nepaleisti. Bibliotekoje taip pat rastos RM Ride V01–V026 kopijos, RM Market v0.1 ZIP, ankstesnės Estimate kopijos ir Gold Mine Pro V3 svetainės įrašas. Ride bibliotekos ZIP materializacija atmesta dėl prieigos; GitHub kopijos centrinis katalogas patikrintas anksčiau. Originali Gold Mine grafika dar neatgauta.
