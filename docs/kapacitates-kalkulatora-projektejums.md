# TNA kapacitātes kalkulatora uzlabojumi: izvērtējums un projektējums

Statuss: projektējums ieviešanai, 11.12.2026. Kods vēl nav mainīts.

Šis dokuments ir nodošanas materiāls ieviesējam. Tas apraksta, kā aprēķins strādā šobrīd, ko un kur mainīt, un kādi lēmumi vēl jāpieņem pasūtītājam. Iestāžu dati no resora sistēmu Excel šeit apzināti nav iekļauti, jo šis repozitorijs ir publisks.

## 1. Kur atrodas kods

Kalkulators nav šajā repozitorijā. Tas ir `jurispuce/tna-concept` (privāts), fails `app/public/lomas/index.html`: viens 734 rindu HTML fails ar iebūvētu CSS un JavaScript, versija "v0.4 darba versija · 24.11.2026". To kā statisku failu izvieto kopā ar cenošanas rīku (`app/`, Vite + React + vitest), bet ar to nav saistīts. Automātisku testu plānotājam nav.

Lēmums: izmaiņas veic `tna-concept`, nevis pārceļ uz šo repozitoriju.

## 2. Kā aprēķins strādā šobrīd

### Ievade (cilne "Kapacitātes plānotājs")

| Lauks | Atslēga | Vērtības |
|---|---|---|
| Sistēmu skaits: vienkāršas / vidējas / sarežģītas | `nS`, `nM`, `nL` | skaitļi |
| Integrāciju blīvums | `integ` | zems 0,9 / vidējs 1 / augsts 1,2 |
| Novecojušu tehnoloģiju īpatsvars | `leg` | nav 1 / daļa sistēmu 1,15 / būtisks 1,35 |
| Kritiskums | `krit` | standarta 1 / paaugstināts 1,25 |
| Izmaiņu intensitāte | `chgI` | zema 0,8 / vidēja 1 / augsta 1,3 |
| Lielie projekti gadā: mazi / vidēji / lieli | `pS`, `pM`, `pL` | skaitļi |
| Iepirkumi gadā: izstrādes / uzturēšanas, licenču | `iL`, `iS` | skaitļi |
| Izvēles komponentes | `sel[id]` | rūtiņas; obligātās vienmēr ieslēgtas |

### Četri virzītāji

```
sp (sarežģītības punkti) = (0,6·nS + 1,0·nM + 1,8·nL) · integ · leg · krit
cp (izmaiņu punkti)      = sp · chgI
pp (projektu punkti)     = 0,6·pS + 1,0·pM + 1,8·pL
ip (iepirkumu punkti)    = 1,0·iL + 0,3·iS
```

### Komponentes un lomas

Objekts `C` satur 32 komponentes četrās jomās (A lielie projekti → `pp`, B mazās izmaiņas → `cp`, C ekspluatācija → `sp`, D iepirkumi → `ip`). Katrai komponentei ir `m` (obligāta), `r` (PLE uz vienu punktu pa lomām) un dažām `fx` (fiksēta PLE daļa klientam).

```
slodze(komponente, loma) = coef · virzītājs + fx
PLE lomai = summa pa ieslēgtajām komponentēm
```

Lomu ir 17 (`R`). Koeficienti (`coef`, `fx`), minimālie sastāvi (`min`), rīku izvēle un rīku uzturēšanas PLE ir labojami cilnē "Resursi un rīki" un glabājas pārlūka `localStorage` (atslēga `tna-lomas-v2`) kopā ar vienīgo klienta profilu.

### Portfelis (cilne "Resursi un rīki")

```
nepieciešams(loma) = (PLE vienam klientam · N + rīku PLE, ja loma ir DevOps) / produktīvā laika daļa
plānā(loma)        = max(nepieciešams, minimālais sastāvs)
```

`N` ir klientu skaits (noklusējums 8), un pieņēmums ir, ka visi klienti ir vienādi ar plānotājā ievadīto. Produktīvā laika daļa ir 0,75. Minimālais sastāvs noklusējumā: SOC analītiķis 2, pārvaldnieks 1, pārējiem 0. Rīku PLE: "ievieš un uztur" = pilns, "pērk" = 20 %, "neizmanto" = 0.

### Atšķirības no uzdevuma apraksta

- Projektu skaits ir trīs lauki (mazi/vidēji/lieli), nevis viens. Daļskaitļiem jāstrādā visos trīs.
- Novecojuma līmeņi ir "nav / daļa sistēmu / būtisks". "Lielākoties novecojušas" atbilst "būtisks" (1,35).
- Atskaites piemērā nav nosaukts kritiskums. Pieņemts "standarta".
- "Resursu/konfigurācijas lapa" ir cilne "Resursi un rīki".
- Drošības slodze jau ir sešās komponentēs (sk. 5.4.).

