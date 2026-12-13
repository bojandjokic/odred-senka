# Odred Senka

Fiktivna taktička kampanja u Beogradu i okolini od 1941. do 1945. Datumi i događaji služe priči igre.

Igra, ilustracije i Three.js 0.160.0 ugrađeni su u `index.html`. Internet nije potreban.

## Uvod i jezici

Na uvodnom ekranu izaberi srpski ili engleski jezik i potvrdi izbor. Kada fitilj dogori, izaberi jednu od jedanaest misija.

## Pokretanje

Preuzmi ZIP repozitorijuma, raspakuj ga i otvori `index.html` u pregledaču sa podrškom za WebGL. Za lokalni server možeš koristiti i sledeću komandu.

```bash
python3 -m http.server 8000
# zatim otvori http://localhost:8000
```

Misija se bira na početnom dosijeu ili preko adrese:

- `index.html#trening`: trening „Šumski put”
- `index.html#kalemegdan`: Operacija Kalemegdan
- `index.html#skladiste`: Pljačka skladišta
- `index.html#stanica`: Diverzija na stanici
- `index.html#atentat`: Atentat
- `index.html#most` — Most pod konvojem
- `index.html#banjica` — Izlaz sa Banjice
- `index.html#dunav` — Preko Dunava
- `index.html#kosmaj` — Kolona na Kosmaju
- `index.html#kasarna` — Lažni nalozi
- `index.html#vodovod` — Voda za Beograd
- dodatak `-en` ili `-sr` bira jezik, na primer `index.html#trening-en`

## Misije

| Datum | Misija |
|---|---|
|08.05.1941.|Trening · Šumski put|
|17.09.1941.|Operacija Kalemegdan|
|12.12.1941.|Pljačka skladišta|
|23.04.1942.|Diverzija na stanici|
|11.11.1942.|Atentat|
|18.12.1942.|Most pod konvojem|
|19.06.1943.|Izlaz sa Banjice · oslobodi šestoro logoraša|
|21.10.1943.|Preko Dunava|
|14.08.1944.|Kolona na Kosmaju · zaustavi pukovnika|
|02.10.1944.|Lažni nalozi|
|09.03.1945.|Voda za Beograd · vrati tri pumpe u rad za četiri minuta|

U poslednjih šest misije vrati sve članove odreda do južnog izlaza po završetku zadatka.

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
