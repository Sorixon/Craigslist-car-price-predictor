# 📊 Przewidywanie Cen Samochodów (Craigslist Car Price Predictor)

Projekt skupia się na zbudowaniu modelu uczenia maszynowego (Regresja Liniowa / KMNK), który przewiduje ceny używanych samochodów na rynku amerykańskim na podstawie analizy potężnej bazy ogłoszeń z serwisu Craigslist.

🛠️ **Wykorzystane technologie**

* **Python** (Pandas, NumPy) – zaawansowane czyszczenie danych (baza 400k+ wierszy), obsługa wartości odstających i inżynieria cech.
* **Scikit-learn & Statsmodels** – podział na zbiory treningowe/testowe, budowa i optymalizacja modelu ekonometrycznego (OLS).

📈 **Kluczowe Wnioski z Analizy Ekonometrycznej:**

* **Moc Wyjaśniająca Modelu:** Algorytm (pomimo wysoce "brudnych" danych rynkowych wpisywanych ręcznie przez użytkowników) jest w stanie wyjaśnić ok. 55% zmienności cen aut (R-squared = 0.55), co stanowi bardzo solidny fundament biznesowy.
* **Prawa Fizyki i Ekonomii w Kodzie:** Model trafnie zidentyfikował rynkowe trendy – każdy nowszy rocznik auta podbija jego cenę średnio o ~600$, podczas gdy każda przejechana mila obniża ją o ok. 1 cent.
* **Pułapka Średniego Błędu (MAE):** Błąd wyceny na poziomie ~6 000$ (Mean Absolute Error) jest w pełni akceptowalny przy autach luksusowych i premium. Sugeruje to jednak konieczność segmentacji bazy w przyszłości i zbudowania osobnego sub-modelu dedykowanego wyłącznie dla starych aut budżetowych.
* **Optymalizacja Zmiennych:** Zastosowanie metody Eliminacji Wstecznej (Backward Elimination) oraz redukcja tzw. wysokiej kardynalności pozwoliły na odcięcie statystycznego "szumu". Model zszedł z ponad 14 000 wymiarów do 78 najistotniejszych cech, radykalnie oszczędzając zasoby pamięci (RAM).

📁 **Zawartość**

* `craigslist-car-price-prediction.ipynb` - Pełny kod w Pythonie: pobieranie danych, redukcja outlierów metodą IQR, obsługa braków, inżynieria cech (Dummy Variables) oraz zoptymalizowana pętla trenująca model KMNK.