## 3. Atskaites piemēri (pirms izmaiņām)

Rēķināts ar esošo `compute()` no `tna-concept` `main`. Abi scenāriji jāfiksē testos.

Kopīgi: `nS=3, nM=1, nL=1, integ=0,9, leg=1,35, krit=1, chgI=1`, visas komponentes ieslēgtas. Tātad `sp = cp = 5,589`.

- R1 (burtiski pēc uzdevuma): projekti 0, iepirkumi 0.
- R2 (visticamāk sapulcē redzētais): projektu un iepirkumu lauki noklusējumā, `pM=1, iL=1, iS=3`, tātad `pp=1`, `ip=1,9`.

| Loma | R1, PLE | R2, PLE |
|---|---:|---:|
| Projekta vadītājs | 0 | 0,4500 |
| Biznesa un sistēmu analītiķis | 0,3353 | 1,1533 |
| Risinājuma arhitekts | 0,0559 | 0,3079 |
| Drošības speciālists | 0,1956 | 0,3136 |
| Testētājs | 0,2794 | 0,5795 |
| DevOps un platformas inženieris | 0,2236 | 0,3736 |
| Pakalpojuma vadītājs | 0,1618 | 0,1618 |
| Izmaiņu un laidienu vadītājs | 0,1677 | 0,1677 |
| Sistēmu, datubāzu un tīkla administrators | 0,3912 | 0,3912 |
| Lietotnes administrators | 0,2794 | 0,3294 |
| NOC operators | 0,3353 | 0,3353 |
| Kiberdrošības pārvaldnieks | 0,1559 | 0,1559 |
| SOC analītiķis | 0,1677 | 0,1677 |
| Lietotāju atbalsta speciālists | 0,2794 | 0,2794 |
| Iepirkumu speciālists | 0 | 0,2280 |
| Jurists | 0 | 0,1140 |
| Līguma un piegādātāja vadītājs | 0,1118 | 0,2638 |
| **Kopā** | **3,1401** | **5,7721** |

Pa jomām R1: mazās izmaiņas 1,2296, ekspluatācija 1,9105. R2 papildus: lielie projekti 1,5300, iepirkumi 1,1020.

Sapulcē redzētie "ap 6 PLE" atbilst R2, nevis R1: projektu un iepirkumu lauki nebija nonullēti.

## 4. Arhitektūra

Viens HTML fails ar iebūvētu skriptu nav testējams. Minimāla pārbūve, nepievienojot ietvaru un servera pusi:

```
app/public/lomas/
  index.html      marķējums un CSS, <script type="module" src="ui.js">
  config.js       noklusējuma konfigurācija: lomas, komponentes, drošības noteikumi, teksti
  model.js        tīrs aprēķins bez DOM: computeClient(), computePortfolio(), cisoCount(), parseNum()
  store.js        localStorage, migrācija, JSON eksports un imports
  ui.js           attēlošana un notikumi
app/src/lomas/    vitest testi, kas importē ../../public/lomas/model.js
app/scripts/import-excel.mjs   vienreizējs imports (8. punkts)
```

`public/` failus Vite kopē nemainītus, tāpēc ES moduļi strādā bez būvēšanas, un esošais `npm test` tos atrod. Labās prakses cilnes (četras jomas) paliek, kā ir.

Pirmais ieviešanas solis ir tīra pārnešana bez loģikas izmaiņām ar testiem, kas dod 3. sadaļas skaitļus. Tikai pēc tam nāk funkcionālās izmaiņas.

### Datu modelis

```js
// localStorage atslēga 'tna-lomas-v3'; tas pats objekts ir eksporta/importa JSON
{
  schema: 3,
  config: {            // viss, kas labojams cilnē "Resursi un rīki"
    coef, fx, min, tools, tm, util,          // esošais
    devopsLevel: 0.25,                       // 5. punkts
    rolesOff: { noc: true },                 // 6. punkts
    minIfNeeded: { ... },                    // 6.1.
    ciso: { perManager: 5, ... },            // 5.3.
    sec: { ... },                            // 5.4. komponenšu koeficienti
    roleCost: { [loma]: { gross, taxPct, workplace, markupPct } },   // 5.7.
    unguaranteed: { [komponente]: true }, unguaranteedMarkupPct: 100,
    texts: { params: {...}, roles: {...} }   // 5.9.
  },
  clients: [{
    id, name, updatedAt,
    incomplete: ['secClasses', 'status', ...],     // kas nav aizpildīts
    notes: '',                                     // piem., "sarežģītība atvasināta no PAK"
    profile: { nS, nM, nL, integ, leg, krit, chgI, pS, pM, pL, iL, iS,
               status: null,                       // 'kiA' | 'kiBC' | 'butisks' | 'svarigs' | null
               secA: null, secB: null, secC: null, users: null },
    sel: { [komponente]: true }
  }],
  portfolio: { selected: [klientu id] }
}
```

