# Finančné a analytické projekty – Martin Gud

Študent Data Science na Ekonomickej univerzite v Bratislave. Vo voľnom čase si staviam vlastné nástroje na analýzu akcií a riadenie investičného portfólia: zber dát, hodnotiace modely a ich vizualizáciu.

> Projekty slúžia na osobné štúdium a správu vlastného portfólia, nie sú investičným odporúčaním. Peňažné sumy na screenshotoch sú zámerne skryté.

---

## 1. Akciový screener – hodnotiaci model (Python + Excel)

![Screener](obrazky/screener.png)

Model hodnotí akcie na škále 0 – 100 v piatich oblastiach a výsledky zapisuje do prehľadnej Excel tabuľky s farebným škálovaním.

- **Váhy skóre:** kvalita 30 %, rast 25 %, ocenenie (value) 20 %, analytici 15 %, momentum 10 %
- **Férová hodnota:** priemer cieľových cien analytikov a ocenenia zo zisku, z nej sa počíta potenciál rastu (upside) a kúpna zóna
- **Korekcie modelu:** cyklické sektory majú strop 70 bodov v hodnotení value/growth/quality, za prehriatie ceny nad 200-dňovým priemerom sa body odpočítavajú
- **Výstup:** hodnotenie, signál (napr. „Kúpiť – v zóne“, „Čakať na zónu“), dátum najbližších výsledkov a váha v portfóliu

## 2. Mapa príležitostí – kvalita proti cene

![Mapa príležitostí](obrazky/mapa-prilezitosti.png)

Vizualizácia výstupu screenera: vodorovne skóre firmy, zvisle o koľko je férová hodnota nad aktuálnou cenou. Pravý horný kvadrant ukazuje kvalitné firmy, ktoré model vidí pod férovou hodnotou. Veľkosť bodu zodpovedá váhe v portfóliu, oranžové body sú kandidáti zo screenera.

## 3. Portfóliový dashboard (HTML, JavaScript)

![Dashboard](obrazky/dashboard.png)

Webová aplikácia, ktorá spája dáta z brokera (Trading 212), trhové dáta (Yahoo Finance), výstup screenera a makro prehľad.

- porovnanie výkonnosti portfólia s indexom S&P 500 a výpočet bety portfólia
- prehľad pozícií, alokácie a rizika
- mesačný investičný plán a signály na nákup
- backtest investičných pravidiel (napr. pravidelné nákupy ETF verzus čakanie na pokles)
- automaticky generované textové prehľady trhu cez Anthropic API

---

**Technológie:** Python, Microsoft Excel, HTML/JavaScript, Pine Script (TradingView), Anthropic API

**Kontakt:** martingud9@gmail.com
