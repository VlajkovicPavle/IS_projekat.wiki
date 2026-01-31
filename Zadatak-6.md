# Zadatak 6

## Pavle Vlajkovic
**Indeks**: 1071/2024

**Urađeno za ovaj zadatak:**
Napravio sam mockup-ove za sedam ekrana. Landing stranica ima hero sekciju i featured ture. Login i Registration su minimalistički dizajnirani. Profil prikazuje korisničke info, istoriju bookinga i omiljene ture. Tours List ima kartice, filtere i search. Tour Details pokazuje sliku, opis, itinerar, cenu i dugme za rezervaciju. Create Tour forma je za operatere da dodaju nove ture. Sve je dizajnirano po UI/UX principima, slike su oko 2.3MB ukupno, commitovao sam 18. januara.

**Planirano za naredni zadatak:**
Funkcionalan prototip i demo video.

---

## Uros Dimitrijevic
**Indeks**: 1142/2024

**Urađeno za ovaj zadatak:**
Izrađena je kompletna arhitekturna dokumentacija korišćenjem C4 modela koji pruža prikaz sistema na četiri nivoa apstrakcije. Context dijagram pozicionira naš sistem u širem ekosistemu i pokazuje kako External Tour Sistem interaguje sa spoljašnjim akterima (korisnici, turističke agencije, vodiči, eksterni payment gateway). Container dijagram detaljnije prikazuje glavne aplikacije i servise unutar sistema - frontend SPA aplikacija (React), backend API server (Node.js/Express), baza podataka (PostgreSQL), authentication service, file storage za slike tura. Component dijagram pokazuje internu organizaciju svakog containera - na primer, kako je backend organizovan u različite module (user management, tour management, booking service, notification service). Code dijagram ilustruje ključne klase, interfejse i njihove relacije. Arhitekturna dokumentacija sadrži oko 564 linije strukturiranog markdown/koda sa detaljnim opisima svake komponente, obrazloženjima za odabir određenih tehnologija, dijagramima komunikacije između komponenti, kao i deployment strategijom. Dokumentacija je commitovana 16. januara.

**Planirano za naredni zadatak:**
Implementacija funkcionalnog prototipa i video demonstracija rada sistema.
