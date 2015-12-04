<h2>Sadržaj</h2>
<ol>
<li>Uvod</li>
<li>Opis aplikacije</li>
<ol>
<li>Funkcionalnost aplikacije</li>
<li>Uloge u aplikaciji</li>
<li>Zahtjevi</li>
</ol>
<li>Dijagrami i ostali dokumenti</li>
<ol>
<li>ERA model</li>
<li>Dijagram aktivnosti</li>
<li>Use case dijagram</li>
<li>Dijagram klasa</li>
</ol>
</ol>

<h2>1. Uvod</h2>
Motivacija za izradu aplikacije je digitalizacija i olakšavanje administracije ocjena učenika u osnovnim školama. Trenutno je izdana Web aplikacija od strane CARNet-a, koji je potpuno ovisan o Web-u, što znači da bez Internetske konekcije korisnik nema pristup aplikaciji. Zbog prevelike ovisnosti aplikacije o Internetu, pojavila se potreba za korištenjem aplikacije i bez internetske veze. Ovdje sam došao na ideju izrade desktop aplikacije kojom bi profesori imali automatiziran pristup podacima o učenicima i ocjenama.

Aplikacija se može izvoditi na svim računalima koje imaju instaliran .NET Framework verziju 4.4. ili višu. Aplikacija troši vrlo malo računalnih resursa te se relativno brzo i izvodi. Također, nakon testiranja, potvrđena je prisustnost vrlo malo grešaka u aplikaciji, te bi korištenje same aplikacije moralo biti poprilično jednostavno.

<h2>2. Opis aplikacije</h2>
<h3>2.1. Funkcionalnost aplikacije</h3>
Aplikacija je temeljena na bazi podataka, čiji se ERA model nalazi u nastavku dokumentacije.
Smisao aplikacije je administracija ocjena učenika iz pojedinih predmeta, u različitim školama.

Svaka škola ima svojeg administratora koji kreira korisnike(učitelji učenike) i razrede.
Svaki učitelj ima jedan razred kojem je razrednik, te kojem predaje sve predmete, stoga ima mogućnost dojeljivati ocjene iz svih predmeta učenicima razreda kome je taj učitelj razrednik.
Svaki učenik ima kreiran svoj korisnički račun te ima mogućnost uvida svojih ocjena u svakom trenutku.

<h3>2.2. Uloge u aplikaciji</h3>
Aplikacija ima nekoliko uloga:
<ul>
    <li>Administrator</li>
    <li>Učitelj</li>
    <li>Učenik</li>
</ul>
Administrator je odgovoran za kreiranje korisnika - učenici i profesori, te za kreiranje razreda, dodjeljivanje razrednika razredu i za svrstavanje učenika u razrede.

Uloga učitelja je odgovorna za dodjeljivanje ocjena učenicima iz pojedinih predmeta. Budući da je aplikacija namijenjena za osnivne škole, od 1. do 4. razreda, svaki razred u svakoj školi ima unaprijed predodređene predmete (Hrvatski jezik, Matematika, Priroda i društvo, ...).

Uloga učenika omogućuje isključivo pregled učenikovih ocjena iz svih predmeta koje učenik sluša. Jedino učitelj ima CRUD pravo nad ocjenama.

<h3>2.3. Zahtjevi aplikacije</h3>

Aplikacija radi na svim Windows operacijskim sustavima, gdje je instaliran .NET Framework 4.4 ili više.
Također, zahtjev aplikacije je prethodno instaliran PostgreSQL server, gdje će biti smještena baza aplikacije.

<h2>3. Dijagrami i ostali dokumenti</h2>
<h3>3.1. ERA dijagram</h3>
![ERA](https://github.com/idurlen92/E_Grader/blob/master/Slike/EGrader_ERA.jpeg?raw=true)
<br/><br/>

Čitanje ERA modela počinje s korisnicima. Postoji 3 tipa korisnika u aplikaciji:
<ul>
<li>Administrator</li>
<li>Učitelj</li>
<li>Učenik</li>
</ul>

Svaka škola ima svog administratora, te svaki učitelj radi u točno jednoj školi.
Svaka škola ima više razreda, a svaki učenik pripada točno jednom razredu (i točno jednoj školi).

Svaka škola ima iste predmete, te se svi predmeti predaju u svakoj školi.
Predmeti imaju svoje jedinstvene rubrike - jedna rubrika pripada jednom predmetu, te svaki predmet ima jednu ili više rubrika.

Što se tiče ocjena, jedan učenik u jednom danu iz jednog predmeta može dobiti jednu ocjenu.
U aplikaciji je ograničeno čak da ocjena iz pojedine rubrike pojedinog predmeta može biti unesena samo jednom u istom mjesecu.

<h3>3.2. Dijagrami aktivnosti</h3>
![Kifla](https://github.com/idurlen92/E_Grader/blob/master/Resursi/Login.jpg?raw=true)
<br/>
![Ae](https://github.com/idurlen92/E_Grader/blob/master/Resursi/Kreiranje%20ucenika.jpg?raw=true)
<br/>
![aefea](https://raw.githubusercontent.com/idurlen92/E_Grader/master/Resursi/Pregled%20ocjena.jpg)

<h3>3.3. Use Case dijagrami </h3>
![EGa](https://github.com/idurlen92/E_Grader/blob/master/Resursi/juskejs.jpg?raw=true)

<br/><h3>3.4. Dijagram klasa </h3>
![](https://github.com/idurlen92/E_Grader/blob/master/Resursi/klas.jpg?raw=true)

<br/><h3/>3.5. XML</h3>
se nalazi na [linku](https://github.com/idurlen92/E_Grader/blob/master/Resursi/EGrader.XML)
<<<<<<< HEAD

=======
>>>>>>> 3426828cf839d02f83745db3f6e891a6c84a1f6a
