# porównywarek ubezpieczeń w Polsce — viewer

Statyczna web-aplikacja (styl Mobbin) do podglądu screenshotów flow OC:

- **Rankomat**, **Kiosk Polis**, **Insurify**, **NerdWallet**, **Lemonade**, **Mubi**, **GoCompare**, **The Zebra**, **Beesafe**, **Link4**, **Policygenius**, **Marshmallow**, **Getsafe**, **Feather**, **Compare the Market**, **Confused.com**, **Root Insurance**, **Progressive**, **Hedvig**, **Trasti**, **Warta**, **Ominimo**, **Pevno**, **Redclick**, **Klik.cz**, **Rixo.cz**, **Lovys**, **Pillow.cz**, **Jerry**, **Hugo**, **Cleverea**, **CHECK24**, **Poliseo**, **ManyPets**, **Dalma**, **Hippo**, **Laka**, **Allianz Direct**, **InShared**, **CUK Ubezpieczenia**, **Punkta**, **Wygodnie.pl**, **UNIQA**, **Kin**, **ERGO NEXT Insurance**
- przy nazwie strony flaga kraju rynku (🇵🇱 Polska, 🇺🇸 USA, 🇬🇧 UK, 🇩🇪 Niemcy, 🇸🇪 Szwecja, 🇨🇿 Czechy, 🇫🇷 Francja) — na kartach, w nagłówku flow, w chipach i w panelu bocznym
- osobno **Desktop** i **Mobile**; w trybie Mobile nie ma stron bez ekranów mobile (i odwrotnie) — liczone z `images.json`
- we flow: poprzedni / następny ekran (przyciski ‹ ›, strzałki ← →, swipe) z licznikiem „N / total”; klik w ekran otwiera powiększony podgląd (Esc zamyka)
- tagi w panelu bocznym (nie na obrazkach)
- wyszukiwanie po tagach — ten sam tag we wszystkich trzech aplikacjach naraz

## Uruchomienie

```bash
cd /workspace/porownywarki-viewer
python3 -m http.server 8765
```

Otwórz: http://localhost:8765/

## Pliki

