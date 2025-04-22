Mäng

1. Klass Player
Klass Player modelleerib mängijat ja tema olekud, sealhulgas tervise, energia ja
toidu. Igal mängijal on:
 hp (tervis) — hetke tervise tase,
 energy (energia) — kui palju energiat on mängijal alles,
 food (toit) — toidu kogus, mis mängijal on,
 alive (elus või mitte) — mängija seisund (elus või surnud).
Klassi Player meetodid:
 rest — mängija puhkab. Ta kaotab 1 ühiku toitu, kuid taastab 3 ühikut
energiat. Kui toitu pole, ei saa puhata.
 move — mängija liigub. See tegevus kulutab 2 ühikut energiat ja toob
kaasa juhusliku sündmuse (näiteks toidu leidmine, lõksu sattumine või
tervise taastamine).
 random_event — genereerib juhusliku sündmuse:
o nothing: midagi ei juhtu,
o food: mängija leiab toitu (1 kuni 2 ühikut),
o trap: mängija satub lõksu ja kaotab tervist (2 kuni 5 ühikut),
o heal: mängija leiab ravimikomplekti ja taastab tervist (1 kuni 4
ühikut).

 status — kuvab mängija praeguse oleku (päev, tervis, energia, toit).

2. Funktsioon game_loop
See on peamine mängu tsükkel, mis kontrollib mängu käiku. Selles funktsioonis:
 Loodakse uus mängija objekt algväärtustega (tervis 10, energia 5, toit 3).
 Määratakse mängu kestus (7 päeva) ja jälgitakse hetke päeva.
 Mäng algab tervituse ja eesmärgi infoga: ela üle 7 päeva.
 Tsükkel jätkub, kuni mängija sureb või kõik päevad on läbi. Iga päev:
o Kuvatakse mängija olek (tervis, energia, toit, päev).
o Mängija valib ühe kolmest tegevusest:
1. Puhkamine — taastab energiat, aga kulutab toitu.
2. Liikumine — kulutab energiat, võib tuua juhusliku
sündmuse, mis mõjutab tervist, toitu või muid parameetreid.

3. Päeva vahele jätmine — ei tee midagi.
o Iga päeva lõpus suureneb päeva number ja toimub 1 sekundi
pikkune viivitus (reaalse aja simulatsiooniks).

3. Mängu lõpp
Kui mäng lõpeb (kui mängija sureb või elab kõik päevad üle):
 Kui mängija jääb ellu, kuvatakse võiduteade.
 Kui mängija sureb, kuvatakse tema surma teade.

Mängu töö näide:
1. Mängu alguses kuvatakse mängija olek ja ta peab valima, mida teha.
2. Pärast ühe tegevuse valimist (näiteks puhkus), kuvatakse, kuidas tema
ressursid (energia, toit jne) muutuvad.
3. Iga päevaga muutub olukord, ja mängija satub juhuslikele sündmustele.
4. Kui mängija tervis langeb nulli, lõpeb mäng.