Migrācija no `tna-lomas-v2`: konfigurācijas lauki pāriet uz `config`, esošais profils kļūst par pirmo klientu "Klients 1", `N` tiek atmests. Importā pārbauda `schema`, piedāvā "aizstāt visu" vai "pievienot klientus", un pirms aizstāšanas rāda, cik klientu tiks pārrakstīti.

Konfigurācija ir viena visiem klientiem. Klientam pieder tikai profils un komponenšu izvēle. Citādi kopskatā summētu rezultātus, kas rēķināti ar dažādiem koeficientiem.

## 5. Izmaiņas pa punktiem

### 5.1. Klienti un kopskats

- Jauna cilne "Klienti": saraksts ar nosaukumu, sistēmu skaitu, kopējo PLE, atzīmi "nepilnīgi aizpildīts"; darbības izveidot, dublēt, pārdēvēt, dzēst (ar apstiprinājumu), eksportēt, importēt.
- "Kapacitātes plānotājs" kļūst par izvēlētā klienta skatu. PLE pa lomām nenoapaļots, 3 zīmes aiz komata (šobrīd 2, tāpēc mazas vērtības izskatās vienādas).
- Jauna cilne "Kopskats": klientu izvēle ar rūtiņām (noklusējumā visi), divas tabulas.

Tabula "loma × klients": rindas ir lomas, kolonnas ir klienti, pēdējā kolonna ir summa. Tā parāda galveno argumentu: katrā šūnā 0,x, summā pilnas slodzes.

Štata tabula pa lomām, katra pakāpe atsevišķā kolonnā:

| Kolonna | Formula |
|---|---|
| 1. Klientu summa | Σ klientu PLE (pārvaldniekam pēc 5.3. noteikuma) |
| 2. Ar produktīvo laiku un rīkiem | (kolonna 1 + rīku PLE, ja DevOps) / `util` |
| 3. Noapaļots uz augšu | `ceil(kolonna 2)` |
| 4. Plānā | ja kolonna 2 > 0: `max(kolonna 3, minIfNeeded)`; citādi 0. Blakus iemesls, ja minimums pacēla skaitli |

Kopskats summē klientu rezultātus un nerēķina no saskaitītiem parametriem. Izņēmums ir pārvaldnieks (5.3.) un pārvaldības dokumentācijas biežums nav izņēmums: to rēķina katram klientam atsevišķi.

Esošā tabula "Cilvēkresursi pa lomām" ar `N` tiek aizstāta ar kopskatu. Rīku tabula un koeficienti paliek cilnē "Resursi un rīki".

### 5.2. Daļskaitļi

Aprēķins jau ir lineārs un nenoapaļo: `ip = 1·iL + 0,3·iS`, un `iS=0,3` dod tieši 30 % no `iS=1` (pārbaudīts: 0,0522 pret 0,1740 PLE). Problēma ir ievadē un attēlošanā:

- lauki ir `<input type="number" step="1">`: pārlūks 0,3 atzīmē kā nederīgu, un komatu pieņem tikai latviskā lokalizācijā, citādi lauks atgriež tukšu vērtību un `num()` to pārvērš par 0;
- rezultāts tiek rādīts ar 2 zīmēm, tāpēc izmaiņa 0,05 → 0,02 izskatās aizdomīgi.

Risinājums: skaitļu laukus pārveido par `type="text" inputmode="decimal"`, `parseNum()` pieņem komatu un punktu, nederīgu ievadi iezīmē un neaizstāj ar 0 klusējot. Attiecas uz visiem skaitļu laukiem, ieskaitot koeficientus.

Ievērībai: uzturēšanas iepirkuma svars virzītājā ir 0,3, tāpēc "0,3 uzturēšanas iepirkumi gadā" dod `ip = 0,09`. Tas ir pareizi, bet saskarnē jāparāda formula, lai nerastos jautājums.

### 5.3. Kiberdrošības pārvaldnieks

