# Zadatak 4

## Pavle Vlajkovic
**Indeks**: 1071/2024

**Urađeno za ovaj zadatak:**
Radio sam class dijagram koji pokriva celu strukturu podataka - entiteti kao User, Tour, Booking, TouristAgency, TourGuide i relacije između njih. Dijagram ima atribute, metode i cardinalnosti. Posle toga sam napravio četiri sequence dijagrama: Booking (kako se pravi rezervacija), Discovery (pretraga tura), Pre-Tour (komunikacija pre polaska), i Post-Tour (feedback i ocenjivanje). Takođe sam dodao dva DFD dijagrama koja pokazuju kako podaci teku kroz sistem. Sve sam commitovao 25. i 26. decembra.

**Planirano za naredni zadatak:**
Arhitektura sistema - C4 dijagrami.

---

## Uros Dimitrijevic
**Indeks**: 1142/2024

**Urađeno za ovaj zadatak:**
Fokus ovog zadatka bio je na BPMN (Business Process Model and Notation) dijagramima koji detaljno modeluju ključne poslovne procese. Prvi BPMN dijagram pokriva kompletan proces registracije korisnika - od inicijalnog otvaranja registracione forme, kroz validaciju unetih podataka (provera formata email adrese, snage lozinke, jedinstvености username-a), kreiranje korisničkog naloga u bazi podataka, pa sve do slanja konfirmacionog emaila. Drugi dijagram modeluje Tour Discovery proces, odnosno kako korisnici pretražuju i otkrivaju ture na platformi - filtriranje po različitim kriterijumima (težina, trajanje, lokacija), pretraga po ključnim rečima, dobijanje personalizovanih preporuka zasnovanih na prethodnim aktivnostima, kao i čuvanje tura u listu favorita. Treći i najkompleksniji dijagram predstavlja proces kreiranja ture od strane turističkog operatera - unos osnovnih informacija o turi, definisanje detaljnog itinerera po danima, upload fotografija, određivanje cene i dostupnih termina, submitovanje za odobrenje, proces review-a od strane administratora, i finalno publikovanje ture na platformi. Svi dijagrami modeluju ne samo osnovne tokove već i alternativne scenarije i edge case-ove (npr. šta se dešava ako validacija ne prođe, ako nema dostupnih termina, itd). Dodatno je kreiran VPP backup fajl za čuvanje verzija dijagrama.

**Planirano za naredni zadatak:**
C4 model arhitekture - Context, Container, Component i Code dijagrami.
