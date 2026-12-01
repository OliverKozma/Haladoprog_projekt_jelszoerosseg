# AI eszközök használatának dokumentációja (AI Usage Log)

A projekt fejlesztése során generatív mesterséges intelligencia (Google Gemini) támogatását vettem igénybe ötletelésre, algoritmusok tervezésére, hibakeresésre és dokumentálásra.

## Felhasználási területek és iterációk

### 1. Architektúra és kiberbiztonsági algoritmusok tervezése
- **Cél:** Az egyszerű karakterhossz-ellenőrzés kiváltása korszerűbb biztonsági vizsgálatokkal.
- **AI hozzájárulás:** Javaslatok a Shannon-entrópia számítására, a Have I Been Pwned API *k-Anonymity* modelljének (SHA-1 prefix alapú lekérdezés) integrálására, valamint a SecLists Top 10 000 adatbázis automatikus letöltésére és offline tartalékkezelésére.

### 2. Leetspeak normalizálás és Levenshtein-távolság finomhangolása
- **Cél:** Az olyan álcázott jelszavak felismerése, ahol a felhasználó számokat vagy speciális karaktereket tesz a szótári szó elé/mögé, illetve betűket helyettesít (pl. `P@ssw0rd123!`, `J3lsz0_2026`).
- **Feltárt és javított hibák:**
  - *Sorrendi hiba javítása:* Az első verzióban a karaktercsere (`.translate()`) előbb futott le, mint a szélső számok levágása (`.strip()`), így az `1` és `0` számjegyek betűvé alakultak a levágás előtt. Az AI segítségével megfordítottuk a műveleti sorrendet (előbb toldaléklevágás, utána karakterhelyettesítés).
  - *Büntetőpontok logikája:* A Levenshtein-távolság büntetőpontját külön változóba (`buntetes`) szerveztük ki, hogy a karakterisztikai pontok összegzése után vonódjon le a végső értékelés előtt.

### 3. Hibakeresés (Debugging)
- **`TypeError: cannot unpack non-iterable NoneType object`:** A `jelszo_ellenorzes` függvény módosításakor kimaradt a `return ertekeles, visszajelzes` visszatérési utasítás; az AI segített azonosítani a hiányzó sort a traceback alapján.
- **Adatbázis URL-ek ellenőrzése:** Tartalék forrás-URL-ek beépítése a SecLists repóhoz, hogy elérhetetlenség esetén se álljon le a program.

### 4. Dokumentáció strukturálása
- Segítség a `README.md` és `AI_USAGE.md` fájl szerkezetének kialakításában.

## Saját ellenőrzés és felelősségvállalás
- Minden AI által javasolt kódrészletet saját magam futtattam, értelmeztem és teszteltem Google Colab környezetben különböző bemeneti mintákkal (gyenge, álcázott, hasonló és erős jelszavakkal).
