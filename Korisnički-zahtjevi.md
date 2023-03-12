## 2. zadatak  - korisnički zahtjevi


| 2.  | Općeniti opis |  |
| :---: | :---: | ------------- |
| 2.1  | Perspektiva proizvoda | Sustav vezan za kolegij Programskog inženjerstva potpuno je neovisan i samostalan i ne predstavlja dio većeg sustava. Sustav koristi tablični kalkulator i DBMS za upisivanje podataka. Radi na sustavu windows.|
| 2.2  | Funkcije proizvoda  | Softversko rješenje nudi mogućnost upisivanje studenata u kolegij, vođenje evidencije bodovanja studenata po modelu praćenja, promjenjivi model praćenja, te automatizirani sustav predloženih ocjena i zadovoljenih uvjeta po broju bodova. |
| 2.3  | Karakteristike korisnika  | Najviše korišten sustav bit će od strane profesora. Profesor će i sam morati biti upisan kao nositelj ili asistent na predmetu, te će tako dobiti dozvole upravljanja drugim značajkama, poput upisivanja studenta i samog ocjenjivanja. Dekan i Prodekan za nastavu imat će potpunu kontrolu nad cijelim sustavom, dok će za djelatnike referade biti pristup ograničen na samo one dijelove koji su im potrebni za upis i pomoć studentu.  |
| 2.4  | Ograničenja  | Svi osobni podaci studenata u sustavu moraju biti zaštićeni. Može se uvesti elektronski pristanak GDPR-a za svakog studenta. Sustav mora biti izgrađen prema pravilniku fakulteta, koji se mora poštivati kod upisa studenta, raznim uplatama u sustavu i slično. Sustav za plaćanje mora biti brz i ono najbitnije siguran, kako bi se npr. podaci o kartici čuvali kao strogo povjerljivi. |
| 2.5  | Pretpostavke i ovisnost  | Kako sustav ovisi o samom sustavu windows, pretpostavljamo da promjena ili ažuriranje sustava neće dodati neke neželjene posljedice samom softverskom rješenju. Zakonske regulative kao i pravilnik fakulteta podložni su promjenama, te bi sustav trebao biti širokog aspekta za bitne promjene i obuhvaćati više promjena od jednom. |
| 2.6  | Ostalo  | Kao dodatna značajka sustava potrebno bi bilo dodati prijavu u sustav putem korisničkom imena i lozinke. Sve stvari u sustavu trebaju biti lako dostupne, grafički jednostavno prikazane za što brži rad i upravljanje sustavom.  |

| 3.  | Funkcionalni zahtjevi  |
| :---: | ------------- |
| Identifikator  | 1 |
| Zahtjev | Prijava različitih grupa korisnika u sustav pomoću korisničkog imena i lozinke, i sustav će primijeniti određenu vrstu pravila i ograničenja za tog korisnika.|
| Obrazloženje  | Jedinstvena prijava različitih korisnika u sustav sa različitim ovlastima. |
| Prioritet  | 1 |
| Izvor/Porijeklo  | Korisnički zahtjevi - Model praćenja APP.pdf |
 
| Identifikator  | 2 |
| :---: | :---  |
| Zahtjev | Upisivanje studenata u različite kolegije, zadovoljavajući pritom uvjete upisa, mogućost upisivanja jednog ili više studenata od jednom. |
| Obrazloženje  | Vršenje upisa u kolegij putem jednostavne forme gdje sustav određuje studente, a profesor ih odabire za svoj kolegij. |
| Prioritet  | 2 |
| Izvor/Porijeklo  | Korisnički zahtjevi - Model praćenja APP.pdf |

| Identifikator  | 3 |
| :---: | :---  |
| Zahtjev | Bodovanje studenta prema složenom modelu praćenja. |
| Obrazloženje  | Unos bodova svakom studentu po aktivnostima temeljenim na modelu praćenja.|
| Prioritet  | 3 |
| Izvor/Porijeklo  | Korisnički zahtjevi - Model praćenja APP.pdf |

| Identifikator  | 4 |
| :---: | :---  |
| Zahtjev | Mijenjanje modela praćenja. |
| Obrazloženje  | Mogućnost promjene modela praćenja, aktivnosti, bodovanja za ocjenu i uvjete za ostvarivanje potpisa. |
| Prioritet  | 2 |
| Izvor/Porijeklo  | Korisnički zahtjevi - Model praćenja APP.pdf |

| Identifikator  | 5 |
| :---: | :---  |
| Zahtjev | Sustav predlaže ocjenu na temelju bodova ili unosi zabranu potpisa zbog neostvarenja uvjeta. |
| Obrazloženje  | Sustav za svakog studenta unaprijed odredi zadovoljene uvjete, te profesor može prema tome zaključiti ocjenu ili unijeti zabranu potpisa na kolegiju. |
| Prioritet  | 4 |
| Izvor/Porijeklo  | Korisnički zahtjevi - Model praćenja APP.pdf |


| 3.1  | Dinamika realizacije zahtjeva  | Upute |
| :---: | :---: | ------------- |
|  |  | Svi navedeni korisnički zahtjevi ostvarit će se već u prvoj inicijalnoj verziji softvera. Kasnije kako će dolaziti nadogradnja poboljšavat će se novi korisnički zahtjevi i problemi uočeni u testiranju inicijalne verzije softvera. U novijim verzijama softvera postoji mogućnost dodavanja novih značajka sustava kao i novih korisnika koji će se njime služiti. Predviđeni je rad i na grafičkom izgledu kako bi u novim nadogradnjama što više približili i omogućili brži rad korisnicima. |
