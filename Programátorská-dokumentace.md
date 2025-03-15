1) Vstupní rovnice je rozdělena na reaktanty a produkty a dále pak na jednotlivé sloučeniny pomocí vestavěných funkcí v pythonu (split, replace...)

2) Každá sloučenina je zvlášť naparsována. String se sloučeninou je čten odzadu a postupně je měněna hodnota exp, která udává násobnost prvku který přijde. Na násobnost májí hodnotu jak koeficienty přímo za značkou prvku, tak koeficienty za závorkami. Zvlášť jsou ošetřeny hydráty sloučeniny typu (CuSO4 * 5H2O) ve kterých je při nalezení symbolu "*" hodnota exp nastavena na 1 a začíná se se čtením znovu

3) Výsledkem parsování je dictionary pro každou sloučeninu, udávající počet atomů ve sloučenině

`H2O = {"H": 2, "O":1}`

4) Z těchto slovníků je poměrně jednoduché sestavit soustavu rovnic reprezentovanou maticí, kde každý řádek matice odpovídá jednomu prvku a každý sloupec jedné sloučenině z rovnice. Přičemž hodnota na pozici i,j je definována jako počet prvků v danné sloučenině, hodnota je záporná pro produkty. Výpočtem jádra matice získáme stechiometrický poměr, ovšem ne celočíselný



# Dokumentace k programu na vyčíslení chemických rovnic

## Popis programu
Tento program vyčísluje chemické rovnice pomocí maticového pořádku a hledá nejmenší celočíselný poměr koeficientů. Používá knihovnu `scipy.linalg.null_space` k nalezení nulového prostoru matice koeficientů.

## Algoritmus programu
1. **Rozdělení rovnice na levou a pravou stranu**
   - Funkce `parse_eq_to_left_right(eqation: str) -> (list, list)` odstraní mezery a rozdělí rovnici podle znaménka `=`.
   - Dále rozdělí jednotlivé látky pomocí `+`.

2. **Paršování chemických vzorců**
   - Funkce `comp_to_dict(comp: str) -> dict` převede chemický vzorec na slovník obsahující prvky a jejich počty atomů.
   - Přičítá jednotlivé atomy včetně jejich koeficientů a zpracovává i hydráty a závorky.

3. **Převod rovnice na matici soustav rovnic**
   - Funkce `split_equation(left: list, right: list) -> (list, list, list)` vytvoří seznam prvků v rovnici a rozdělí reaktanty a produkty do slovníkových reprezentací.
   - Kontroluje, zda se na obou stranách vyskytují stejné prvky.

4. **Vyčíslení rovnice**
   - Funkce `balance_equation(reactants: list, products: list, elements: list) -> list` sestaví soustavu rovnic pro jednotlivé prvky a použije `null_space()` k nalezení řešení.
   - Pokud nulový prostor neexistuje, rovnice nelze vyčíslit.
   - Použije funkci `ratios.float_to_ratio(null)`, která převede výsledek na celočíselný poměr.

5. **Sestavení vyčíslené rovnice**
   - Funkce `build_balanced_equation(left: list, right: list, ratio: list) -> str` vytvoří finální textovou reprezentaci vyčíslené rovnice.
   - Koeficient `1` se nezobrazuje.

6. **Hlavní funkce `main(inp: str) -> str`**
   - Postupně zavolá všechny předchozí funkce a vrátí vyčíslenou rovnici.

## Použití
Program lze spustit s libovolnou chemickou rovnicí jako vstupem:
```python
inp = "MnO2 + OH + Cu = H + MnO4 + Cu"
out = main(inp)
print(out)
```
Výsledek bude vyčíslená chemická rovnice se správnými koeficienty.

## Budoucí vylepšení
- Implementace kontroly náboje u iontových rovnic.
- Lepší ošetření chyb při zadávání neplatných chemických vzorců.
- Optimalizace převodu desetinných čísel na zlomky pro lepší zpracování poměrů.

