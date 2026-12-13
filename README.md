# Calculator Juridic MD · versiunea 2.0

Aplicație pentru calculul dobânzii de întârziere, al penalității, al taxei de stat și de timbru, al termenelor și al prescripției (Republica Moldova). Rulează integral în browser. Dosarele rămân pe dispozitiv.

## Cum o folosiți

- **Pe calculator, fără instalare:** deschideți `Calculator_Juridic_MD.html` prin dublu clic (Chrome, Edge sau Firefox).
- **Online și pe telefon:** deschideți adresa GitHub Pages a aplicației. Pe Android, în Chrome, alegeți ⋮ → *Instalați aplicația*. Pe iPhone, în Safari, alegeți Partajați → *Adăugați pe ecranul principal*. După prima deschidere aplicația funcționează și fără internet.

## Publicarea pe GitHub Pages

1. Încărcați în depozit toate fișierele din acest folder: `index.html`, `sw.js`, `manifest.webmanifest`, iconițele și `.nojekyll`.
2. Mergeți la Settings → Pages → *Deploy from a branch* și alegeți `main` și `/ (root)`.
3. După 1–2 minute aplicația devine disponibilă la `https://<utilizator>.github.io/<depozit>/`.

**Actualizare:** înlocuiți `index.html` și `sw.js`. La următoarea deschidere aplicația afișează mesajul „Aplicația a fost actualizată” și butonul *Reîncarcă*.

## Ce s-a schimbat față de 1.0

- Sumele se pot introduce în orice formă uzuală: `10 000,50`, `10.000,50`, `10000,50`, `10000.50`.
- Moneda se alege dintr-o listă reală, cu toate valutele BNM.
- Meniul este simplificat: șase calculatoare principale, iar restul sunt grupate în „Alte calcule”, „Recuperare” și „Date și setări”. Pe telefon există o bară de jos și un meniu lateral.
- Temă luminoasă, întunecată sau automată (butonul din dreapta sus).
- Formularele pornesc goale, iar lucrul neterminat se restaurează automat la redeschidere.
- Ratele, cursurile și legislația din versiunile noi nu mai sunt ignorate după un import manual. Datele introduse manual se păstrează.
- Salvarea automată scrie doar dosarul (~3 KB în loc de ~195 KB la fiecare tastă).
- Ferestrele blocante au fost înlocuite cu notificări discrete.
- Secțiunile pliabile rămân deschise când modificați o opțiune.
- La taxa de stat, cursul manual apare doar pentru valută. Scutirile și actele instanței sunt grupate într-o secțiune pliabilă.
- Dobânda și penalitatea se rotunjesc la ban pe fiecare interval. Plățile se impută asupra sumelor rotunjite, iar totalul este exact suma rândurilor din tabel. Formulele afișează soldul în lei și bani (ex. `96 070,14 × 12.6% × 28 / 365`).
- Fișierul este mai mic (650 KB în loc de 850 KB).

Formulele de calcul nu au fost modificate. Singura diferență față de 1.0 este rotunjirea la ban pe interval, care poate schimba totalul cu câțiva bani.
