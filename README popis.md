# Popisna lista Šank

Aplikacija za popis stanja u magacinu **MSANK (Šank)**: konobari unose izbrojene količine, a aplikacija računa višak i manjak i priprema ispis.

## Što radi

- **Popis:** unos količina po artiklu, grupirano kao na ispisanoj popisnoj listi.
- **Obračun:** razlika između količine i stanja, vrijednost razlike u KM i ukupni višak i manjak.
- **Cijene:** polje za cijenu uz svaki artikl. Izmjena vrijedi tek nakon potvrde.
- **Brojčanici:** za artikle koji se broje brojčanikom razlika je novo stanje minus početno stanje, samo cijeli brojevi.
- **Ispis:** pregled obračuna za A4, s mogućnošću prikaza samo artikala s razlikom.
- **PDF:** spremanje obračuna kao PDF na A4.
- **Skeniranje:** fotografija ispisane popisne liste, očitana stanja se provjere pa primijene.

## Kako se koristi

1. Otvorite karticu **Popis** i upišite količine.
2. U kartici **Obračun** pregledajte razlike i po potrebi promijenite cijene.
3. Za ispis koristite karticu **Ispis**, a za datoteku karticu **PDF**.
4. Za novi popis otvorite karticu **Skeniraj**, slikajte novu popisnu listu i potvrdite očitana stanja.

## Podaci

Upisane količine, cijene i primijenjena stanja spremaju se samo u pregledniku uređaja na kojem ste ih upisali. Ne dijele se među uređajima.

## Datoteke

| Datoteka | Opis |
| --- | --- |
| `index.html` | Cijela aplikacija u jednoj datoteci |
| `docs/social-preview.png` | Naslovna slika repozitorija (1280 × 640) |

## Napomena

Skeniranje i spremanje PDF-a rade samo kad se aplikacija otvori unutar Claudea. Na GitHub Pages ili u običnom pregledniku te dvije kartice nisu dostupne, a ostalo radi.


Aplikacija sadrži šifre artikala, stanja i cijene. Ako repozitorij nije namijenjen javnosti, postavite ga kao **privatan**.