| Plik | Opis |
|------|------|
| `index.html` | UI |
| `styles.css` | Mobbin-inspired (biały canvas, ink #141414, accent #0065ff) |
| `app.js` | flow browse + tag search / compare |
| `images.json` | metadane (site, device, step, tag, tags, path, description) |
| `images/{site}/{device}/*.webp` | screenshoty |

## Tagi

Wymyślone / znormalizowane: `start` (home), `pojazd`, `kierowca`, `dane`, `ładowanie`, `oferty`, `checkout`. Literał „ranking ofert” nie jest używany.

## Nowa strona — checklista

1. Screenshoty → `images/{site}/{desktop,mobile}/NN-slug.webp` + wpisy w `images.json`.
2. Etykieta w `SITE_LABELS` (`app.js`).
3. **Kraj w `SITE_COUNTRIES` (`app.js`, zaraz pod `SITE_LABELS`)** — kod rynku przechwyconego flow (`PL`, `US`, `GB`, `DE`, `SE`, `CZ`, `FR`, `ES`). Nowy kraj → dopisz go też w `COUNTRIES` (flaga + nazwa po polsku). Bez wpisu strona nie ma flagi.
4. Dopisz stronę do listy na górze tego README.

Obecne przypisanie: PL — Rankomat, Kiosk Polis, Mubi, Beesafe, Link4, Trasti, Warta, Ominimo, Pevno, Redclick, Balcia (ukryta), Poliseo · US — Insurify, The Zebra, NerdWallet, Lemonade, Policygenius, Root Insurance, Progressive, Jerry, Hugo · GB — GoCompare, Marshmallow, Compare the Market, Confused.com · DE — Getsafe, Feather, CHECK24 · SE — Hedvig · CZ — Klik.cz, Rixo.cz, Pillow.cz · FR — Lovys · ES — Cleverea.

**Uwaga (flow częściowe):** **Trasti** — ścieżka kończy się na blokadzie CEPiK („nie możemy przedstawić Ci oferty”), bez ekranu ofert. **Warta** — AC niedostępne online; oferta OC 2 291 zł / 12 mies.; ścieżka kończy się na „Dane do polisy” przy obowiązkowym pełnym VIN. **Ominimo** — VIN obowiązkowy; po kroku właściciela/kierowcy brak oferty online („nie jesteśmy w stanie wygenerować oferty online”), ścieżka kończy się na tej blokadzie. **Redclick** — konwersacyjny flow OC/AC; po kroku kontaktowym błąd bazy danych („Ups… bazy dane nie odpowiadają”), bez ceny — ścieżka częściowa. **Jerry** — US car insurance (jerry.ai); ścieżka częściowa kończy się na weryfikacji SMS (4-cyfrowy kod) — do kontynuacji potrzebny realny numer US. **Cleverea** — hiszpański broker/porównywarka OC/AC; ścieżka częściowa kończy się na liście ofert (Axa od 588,55 €/rok), bez wyboru oferty i zakupu. **Balcia** — OC; wyszukiwanie pojazdu po numerze w CEPiK/UFG zwracało błędy, więc pojazd wybrany ręcznie; po danych osobowych modal „BSY-1857 – Wystąpił błąd w kalkulacji”, bez ceny — ścieżka częściowa. *(Obecnie ukryta — patrz „Ukryte strony”.)* **CHECK24** — Kfz-Versicherung (DE); ścieżka częściowa kończy się na Cloudflare Turnstile („Bestätigen Sie, dass Sie ein Mensch sind”) przed „Ergebnis anzeigen”, bez taryf. Strefa klienta „Mein Konto” jest osobnym flowem **Konto** (`images/check24/konto/`: logowanie, przegląd konta, dane osobowe, Versicherungscenter, Merkzettel, ustawienia logowania i bezpieczeństwa, powiadomienia, metody płatności, a na mobile także menu profilu; desktop 8 kroków, mobile 10); dane osobowe na zrzutach zostały zamaskowane.


**Ukryte strony:** `HIDDEN_SITES` w `app.js` odfiltrowuje wpisy z `images.json` przy ładowaniu (galeria, tagi, wyszukiwarka, flow). Obecnie ukryta: **Balcia** (`balcia`) — za mało ekranów, do uzupełnienia. Pliki `images/balcia/` i wpisy w `images.json` zostają; aby przywrócić, usuń `"balcia"` z `HIDDEN_SITES` i dopisz ją z powrotem do listy stron na górze README.

Flagi rysuje dołączony font `fonts/TwemojiCountryFlags.woff2` (z [country-flag-emoji-polyfill](https://github.com/talkjs/country-flag-emoji-polyfill), grafiki Twemoji © Twitter/X, CC-BY 4.0), bo np. Windows nie ma flag w systemowych emoji. Gdy flagi i tak się nie wyrenderują, zamiast nich pokazuje się mały badge z kodem kraju (`PL`, `US`…).

## Kilka flowów na stronę (np. Kalkulator + Konto)

Strona może mieć kilka flowów. Wpis w `images.json` bez pola `flow` należy do flow
domyślnego (`main`, etykieta „Kalkulator”). Dodatkowy flow:

1. Zrzuty do `images/<site>/<flow>/<device>/NN-slug.webp`, np.
   `images/gocompare/konto/desktop/01-login.webp` (flow domyślny zostaje w `images/<site>/<device>/`).
2. Wpisy w `images.json` z polem `"flow"`. Numeracja `step` od 1 osobno w każdym flow i urządzeniu:
   ```json
   {
     "site": "gocompare",
     "flow": "konto",
     "device": "desktop",
     "step": 1,
     "tag": "login",
     "tags": ["login", "konto"],
     "path": "images/gocompare/konto/desktop/01-login.webp",
     "description": "Logowanie do konta…",
     "width": 1920,
     "height": 1200
   }
   ```
3. Etykieta w `FLOW_LABELS` w `app.js` (np. `konto: "Konto"`); kolejność zakładek w `FLOW_ORDER`.

Gdy strona ma ponad 1 flow, widok strony pokazuje przełącznik flowów z liczbą kroków,
a karta w siatce plakietkę „N flowy”. Wyszukiwarka obejmuje nazwy flowów.
Deep link: `#<site>`, `#<site>/<krok>`, `#<site>/<flow>/<krok>` (np. `#gocompare/konto/3`).

### Go.Compare — Konto

`gocompare` ma dwa flowy: Kalkulator (wycena auta) i Konto (konto klienta: logowanie
kodem jednorazowym z maila — bez hasła, panel z poprzednimi wycenami, dane osobowe,
bezpieczeństwo, preferencje komunikacji, nagrody; na mobile także menu i zapisane wyceny).
Desktop 8 kroków, mobile 11 — `images/gocompare/konto/{desktop,mobile}/`.

### Feather — Konto

`feather` ma dwa flowy: Kalkulator i Konto (konto klienta: rejestracja, panel konta, polisy,
dane osobowe, preferencje komunikacji z włączonymi zgodami marketingowymi, płatności, szkody,
pomoc, dokumenty; na mobile także menu). Desktop 9 kroków, mobile 11 — `images/feather/konto/{desktop,mobile}/`.

### Getsafe — Konto

Konto Getsafe działa tylko w aplikacji: na desktopie modal „Login via Getsafe app” z kodem QR, na mobile menu z „Login” prowadzącym do aplikacji. Brak logowania/rejestracji w przeglądarce. Desktop 1 krok, mobile 1 — `images/getsafe/konto/{desktop,mobile}/`.

### Jerry — Konto

Logowanie do Jerry tylko numerem telefonu (kod SMS); rejestracja kończy się na potwierdzeniu numeru — wymagany numer z USA. Desktop 2 kroki, mobile 2 — `images/jerry/konto/{desktop,mobile}/`.

### Marshmallow — Konto

Konto na account.marshmallow.com: (desktop) bramka „Get the app”, logowanie e-mailem bez hasła (magic link), „Check your inbox” — link nie dociera, bo konto mają tylko posiadacze polisy; nowe konto tylko przez wycenę (numer rejestracyjny UK). Desktop 4 kroki, mobile 3 — `images/marshmallow/konto/{desktop,mobile}/`.

### Pevno — Konto

Konto Pevno prowadzi do portalu UNIQA „Moje ubezpieczenia”; rejestracja przez mObywatel (QR) lub kodem jednorazowym tylko dla klientów z polisą (PESEL + nr polisy lub rejestracyjny). Desktop 2 kroki, mobile 2 — `images/pevno/konto/{desktop,mobile}/`.

### Kiosk Polis — Konto

Konto w portalu KioskPolis24 (portal-polisy.pl): tylko logowanie e-mail + hasło, brak rejestracji — konto powstaje po zakupie polisy. Desktop 1 krok, mobile 1 — `images/kioskpolis/konto/{desktop,mobile}/`.

## Format obrazów

Zrzuty trzymamy jako WebP (quality 82, wymiary bez zmian) — PNG z przechwytywania konwertuj przed commitem, np. `cwebp -q 82 in.png -o out.webp`.

### Lemonade — Konto

Logowanie e-mailem z 6-cyfrowym kodem od Mayi (bot AI), panel „Welcome back”, wyceny w chat.lemonade.com, ustawienia tylko imię i e-mail (bez zgód marketingowych), FAQ; na mobile także menu. Desktop 7 kroków, mobile 8 — `images/lemonade/konto/{desktop,mobile}/`.

### Cleverea — Konto

Logowanie i rejestracja „Crea tu cuenta”; rejestracja wymaga telefonu, DNI/NIE, daty urodzenia i adresu, więc flow kończy się na formularzu. Desktop 3 kroki, mobile 3 — `images/cleverea/konto/{desktop,mobile}/`.

### Compare the Market — Konto

Rejestracja e-mailem + hasło, weryfikacja jednorazowym kodem z maila; panel konta, My details, puste poprzednie wyceny, publiczna strona Meerkat Rewards, preferencje marketingowe (Email/Phone/Text/Post zaznaczone), ustawienia. Desktop 9 kroków, mobile 10 (menu tylko na mobile) — `images/comparethemarket/konto/{desktop,mobile}/`.

### Hedvig — Konto (częściowy)

Logowanie ukryte — brak linku w nagłówku i menu mobilnym; strona /se/member/login tylko przez BankID (QR na desktopie, na mobile wygasła sesja). Reszta konta w aplikacji. Desktop 2 kroki, mobile 3 — `images/hedvig/konto/{desktop,mobile}/`.

### Hugo — Konto (częściowy)

Logowanie na app.withhugo.com: e-mail + hasło, telefon (kod SMS), Google lub Apple; e-mail miał już konto, więc flow pokazuje prośbę o hasło i ekran „I need help logging in”. Na mobile także menu strony. Desktop 7 kroków (także reset hasła → kod logowania mailem), mobile 5 — `images/hugo/konto/{desktop,mobile}/`.

### LINK4 — Konto (częściowy)

LINK4 nie ma konta klienta; jedyne logowanie to status szkody (/iss/logowanie) — telefon + PESEL. Menu mobilne bez pozycji konta. Desktop 1 krok, mobile 2 — `images/link4/konto/{desktop,mobile}/`.

### Lovys — Konto (częściowy)

Logowanie na go.lovys.com/fr/login: tylko „Se connecter”, „Mot de passe oublié” i „S’assurer” — brak rejestracji, konto powstaje po zakupie polisy. Menu mobilne bez linku do konta. Desktop 1 krok, mobile 2 — `images/lovys/konto/{desktop,mobile}/`.

### Mubi — Konto

Rejestracja e-mailem + hasło (lub Google/Facebook), bez zgód; aktywacja linkiem z maila. Profil z zapisanymi kalkulacjami, edycja danych, „Zmień zgody” = „Brak zgód” (brak checkboxów marketingowych), zmiana hasła; na mobile menu. Desktop 9 kroków, mobile 8 — `images/mubi/konto/{desktop,mobile}/`.

### NerdWallet — Konto (częściowy)

Po rejestracji (bez zgód marketingowych) obowiązkowy drugi składnik — Google Authenticator lub SMS, bez pominięcia; flow kończy się na tym ekranie. Desktop 2 kroki, mobile 3 (z menu) — `images/nerdwallet/konto/{desktop,mobile}/`.

### Ominimo — Konto

Rejestracja bez zgód marketingowych; logowanie bez hasła linkiem z maila. Strona konta pokazuje tylko staż konta, edycja (surowy formularz) — e-mail, hasło, język; portal wita „Cześć undefined!” (błąd). Desktop 6 kroków, mobile 5 — `images/ominimo/konto/{desktop,mobile}/`.

### Pillow — Konto (częściowy)

portal.pillow.cz: logowanie (hasło lub klucz dostępu), rejestracja „Kolemjdoucí” → formularz → imię i telefon (koniec flow), odzyskiwanie hasła i loginu; na mobile /login przekierowuje na /leave („przestarzała przeglądarka”). Desktop 6 kroków, mobile 7 — `images/pillow/konto/{desktop,mobile}/`.

### Policygenius — Konto

Logowanie bez hasła (Google lub kod z maila); panel z postępem wniosku, konto tylko z imieniem, e-mailem i telefonem — preferencje komunikacji zmienia się mailem do team@policygenius.com. Na mobile menu publiczne i menu konta. Desktop 5 kroków, mobile 5 — `images/policygenius/konto/{desktop,mobile}/`.

### Progressive — Konto (częściowy)

Logowanie User ID + hasło; założenie konta wymaga numeru polisy, nazwiska, daty urodzenia i ZIP — tylko dla posiadaczy polis, więc flow kończy się na weryfikacji. Na mobile także menu. Desktop 2 kroki, mobile 3 — `images/progressive/konto/{desktop,mobile}/`.

### Rankomat — Konto

Brak linku logowania w nagłówku — wejście tylko przez /konto. Rejestracja e-mail + hasło z jedną opcjonalną zgodą na informacje handlowe (domyślnie odznaczona; zaznaczyliśmy ją), aktywacja linkiem z maila, panel z kalkulacjami, ustawienia z opcjonalnym 2FA SMS; na mobile menu strony i menu konta. Desktop 7 kroków, mobile 9 — `images/rankomat/konto/{desktop,mobile}/`.

### Redclick — Konto (częściowy)

Logowanie na login.redclick.pl nazwą użytkownika nadaną przy zakupie polisy — brak rejestracji; odzyskanie danych wymaga PESEL/REGON (tylko posiadacze polis). Na mobile menu z „ZALOGUJ SIĘ”. Desktop 2 kroki, mobile 3 — `images/redclick/konto/{desktop,mobile}/`.

### Rixo.cz — Konto

Logowanie e-mail + hasło lub Facebook/Google/Apple, rejestracja (e-mail, hasło, telefon), panel z kalkulacjami i umowami, dane osobowe (testowe), zmiana hasła; na mobile menu przed i po zalogowaniu. Brak ekranu zgód marketingowych w koncie. Desktop 5 kroków, mobile 7 — `images/rixo/konto/{desktop,mobile}/`.

### Root — Konto (częściowy)

Logowanie e-mail + hasło na joinroot.com; po zalogowaniu wymuszony krok „Protect your account with your phone number” (kod SMS) — nagrywanie zakończyło się tutaj. Rejestracja tylko przez wycenę. Desktop 3 kroki, mobile 2 — `images/root/konto/{desktop,mobile}/`.

### The Zebra — Konto

Logowanie bez hasła (6-cyfrowy kod z maila) lub Google/Apple; panel z monitoringiem cen, profil, wszystkie 6 zgód marketingowych zaznaczone i zapisane, zapisane wyceny; na mobile menu. Desktop 6 kroków, mobile 7 — `images/thezebra/konto/{desktop,mobile}/`.

### Warta — Konto (częściowy)

Moja Warta: logowanie tylko PESEL + numer telefonu (kod SMS), bez rejestracji e-mailem — nagrywanie zatrzymało się na bramce. Desktop 1 krok, mobile 1 — `images/warta/konto/{desktop,mobile}/`.

### Beesafe — Konto (częściowy)

Logowanie numerem telefonu + 6-cyfrowy kod SMS; bez polisy kod nie przychodzi, więc nagrywanie zatrzymało się na kroku kodu. Desktop 2 kroki, mobile 2 — `images/beesafe/konto/{desktop,mobile}/`.

### Poliseo

Poliseo (https://poliseo.pl/) — polska porównywarka (PL). Kalkulator OC/AC: numer rejestracyjny i dane startowe, ręczny wybór pojazdu (brak wyniku po numerze; Toyota Corolla 1.6 2018), szczegóły pojazdu, krok „Właściciel” (zgody marketingowe), obowiązkowy numer telefonu przed ofertami, lista 17 ofert (od 6 239 zł) i szczegóły oferty TUZ. Desktop 10 kroków, mobile 10 — `images/poliseo/{desktop,mobile}/`.

### ManyPets

ManyPets (https://manypets.com/uk/) — brytyjski insurtech ubezpieczeń dla zwierząt (UK). Pełny flow wyceny i checkoutu dla psa (Labrador, 3 lata): dane zwierzaka i właściciela, 3 plany lifetime (Essential / Standard / Complete Care) z tabelą porównawczą, konfiguracja udziału własnego (excess i co-payment), dodatki opcjonalne (24/7 vet advice, 20% MoneyBack), modal upsellu, podsumowanie planu, oświadczenia i założenia polisowe, formularz checkoutu oraz ekran płatności Direct Debit (GoCardless). Desktop 26 kroków, mobile 21 — `images/manypets/{desktop,mobile}/`.

### Dalma

Dalma (https://www.dalma.co/en-de) — ubezpieczenie dla zwierząt na rynek niemiecki (DE, interfejs EN). Pełny flow wyceny i checkoutu dla psa (Labrador Retriever, ur. maj 2023): wybór typu polisy (Health vs Liability), dane zwierzaka, ekran „tribe” (zniżka 15% na kolejne zwierzęta), 4 pakiety (Surgery / Comfort / Premium / Ultimate) z wyborem poziomu zwrotu (80%), dodatek OC psa, historia medyczna, data startu, formularz danych właściciela, koszyk z kodem promocyjnym i zgodami IPID oraz ekran płatności kartą lub SEPA Debit (Stripe). Desktop 21 kroków, mobile 20 — `images/dalma/{desktop,mobile}/`.

### Hippo

Hippo (https://www.hippo.com/) — amerykański insurtech ubezpieczeń domu (US). Kalkulator wyceny nieruchomości z prefillem danych z baz publicznych: adres, poziom ochrony, typ nieruchomości i lokatorzy, start polisy, preferencja pakietu auto, dane właściciela, 3-krokowy podgląd parametrów domu (ogólne, ściany/fundamenty, dach z ikonami) oraz lista ofert partnerskich (Progressive, Homeowners of America, Annex Risk, Liberty Mutual, Farmers) z bramką „Request call” / przekierowaniem zamiast bezpośredniego checkoutu online. Desktop 12 kroków, mobile 12 — `images/hippo/{desktop,mobile}/`.

### Laka

Laka (https://laka.co/gb) — brytyjski insurtech ubezpieczeń rowerowych (UK) działający w modelu collective cover (zmienna składka miesięczna z górnym limitem). Pełny flow wyceny i checkoutu dla roweru szosowego (Canyon Endurace, £1,500): wybór typu i wartości roweru, zniżka 50% na kolejne rowery, kod pocztowy, porównanie planów Core (ok. £8.63/mies.) i Complete (ok. £15.33/mies., max £16.48/mies.), dodatki Race & Travel Bundle oraz Injury Cover, zasady przechowywania i zapięcia Sold Secure Gold, 4 oświadczenia polisowe, podsumowanie z formularzem danych i tworzeniem konta oraz ekran płatności kartą (Stripe). Desktop 24 kroki, mobile 26 — `images/laka/{desktop,mobile}/`.

### Allianz Direct

Allianz Direct (https://www.allianzdirect.de/) — niemiecki direct ubezpieczeń komunikacyjnych (DE). Pełny flow kalkulatora Kfz-Versicherung i checkoutu dla VW Golf VIII 1.5 TSI: wybór pojazdu (HSN/TSN lub marka/model), dane kierowcy i klasa SF, użytkowanie i finansowanie, konfiguracja oferty (Haftpflicht / Teilkasko Direct i Direct Plus), pełny checkout (e-mail, dane osobowe, adres, telefon, VIN/FIN, dotychczasowy ubezpieczyciel, tablice i przebieg), podsumowanie oraz wybór płatności (SEPA Lastschrift z IBAN, PayPal, karta, Apple Pay, Google Pay). Desktop 20 kroków, mobile 22 — `images/allianzdirect/{desktop,mobile}/`.

### InShared

InShared (https://www.inshared.nl/) — holenderski direct self-service (NL). Kalkulator Autoverzekering dla VW Golfa 1.0 TSI (2021): wybór auta ręcznie lub po numerze rejestracyjnym (kenteken), dane kierowcy, porównanie 4 pakietów (WA, Beperkt Casco, Beperkt Casco EXTRA, Allrisk), konfiguracja udziału własnego (Eigen risico) i dodatków (Inzittenden, Pechhulp, pomoc prawna, NNW) oraz pierwszy krok checkoutu („Aanvragen”), gdzie flow zatrzymuje się na obowiązkowej bramce holenderskiego kodu RDW Meldcode. Desktop 10 kroków, mobile 11 — `images/inshared/{desktop,mobile}/`.

### CUK Ubezpieczenia

CUK Ubezpieczenia (https://cuk.pl/) — polska multiagencja i porównywarka OC/AC (PL). Kalkulator OC/AC: szybki start lub ręczny formularz pojazdu (VW Golf VIII 1.5 TSI 2021), szczegóły użytkowania i numer telefonu (krok 2) oraz dane właściciela (krok 3), gdzie flow zatrzymuje się na obowiązkowej bramce numeru PESEL wymaganej do weryfikacji zniżek w bazie UFG przed pokazaniem ofert. Desktop 8 kroków, mobile 8 — `images/cuk/{desktop,mobile}/`.

### Punkta

Punkta (https://punkta.pl/) — polska porównywarka OC/AC należąca do Grupy CUK (PL). Kalkulator OC/AC (ten sam silnik co CUK): szybki start lub ręczny formularz pojazdu (VW Golf VIII 1.5 TSI 2021), zakres i informacje o ubezpieczeniu (krok 2) oraz dane właściciela (krok 3), gdzie flow zatrzymuje się na obowiązkowej bramce numeru PESEL wymaganej do weryfikacji zniżek w UFG przed odblokowaniem ofert. Desktop 7 kroków, mobile 7 — `images/punkta/{desktop,mobile}/`.

### Wygodnie.pl

Wygodnie.pl (https://wygodnie.pl/) — polska porównywarka ubezpieczeń (PL). Kalkulator OC+AC: strona główna i produktowa OC, szybkie rozpoznanie pojazdu po numerze rejestracyjnym (DW12345 → Volvo V90 D5 AWD 2016 ze słownika Info-Ekspert), informacje o użytkowaniu pojazdu oraz sekcja „Główny właściciel pojazdu”, gdzie flow zatrzymuje się na obowiązkowej bramce numeru PESEL wymaganej do weryfikacji UFG. Desktop 6 kroków, mobile 6 — `images/wygodnie/{desktop,mobile}/`.

### UNIQA

UNIQA (https://www.uniqa.pl/ubezpieczenie-oc-ac/) — direct dużego TU w Polsce (PL). Kalkulator OC i AC: strona produktowa (-15% online), ekran startowy (numer rejestracyjny i data urodzenia), wybór parametrów pojazdu w formie chipów (VW Golf VIII 2021 150 KM) oraz sekcja „Dane właściciela”, gdzie flow zatrzymuje się na obowiązkowej bramce numeru PESEL („Sprawdź w UFG”). Desktop 5 kroków, mobile 5 — `images/uniqa/{desktop,mobile}/`.

### Kin

Kin (https://www.kin.com/) — amerykański insurtech ubezpieczeń domu (US). Pełny flow wyceny i checkoutu dla nieruchomości w Austin, TX: wpisanie adresu, dane właściciela, typ polisy i nieruchomości, wizualny wybór materiału elewacji, porównanie 3 wariantów (Kin Basics $3,457 / Kin Plus $6,312 / Kin Premium $8,059), konfiguracja udziałów własnych i dodatków, kredyt hipoteczny, pytania underwritingowe, płatność kartą z wyborem harmonogramu (1/2/4 raty) oraz ekran e-podpisu („Purchase your policy”). Desktop 21 kroków, mobile 21 — `images/kin/{desktop,mobile}/`.

### ERGO NEXT Insurance

ERGO NEXT Insurance (https://www.nextinsurance.com/) — amerykański insurtech B2B dla małych firm (US). Pełny flow wyceny i checkoutu dla studia graficznego (Doe Design Studio, Austin, TX): wybór branży i zawodu, dane firmy i właściciela, przychód i historia szkodowości, upsell Workers' Comp oraz dodatki (EPLI, Cyber, HNOA), 3-wariantowy konfigurator oferty (Basic / Premier / Deluxe) z podglądem certyfikatu COI oraz ekran „Review & Purchase” z płatnością kartą lub kontem bankowym. Desktop 25 kroków, mobile 21 — `images/nextinsurance/{desktop,mobile}/`.
