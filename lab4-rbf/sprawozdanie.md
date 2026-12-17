# Laboratorium 4 · Interpolacja RBF
Sprawdzam, jak zagęszczanie siatki wpływa na dokładność i czas obliczeń. W instrukcji brakuje wzoru od prowadzącego, więc do obliczeń przyjmuję przykładową funkcję
$$f(x,y)=\sin(2\pi x)\cos(2\pi y),\qquad (x,y)\in[0,1]^2.$$

## 1. Interpolacja
W każdym z $N^2$ węzłów umieszczam funkcję Gaussa $\exp(-(\beta r)^2)$. Wyznaczam wagi z układu $\Phi a=F$, a potem sumuję wartości funkcji Gaussa pomnożone przez te wagi.

## 2. Dobór β i test
Z ziarnem 42 losuję kolejno dwa zestawy po 200 punktów. Na pierwszym wybieram najmniejszy RMS, czyli pierwiastek ze średniej kwadratów błędów. Drugiego używam dopiero do testu. Maksimum dotyczy tylko tych 200 punktów.

Dla każdego $N$ sprawdzam wartości βh z listy [0.2, 0.25, 0.26, 0.27, 0.28, 0.29, 0.3, 0.35, 0.4, 0.45, 0.5, 0.75, 1, 2, 4], gdzie $h=1/(N-1)$. Odrzucam wyniki z ostrzeżeniem, wartościami nieskończonymi, NaN albo błędem w węzłach powyżej $10^{-7}$.

| N | K | β | RMS przy doborze | RMS testowy | Maks. błąd testowy |
|---|---|---|---|---|---|
| 5 | 25 | 1.80 | 8.121e-03 | 8.314e-03 | 2.276e-02 |
| 9 | 81 | 2.00 | 1.286e-04 | 1.410e-04 | 5.151e-04 |
| 13 | 169 | 2.40 | 2.823e-06 | 3.489e-06 | 1.391e-05 |
| 17 | 289 | 4.00 | 7.431e-06 | 9.223e-06 | 3.699e-05 |
| 25 | 625 | 6.24 | 5.293e-06 | 8.779e-06 | 4.509e-05 |

Na siatce 5 × 5 największy błąd w węzłach wyniósł 1,09 · 10⁻¹³. Przy doborze β odpadły cztery warianty z powodu zbyt dużego błędu w węzłach (βh = 0,20 dla N = 9, 17 i 25 oraz βh = 0,25 dla N = 25). Solver nie zgłosił ostrzeżeń.

Najmniejszy RMS na teście wyszedł dla **N = 13**. Dalsze zagęszczanie siatki nie poprawiło wyniku. Dla N = 17 i 25 trzeba było odrzucić βh = 0,20, które sprawdziło się przy N = 13.

![Interpolacja RBF dla N = 25 i β = 6,24 na siatce 151 × 151](interpolacja.png)

## 3. Czas obliczeń
Przyjmuję budżet 1 s na jedno dopasowanie. Po rozgrzewce liczę mediany z 3 prób. Czas dopasowania obejmuje budowę macierzy i rozwiązanie układu. Osobno mierzę obliczenie obu błędów dla 200 punktów. Powyżej $N=25$ początkowo zachowuję ostatnie wybrane $\beta h$. Jeśli błąd w węzłach przekracza próg, przechodzę na $\beta h=0{,}30$.

Środowisko pomiarowe ma procesor Intel Core i5-8600K 3,60 GHz i 7,73 GiB RAM widoczne w systemie. Używam Pythona 3.14.4, NumPy 2.5.5 i Matplotlib 3.11.2.

| N | K | β | Dopasowanie [s] | Błędy [s] | Status |
|---|---|---|---|---|---|
| 5 | 25 | 1.80 | 0.000057 | 0.000099 | OK |
| 9 | 81 | 2.00 | 0.000133 | 0.000201 | OK |
| 13 | 169 | 2.40 | 0.000471 | 0.000346 | OK |
| 17 | 289 | 4.00 | 0.001479 | 0.000626 | OK |
| 25 | 625 | 6.24 | 0.012788 | 0.002520 | OK |
| 33 | 1089 | 8.32 | 0.044003 | 0.004564 | OK |
| 41 | 1681 | 10.40 | 0.150406 | 0.008173 | OK |
| 49 | 2401 | 12.48 | 0.463774 | 0.006853 | błąd w węzłach 1.28e-07 |
| 49 | 2401 | 14.40 | 0.392484 | 0.005481 | OK |
| 57 | 3249 | 16.80 | 0.860998 | 0.009280 | OK |
| 65 | 4225 | 19.20 | 2.088785 | 0.009676 | ponad budżet |

## 4. Wnioski
Największa sprawdzona siatka w budżecie 1 s to **57 × 57** (0,86 s). Przy 65 × 65 dopasowanie zajęło już 2,09 s. Sama macierz zajmowała wtedy około 136 MiB, więc pomiary zakończyłem ze względu na czas.

Od N = 25 do N = 57 czas dopasowania wzrósł około 67 razy, a liczenia błędów tylko 3,7 razy. Wynika to z liczby węzłów $K=N^2$. Budowa i przechowywanie macierzy wymagają $O(K^2)=O(N^4)$, a rozwiązanie układu $O(K^3)=O(N^6)$ operacji. Dla 200 punktów koszt liczenia błędów rośnie jak $O(200K)=O(N^2)$.

Można liczyć interpolację tylko z najbliższych węzłów. Zmniejszy to układy równań i zużycie pamięci, ale przy zmianie sąsiadów powierzchnia może stracić gładkość. Można też wykorzystać kilka rdzeni do rozwiązania układu. Skróci to czas dla dużych siatek, ale nadal trzeba przechowywać całą macierz.