Esošā komponente C4 (`fx 0,10 + 0,01·sp`) tiek aizstāta ar noteikumu. Konfigurācija:

```js
ciso: {
  perManager: 5,
  statuses: {
    kiA:     { label: 'IKT kritiskā infrastruktūra, A kategorija', dedicated: true },
    kiBC:    { label: 'IKT kritiskā infrastruktūra, B vai C kategorija', exclusive: true },
    butisks: { label: 'Būtisko pakalpojumu sniedzējs' },
    svarigs: { label: 'Svarīgo pakalpojumu sniedzējs' }
  },
  ref: 'MK 397 17., 18. p.'
}
```

- `dedicated`: 1 pārvaldnieks tikai šai iestādei.
- `exclusive`: vienā grupā drīkst būt ne vairāk kā viena šāda iestāde.

Klienta skats: A kategorijai 1,0; pārējiem `1 / perManager` = 0,2.

Kopskats:

```
vadītāji = nA + max(nBC, ceil((nBC + nCiti) / perManager))
```

Tas ir, B/C iestādes katra aizņem savu grupu, un brīvās vietas (4 katrā) aizpilda pārējās. Pārbaudes vērtības: 1 iestāde → 1; 5 → 1; 6 → 2; 11 → 3; jaukts 1 A + 2 B/C + 3 citi → 1 + max(2, 1) = 3; 3 B/C + 2 citi → 3.

Šis skaitlis jau ir vesels cilvēku skaits, tāpēc to nedala ar produktīvā laika daļu. Statuss "nav norādīts" tiek rēķināts kā "būtisks" un klients atzīmēts kā nepilnīgs.

Pārvaldnieka kapacitāte un slodze. Dažas 5.4. komponentes piešķirtas pārvaldniekam (ārpakalpojumu izvērtēšana, daļa dokumentācijas). Tās nepieskaita pārvaldnieka PLE virsū noteikumam, bet rāda kā "pārvaldnieka noslodze": ja kopskatā Σ slodze / `util` pārsniedz noteikuma doto cilvēku skaitu, rāda brīdinājumu. Citādi pārvaldnieku skaits atkal augtu līdz ar apjomu, ko 3. punkts tieši grib novērst.

### 5.4. Drošības bloks

Jauni klienta lauki: sistēmu skaits pa drošības klasēm A/B/C (`secA, secB, secC`) un lietotāju skaits (`users`). Ja `secA + secB + secC ≠ nS + nM + nL` un kāds no tiem ir ievadīts, rāda brīdinājumu; aprēķinu tas neaptur.

Princips, lai varētu salīdzināt "pirms" un "pēc": esošie koeficienti netiek mainīti. Esošās drošības komponentes pārceļ uz jauno bloku ar tiem pašiem `sp` koeficientiem kā "pārnestais" loceklis, un jaunie virzītāji nāk klāt kā atsevišķi locekļi ar sākotnējiem koeficientiem. Ja jaunie lauki ir tukši, jaunie locekļi ir 0 un rezultāts sakrīt ar iepriekšējo visām lomām, izņemot pārvaldnieku. Kalibrējot TNA var pārnesto locekli samazināt vai nonullēt.

Katra rinda konfigurācijā:

```js
{ id: 'S3', n: 'Rezerves kopijas un atjaunošanas testi', role: 'adm', notRole: 'ciso',
  m: 0, ref: 'MK 397 74. p.; 20. p.', assumed: true,
  terms: [ { driver: 'sp', coef: 0.01, from: 'C9' },
           { driver: 'sysAll', coef: 0.003 },
           { driver: 'restoreTests', coef: 0.005 } ] }
```

Virzītāji: `inst` = 1 klientam; `secA`, `secB`, `secC`, `sysAll`; `users`; `proc = iL + iS`; `restoreTests = 2·secA + 1·secB`; `pentests = secA · 0,33`; `planFreq` un `selfFreq` pēc statusa. Biežumi (2, 1, 0,33, 1, 1/2, 1/3) ir konfigurācijā ar atsauci uz punktu.

