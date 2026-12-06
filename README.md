# Odred Senka

2.5D taktička stealth igra u stilu klasičnih igara sa odredom specijalaca, napravljena u Three.js. Radnja je smeštena u okupirani Beograd 1941.

Cela igra je jedan fajl, `index.html`, bez build koraka. Three.js se učitava sa CDN-a (jsDelivr, verzija 0.160.0).

## Uvod i jezici

Igra počinje ekranom učitavanja (fitilj koji gori ka dinamitu), a zatim prikazuje naslovnu stranu u stilu novina iz 1941, sa polutonskom fotografijom i izborom misije. Igra je dostupna na srpskom i engleskom; jezik se bira na naslovnoj strani ili adresom (`#kalemegdan-en`, `#trening-sr`).

## Pokretanje

Zbog ES modula igru je najbolje servirati preko lokalnog servera:

```bash
python3 -m http.server 8000
# zatim otvori http://localhost:8000
```

Misija se bira na početnom dosijeu ili preko adrese:

- `index.html#trening`: trening „Šumski put”
- `index.html#kalemegdan`: Operacija Kalemegdan
- dodatak `-en` ili `-sr` bira jezik, na primer `index.html#trening-en`

## Misije

**Trening: Šumski put** (šuma ispod Avale, avgust 1941.)
Oborite drvo dinamitom kad kurirski automobil priđe, snajperom skinite vozača, izvucite ga iz auta i odvezite auto ka Beogradu.

**Operacija Kalemegdan** (okupirani Beograd, septembar 1941.)
Uništite okupatorsku radio-stanicu u Gornjem gradu i izvucite se automobilom sa Terazija. Na mapi su Kalemegdan sa bedemima, Sahat kulom i kapijom, Knez Mihailova, Kralja Petra sa tramvajem, Dorćol, Dunavski kej i hotel Moskva.

## Odred

| Lik | Uloga | Sposobnosti |
|---|---|---|
| Vuk | komandos | nož (F), nošenje tela (B), kamen (G) |
| Mina | diverzantkinja | punjenje (X), detonacija (Z) |
| Soko | snajperista i radista | snajperski hitac (R), lažni radio-nalog (Y) |
| Lisac | izviđač i vozač | dvogled (O), ulazak u auto (U, trening) |

## Kontrole

| Taster | Akcija |
|---|---|
| Levi klik | izbor lika / izvršenje akcije |
| Desni klik | kretanje (dupli klik ili Shift = trčanje) |
| 1–4 | izbor lika |
| W A S D, srednji taster | pomeranje kamere |
| Q / E | okretanje kamere za 90° |
| Točkić | zum |
| C | čučanj |
| T | plan: sinhronizovane komande |
| Enter | izvrši plan (svi udaraju istovremeno) |
| Backspace | obriši plan izabranog lika |
| J | savet (tri po misiji) |
| Space | pauza |
| V | vidna polja |
| H | kontrole |

## Mehanike

- **Vidna polja:** u bližoj, tamnijoj zoni stražar vidi svakoga. U daljoj zoni vidi samo one koji stoje, a u žbunju se ne vidi čučeći lik.
- **Stražari:** prvo posumnjaju, zatim proveravaju, pa dižu uzbunu i pucaju. Pronađeno telo odmah diže uzbunu.
- **Buka:** kamen, trčanje, pucanj i eksplozija privlače stražare.
- **Reflektor** sa kule pretražuje prilaze tvrđavi.
- **Sinhronizovane komande:** svakom liku zadaš po jednu naredbu, likovi zauzmu položaje i udare u istoj sekundi.

## Tehnologija

- Three.js 0.160 (EffectComposer, UnrealBloomPass, RoundedBoxGeometry)
- Toon senčenje sa konturama, proceduralni modeli i teksture (bez spoljnih asseta)
- A* pronalaženje puta, raycast vidna polja, zvuk sintetizovan kroz Web Audio
