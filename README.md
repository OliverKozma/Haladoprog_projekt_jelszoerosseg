# Jelszóerősség-vizsgáló és adatszivárgás-elemző program

Interaktív Python (Jupyter/Google Colab) alapú kiberbiztonsági alkalmazás, amely többlépcsős algoritmusokkal ellenőrzi a megadott jelszavak biztonsági szintjét, és statisztikai elemzést végez valós kiszivárgott jelszóadatbázisokon.

## Főbb funkciók

1. **Helyi szótáras szűrés (SecLists Top 10 000):**
   - Automatikusan letölti a SecLists legnépszerűbb 10 000 kiszivárgott jelszavát tartalmazó adatbázist (offline tartaléklistával kiegészítve), valamint egyedi magyar gyakori kifejezésekkel bővíti azt.
2. **Valódi adatszivárgás-ellenőrzés (Have I Been Pwned API + k-Anonymity):**
   - A jelszót soha nem küldi el nyers szövegként a hálózaton: helyben SHA-1 hash-t képez belőle, és kizárólag az első 5 karaktert (prefix) továbbítja az API felé.
3. **Leetspeak normalizálás és Fuzzy Matching (Levenshtein-távolság):**
   - Felismeri az álcázott szótári szavakat (pl. `P@ssw0rd123!` $\rightarrow$ `password`, `J3lsz0_2026` $\rightarrow$ `jelszo`), és dinamikus programozással számított szerkesztési távolság alapján büntetőpontot von le a túl hasonló jelszavakért.
4. **Információelméleti elemzés (Shannon-entrópia):**
   - Kiszámítja a jelszó bitben kifejezett véletlenszerűségét ($E = L \times \log_2(N)$) a használt karakterhalmaz mérete és a jelszó hossza alapján.
5. **Statisztikai adatelemzés és vizualizáció:**
   - `pandas` és `matplotlib` segítségével elemzi a 10 000-es kiszivárgott adatbázis hossz- és entrópia-eloszlását, és elmenti az ábrát (`images/kiszivargott_statisztika.png`).
6. **Interaktív grafikus felület (`ipywidgets`):**
   - Maszkolt jelszóbeviteli mezővel és azonnali, részletes szöveges visszajelzéssel ellátott felület.

## Projektstruktúra

```text
├── Haladoprog_jelszoerosseg_vizsgalo.ipynb   # Fő program és elemzés
├── README.md                                 # Projekt dokumentáció
├── AI_USAGE.md                               # AI eszközök használatának naplója
├── requirements.txt                          # Szükséges Python csomagok
├── data/
│   └── top_10k_passwords.txt                 # Letöltött SecLists adatbázis (futáskor jön létre)
└── images/
    └── kiszivargott_statisztika.png          # Statisztikai eloszlás ábra (futáskor jön létre)