| Id | Komponente | Loma | Pārnests no esošā | Jaunie locekļi (sākotnējs pieņēmums, jākalibrē) | Atsauce |
|---|---|---|---|---|---|
| S1 | Kiberdrošības pārvaldnieks | pārvaldnieks | C4 aizstāts ar noteikumu | sk. 5.3. | MK 397 17., 18. p.; NKDL 25. p. |
| S2 | Auditācijas pierakstu pārvaldība | SOC analītiķis, nedrīkst būt pārvaldnieks | nav | 0,020·A + 0,010·B + 0,005·C | MK 397 57. p.; 20. p. |
| S3 | Rezerves kopijas un atjaunošanas testi | administrators, nedrīkst būt pārvaldnieks | C9 `adm 0,01·sp` | 0,003·sistēmas + 0,005·(2·A + 1·B) | MK 397 74. p.; 20. p. |
| S4 | Pārvaldības dokumentācija un pašnovērtējums | drošības speciālists | nav | 0,03 + 0,04·plāna biežums + 0,03·pašnovērtējuma biežums | MK 397 28., 31., 40., 141.–142. p. |
| S5 | Incidentu vadība un ziņošana | SOC analītiķis | C5 `soc 0,03·sp` | 0,02 iestādei + 0,01·A | MK 397 47. p.; NKDL 34. p. |
| S6 | Ievainojamību pārvaldība un ielaušanās testi | drošības speciālists + ārējs pakalpojums | C6 `dro 0,015·sp`, C10 `dro 0,01·sp` | 0,03·(A · 0,33) | NKDL 40. p.; MK 397 131. p. |
| S7 | Apmācības un kiberhigiēna | drošības speciālists | nav | 0,01 iestādei + 0,0002·lietotāji | MK 397 76. p.; NKDL 25. p. |
| S8 | Piekļuves pārvaldība | administrators | nav | 0,0003·lietotāji | (atsauce jāprecizē) |
| S9 | Ārpakalpojumu drošības izvērtēšana | pārvaldnieks (noslodzē, sk. 5.3.) | nav | 0,01·(izstrādes + uzturēšanas iepirkumi) | MK 397 89., 92. p. |

Biežumi pēc statusa S4: kritiskā infrastruktūra un būtiskie ar A klases sistēmām 1 un 1; pārējie būtiskie 1/2 un 1/3; svarīgie 1/3 un 1/3.

Koeficientu pamatojums: 0,01 PLE ≈ 17 stundas gadā. Piemēram, atjaunošanas tests 0,005 ≈ 8,5 h; ielaušanās testa organizēšana 0,03 ≈ 50 h; lietotājs apmācībā 0,0002 ≈ 20 min gadā; piekļuves pārvaldība 0,0003 ≈ 30 min uz lietotāju gadā. Tie ir pieņēmumi bez mērījumu pamata, un saskarnē katrs jaunais koeficients ir ar birku "sākotnējs pieņēmums, jākalibrē".

Ko pārnes un kas mainās:

| Esošā komponente | Kas notiek |
|---|---|
| C4 Kiberdrošības pārvaldnieka pakalpojums (`ciso 0,10 + 0,01·sp`) | Aizstāta ar S1 noteikumu. R1: 0,156 → 0,200 |
| C5 SOC un žurnālu analīze (`soc 0,03·sp`) | Pārcelta uz S5 nemainīta |
| C6 Ievainojamību pārvaldība (`dro 0,015·sp`) | Pārcelta uz S6 nemainīta |
| C10 Ielaušanās testu organizēšana (`dro 0,01·sp`) | Pārcelta uz S6 nemainīta; ar ievadītu A klasi dubultojas ar jauno locekli, līdz kalibrē |
| C9 Nepārtrauktības plāni un atjaunošanas testi (`svc 0,01`, `adm 0,01`) | `adm` daļa pārcelta uz S3; `svc` daļa paliek C9 kā "Nepārtrauktības plāni" |
| A3, B2, D2 (drošības speciālists projektos, izmaiņās, iepirkumos) | Nemainās, paliek savās jomās |
| C3, C7 (NOC) | Sk. 5.6. |

Obligātuma pazīme (`m`) pārnestajām komponentēm paliek esošā. Jaunajām S2, S4, S5 un S7 priekšlikums ir obligātas (tās izriet no normatīvā akta), S3, S8, S9 izvēles. Ieslēgšanas opcija ir katrai.

Saskarnē drošības bloks ir atsevišķa grupa "Kiberdrošība" klienta komponenšu sarakstā un atsevišķa kolonna jomu kopsavilkumā, lai nesajauktu ar ekspluatāciju.

Esošais lauks "Kritiskums" (standarta/paaugstināts) un jaunās drošības klases daļēji pārklājas. "Kritiskums" paliek nemainīts, jo tas reizina visu `sp`; pārklāšanos atzīmē kalibrēšanai.

### 5.5. DevOps ieviešanas līmenis

Globāls iestatījums `devopsLevel` (0–100 %, noklusējums 25 %) cilnē "Resursi un rīki", kas reizina DevOps lomas slodzi no komponentēm (A4, A8, B3). Klienta skatā rāda abus skaitļus: pilno un ar līmeni.

