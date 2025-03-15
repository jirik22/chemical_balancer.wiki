# Dokumentace k programu na vyčíslení chemických rovnic

## Popis programu
Tento program vyčísluje chemické rovnice pomocí maticového pořádku a hledá nejmenší celočíselný poměr koeficientů. Používá knihovnu `scipy.linalg.null_space` k nalezení nulového prostoru matice koeficientů.

## Algoritmus programu
1. **Rozdělení rovnice na levou a pravou stranu**
   - Funkce `parse_eq_to_left_right()` odstraní mezery a rozdělí rovnici podle znaménka `=` na reaktanty a produkty.
   - Následně podrozdělí rovnici na jednotlivé sloučeniny.

2. **Parsování chemických vzorců**
   - Funkce `comp_to_dict()` převede chemický vzorec na slovník obsahující prvky a jejich počty atomů. Např. `H2O = {"H": 2, "O":1}`
   - String hodnota sloučeniny je čtena postupě odzadu a postupně je měněna hodnota `exp`, která udává násobnost prvku který přijde. 
   - Na násobnost májí hodnotu jak koeficienty přímo za značkou prvku, tak koeficienty za závorkami. 
   - Zvlášť jsou ošetřeny, hydráty sloučeniny typu (CuSO4 * 5H2O)

3. **Převod rovnice na matici soustav rovnic**
   - Funkce `split_equation()` vytvoří seznam prvků v rovnici a rozdělí reaktanty a produkty do slovníkových reprezentací.
   - Kontroluje, zda se na obou stranách vyskytují stejné prvky.

4. **Vyčíslení rovnice**
   - Funkce `balance_equation()` sestaví soustavu rovnic reprezentovanou maticí, kde každý řádek matice odpovídá jednomu prvku a každý sloupec 
     jednésloučenině z rovnice. 
   - Přičemž hodnota na pozici i,j je definována jako počet prvků v dané sloučenině, hodnota je záporná pro produkty.
   - Například pro vstupní rovnici `N2 + H2 = NH3` bude sestavena matice

     $$ \begin{pmatrix} 0 & 2 & -3 \\ 
      2 & 0 & -1 \end{pmatrix} $$

   - Pomocí funkce [`scipy.linalg.null_space()`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.linalg.null_space.html) je nalezeno jádro 
      matice.
   - Následně je zkontrolováno zda jádro matice je nenulové a funkci `ratios.float_to_ratio()`převede výsledek na celočíselný poměr.

5. **Sestavení vyčíslené rovnice**
   - Funkce `build_balanced_equation()` vytvoří finální textovou reprezentaci vyčíslené rovnice spojením naparsované vstupní rovnice s výslednými koeficienty.
   - Koeficient `1` u vyčíslené rovnice se nezobrazuje.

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


