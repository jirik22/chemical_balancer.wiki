### Základní popis
Chemical balancer je program vyčíslující libovolné chemické rovnice. Interakce s programem probíhá přes příkazový řádek. 

### Spuštění programu
Pro spuštění Pythonu je potřeba mít nainstalovanou jeho aktuální verzi. Doporučuje se stáhnout a nainstalovat Python z oficiálních stránek [python.org](https://www.python.org/downloads/) nebo použít správce balíčků jako [Anaconda](https://www.anaconda.com/download). Po instalaci lze Python spustit v terminálu nebo příkazovém řádku příkazem `python` (nebo `python3`, pokud je třeba rozlišit verzi). Pro instalaci knihovny SciPy je vhodné použít správce balíčků pip, což provedete příkazem:

`pip install scipy`
Po úspěšné instalaci knihoven lze spustit program ze souboru `main.py`

### Stručný popis řešení
Program načte vstupní rovnici, oddělí reaktanty a produkty, určí počet jednotlivých prvků v molekulách vstupujících a vystupujících z reakce. Z počtů prvků v jednotlivých molekulách je vytvořena soustava lineárních rovnic reprezentována maticí. Výpočtem jádra matice jsou získány poměry molekul vstupujících a vystupujících z reakce. Za stechiometrické koeficienty jsou označeny nejmenší nesoudělné poměry.

### Popis vstupů a výstupů
Vstupem programu je chemická rovnice, ve které jsou reaktanty od produktů odděleny znaménkem "=" a jednotlivé sloučeniny odděleny znaménkem "+"
Chemická sloučenina je zadávána ve standartní notaci - koeficienty udávající počet prvků se píší za značku prvku, nebo za závorku. Závorky ve sloučenině mohou být buď klasické `Ca(NO3)2` nebo hranaté `[Cu(NH3)]2`. V případě zadávání hydrátu použijeme znak hvězdičky `CuSO4 * 5H2O`

Program vrátí stejnou rovnici, ovšem doplněnou o stechiometrické koeficienty udávající poměr reagujících prvků. 

- **Příklad vstupu:** `N2 + H2 = NH3`
- **Příklad výstupu:** `N2 + 3H2 = 2NH3`