Rīku uzturēšanas PLE, ko pieskaita DevOps lomai, šis reizinātājs neskar: rīkiem jau ir sava izvēle "ievieš / pērk / neizmanto", un divi regulatori vienam lielumam jauktu.

Novērojums pasūtītājam: ja automatizācijas nav, piegādes ar instalācijas pakotnēm kāds tomēr veic, visticamāk administrators. Ar 25 % modelis rāda 75 % mazāk darba, nevis to pašu darbu citā lomā. Sk. jautājumu J5.

Gadu skats (līmenis pa gadiem) ir iespējams turpinājums, bet šobrīd nevajadzīgs: pietiek ar vienu skaitli, ko maina, veidojot nākamā gada plānu.

### 5.6. NOC operators

Lomas līmeņa slēdzis `rolesOff.noc`, noklusējumā izslēgts, cilnē "Resursi un rīki". Izslēgtas lomas slodze netiek ieskaitīta summās; komponentēs C3 un C7 to rāda pelēku ar piezīmi "nodrošina ārpakalpojums". Loma un koeficienti paliek. Mehānisms ir vispārīgs (derīgs jebkurai lomai), bet saskarnē slēdzis ir tikai NOC.

C3 nosaukumā ir arī "incidentu vadība". Ar izslēgtu NOC to sedz S5.

### 5.7. Lomu cenas

Konfigurācija katrai lomai: bruto alga mēnesī, darba devēja nodokļi %, darba vietas izmaksas mēnesī, uzcenojums %. Visi lauki sākumā tukši.

```
slodzes cena mēnesī(loma) = (bruto · (1 + nodokļi) + darba vieta) · (1 + uzcenojums)
komponentes izmaksas      = PLE · slodzes cena · (1 + negarantētās slodzes uzcenojums, ja pazīme ieslēgta)
```

Pazīme "slodze nav garantēta" ir katrai komponentei konfigurācijā, uzcenojums viens kopīgs, noklusējums 100 %.

Rezultāts:

- klienta skatā izmaksas mēnesī un gadā pa lomām no nenoapaļota PLE;
- kopskatā divas summas: aprēķinātās izmaksas (Σ klientu) un štata izmaksas (kolonna "Plānā" × slodzes cena). Starpība ir noapaļošanas un minimālā sastāva cena, ko vajag parādīt atsevišķi.

Kamēr kādai lomai ar PLE > 0 cena nav ievadīta, kopsummu nerāda; pie lomas rāda "cena nav ievadīta" un tikai PLE.

Cenošanas rīkā (`app/src/model/defaults.ts`) lomām jau ir gada izmaksas, bet tās ir citas lomas un cits griezums. Tās automātiski nepārņem (sk. J7).

### 5.8. Imports no Excel

Vienreizējs Node skripts `app/scripts/import-excel.mjs`, kas no Excel izveido eksporta formāta JSON; to ielādē ar importa pogu. Tā pārlūkā nav vajadzīga Excel bibliotēka, un Excel fails un no tā iegūtais JSON nenonāk repozitorijā (tie satur sistēmu platformu versijas).

Excel struktūra: lapa "IS katalogs" (viena rinda uz sistēmu; iestāde, saīsinājums, sistēma, tips, PAK8 kategorija, serveru skaits, produkts vai izstrādāts, platforma, testa vide, kolonna par iestādes IT), lapa "PAK8 katalogs" (kategoriju definīcijas), lapa "Iestādes" (lietotāju un darbstaciju skaits).

| Excel | Kalkulators | Piezīme |
|---|---|---|
| Iestāde, saīsinājums | klienta nosaukums | sasaiste starp lapām pēc saīsinājuma |
| Rindu skaits iestādei | sistēmu skaits | |
| PAK + serveru skaits | `nS / nM / nL` | sk. zemāk |
| "Iestādes" → lietotāju skaits | `users` | |
| Pārējais | nav | `integ, leg, krit, chgI`, projekti, iepirkumi, drošības klases un statuss paliek tukši |

Sarežģītība: PAK8.7 un 8.8 → vienkārša; PAK8.6 un 8.4 → vidēja; PAK8.5, 8.3 un 8.2 → sarežģīta; ja serveru skaits ≥ 8, viena pakāpe augstāk. Kartējums un slieksnis ir skripta sākumā kā konstantes. Ja serveru skaits nav skaitlis, lieto tikai PAK un to pieraksta klienta piezīmēs.

Visi importētie klienti ir "nepilnīgi aizpildīti" ar piezīmi "sarežģītība atvasināta no PAK, jāpārbauda". Tukšajiem izvēles laukiem aprēķinā lieto neitrālo vērtību 1, bet saskarnē tie ir iezīmēti kā neievadīti.

Novecojumu no platformas teksta automātiski nenosaka: apraksti ir brīvā tekstā un nepilnīgi.

Novērojumi par datiem (bez iestāžu nosaukumiem):

- slieksnis "≥ 8 serveri" maina tikai vienu sistēmu no 60, jo lielās sistēmas PAK jau ierindo augstākajā grupā;
- 11 sistēmām serveru skaits nav zināms;
- divas kataloga rindas nav iestāžu sistēmas, bet koplietošanas resursi bez PAK;
- divas iestādes ir lapā "Iestādes", bet tām nav nevienas sistēmas katalogā, tajā skaitā lielākā pēc lietotāju skaita;
- viena iestāde ir katalogā, bet lapā "Iestādes" nav rindas ar tādu pašu saīsinājumu (nosaukums atšķiras);
- atskaites piemēra iestādei kartējums dod citu sadalījumu nekā sapulcē ievadītais (4/0/1 pret 3/1/1).

### 5.9. Skaidrojumi

`config.texts.params[parametrs][līmenis]` un `config.texts.roles[loma]`; labojami cilnē "Resursi un rīki" izvēršamā sadaļā. Rāda zem izvēles lauka (izvēlētā līmeņa teksts) un kā paskaidrojumu pie lomas rezultātu tabulā.

Sākotnējie teksti:

| Parametrs | Līmenis | Teksts |
|---|---|---|
| Integrāciju blīvums | zems | Sistēmas lielākoties darbojas atsevišķi; līdz 2 saskarnēm ar citām sistēmām |
| | vidējs | Vairākas saskarnes ar resora vai valsts koplietošanas sistēmām; 3–5 uz sistēmu |
| | augsts | Sistēma ir datu avots vai mezgls citām; vairāk nekā 5 saskarnes vai reāllaika datu apmaiņa |
| Novecojušas tehnoloģijas | nav | Visas platformas ir ražotāja atbalstā |
| | daļa sistēmu | Līdz trešdaļai sistēmu ir uz platformām bez ražotāja atbalsta |
| | būtisks | Vairāk nekā trešdaļa sistēmu vai galvenā sistēma ir uz platformām bez ražotāja atbalsta |
| Kritiskums | standarta | Pārtraukums darba dienas ietvaros ir pieļaujams |
| | paaugstināts | Ir sistēmas, kuru dīkstāve aptur iestādes pamatfunkciju vai pakalpojumu sabiedrībai |
| Izmaiņu intensitāte | zema | Piegāde retāk nekā reizi ceturksnī |
| | vidēja | Apmēram viena piegāde mēnesī |
| | augsta | Piegādes biežāk nekā reizi mēnesī vai vairākām sistēmām paralēli |

Lomu apraksti: pa vienam teikumam katrai no 17 lomām, sākumam ņemot esošos tekstus no jomu cilnēm (`S[].roles`). Testētājam: "Regresijas testēšana pirms laidiena un testu automatizācija. Lietotāju akcepttestēšana paliek iestādē."

## 6. Papildu prasības no pasūtītāja atbildēm

### 6.1. Minimālais sastāvs pēc lomas

Tā kā cilvēku var pieņemt tikai pilnā slodzē, kopskatā vienmēr rāda gan nenoapaļoto, gan uz augšu noapaļoto vērtību. Turklāt dažām lomām viens cilvēks nav pietiekami aizvietojamības un pienākumu nodalīšanas dēļ.

Esošais `min` (piemēro vienmēr, arī ja slodze ir 0) tiek aizstāts ar `minIfNeeded`: minimālais cilvēku skaits, ja loma portfelī vispār ir vajadzīga, ar iemeslu.

| Loma | Priekšlikums | Iemesls |
|---|---:|---|
| SOC analītiķis | 2 | nepārtrauktība, esošais noklusējums |
| Sistēmu, datubāzu un tīkla administrators | 2 | aizvietojamība; pienākumu nodalīšana |
| DevOps un platformas inženieris | 2 | vienīgais ceļš uz produkciju |
| Lietotāju atbalsta speciālists | 2 | aizvietojamība |
| NOC operators (ja ieslēgts) | 2 | maiņas |
| Kiberdrošības pārvaldnieks | pēc noteikuma | aizvietotājs ir atvērts jautājums (J4) |
| Iepirkumu speciālists, jurists, pārējās | 1 | darbs var pagaidīt |

Skaitļi ir priekšlikums; pasūtītājam jāapstiprina, kurām lomām vajag 2.

### 6.2. Pienākumu nodalīšana

MK 397 20. p.: pārvaldnieks nedrīkst atbildēt par pierakstiem un rezerves kopijām. Modelī tas ir `notRole: 'ciso'` komponentēm S2 un S3; koeficientu redaktors neļauj tām piešķirt pārvaldnieka lomu.

## 7. Testi

Vitest, `app/src/lomas/model.test.ts`:

1. Regresija: R1 un R2 pa lomām pret 3. sadaļas tabulu (precizitāte 1e-4) pēc pārnešanas, pirms funkcionālajām izmaiņām.
2. Pēc izmaiņām ar tukšiem drošības laukiem, `devopsLevel = 1`, NOC ieslēgtu: visas lomas, izņemot pārvaldnieku, sakrīt ar R1 un R2. Pārvaldnieks 0,2.
3. Daļskaitļi: `iS=0,3` dod 0,3 × `iS=1`; tas pats `iL`, `pS`, `pM`, `pL`; `parseNum('0,3') === parseNum('0.3') === 0.3`; nederīga ievade nav 0.
4. Pārvaldnieki: 1, 5, 6, 11 iestādes → 1, 1, 2, 3; jauktie gadījumi no 5.3.
5. Kopskats: katrai lomai (izņemot pārvaldnieku) kolonna 1 = Σ klientu rezultāti; noapaļošana; `minIfNeeded` nepiemēro, ja slodze ir 0.
6. DevOps līmenis: 0,25 dod 25 % DevOps slodzes un nemaina citas lomas un rīku PLE.
7. NOC izslēgts: NOC = 0, pārējās lomas nemainās.
8. Drošības klašu summas brīdinājums.
9. Cenas: tukša cena → nav summas; formula ar un bez negarantētās slodzes uzcenojuma.
10. Migrācija v2 → v3 un eksports → imports dod identisku stāvokli.

Pārlūkā (Playwright, `playwright-core` jau ir atkarībās): izveidot divus klientus, pārlādēt, atvērt kopskatu, eksportēt, notīrīt, importēt.

## 8. Ieviešanas secība

1. Sadalīt failu moduļos bez loģikas izmaiņām; regresijas testi R1 un R2.
2. Datu modelis v3, klientu saraksts, eksports un imports, migrācija.
3. Ievades lauku parsēšana un attēlošanas precizitāte (5.2.).
4. Kopskats ar trim pakāpēm un `minIfNeeded`.
5. Pārvaldnieka noteikums, drošības bloks, NOC slēdzis, DevOps līmenis.
6. Cenas.
7. Skaidrojumu teksti.
8. Excel importa skripts.
9. Pārbaude pārlūkā un atskaite.

## 9. Atvērtie jautājumi pasūtītājam

- J1. Pārvaldnieka noslodze: vai S4 un S9 slodzi rēķināt kā pārvaldnieka kapacitātes izlietojumu (priekšlikums), vai pieskaitīt virsū noteikuma skaitlim?
- J2. S2 un S3 lomas: vai pierakstus uzticēt SOC analītiķim un rezerves kopijas administratoram (priekšlikums, bez jaunām lomām), vai ieviest jaunu lomu?
- J3. Iestāžu statuss un sistēmu drošības klases: Excel to nav. Vai ir saraksts, vai TNA to ievadīs ar roku?
- J4. Minimālais sastāvs: kurām lomām vajag 2 (6.1. tabula)? Vai pārvaldniekam vajag aizvietotāju?
- J5. DevOps līmenis zem 100 %: vai neautomatizētās piegādes darbs pāriet uz administratoru, vai vienkārši netiek rēķināts?
- J6. Excel: ko darīt ar iestādēm bez sistēmām katalogā, koplietošanas resursu rindām un pašu TNA kā klientu? Ko nozīmē kolonna "Īss info par iestādes IT" ar skaitļiem 0–6?
- J7. Cenas: vai kopskatā klientam rēķina aprēķinātās izmaksas vai proporcionālu daļu no štata izmaksām (ar noapaļošanu un minimālo sastāvu)?
- J8. Dati: pietiek ar `localStorage` un JSON failu apmaiņu, vai klientu komplektu vajag publicēt koplietošanai tāpat kā cenošanas rīka pieņēmumus (Netlify Blobs jau ir)?
- J9. Serveru slieksnis importā: ar ≥ 8 tas maina vienu sistēmu. Atstāt, pazemināt vai atmest?
