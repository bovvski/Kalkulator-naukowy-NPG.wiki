# Działanie funkcji obliczania miejsc zerowych

W kalkulatorze została zaimplementowana funkcja obliczająca miejsca zerowe wielomianów n stopnia. Po podaniu wielomianu funkcja odczytuje odpowiednie współczynniki przy odpowiednich potęgach a następnie przy pomocy funkcji _roots()_ z biblioteki numpy dokonuje obliczenia miejsc zerowych.
Do wyłuskiwania współczynników wykorzystalismy bibilotekę Regex. 

## Jak obliczyć pierwiastki?

Po uruchomieniu kalkulatora klikamy na przycisk "Kalkulator graficzny"

Wyświetli nam się okno z dwoma polami

W pierwszym polu wpisujemy nasz wielomian wg następującego schematu
*  [znak][liczba]\*x\*\*[liczba] [znak][liczba]\*x\*\*[liczba-1] ... [znak][liczba]
*  nie trzeba podawać wszystkich współczynników, funkcja sama wyzeruje wspołczynnik przy nie podanej potędze

Następnie naciskamy przycisk "Oblicz pierwiastki"

Obliczone miejsca zerowe pojawią sie w drugim polu

## Przykładowy wielomian oraz obliczony wynik


<img width="299" alt="image" src="https://github.com/grabarz128/Kalkulator-naukowy-NPG/assets/46907215/2817a5e8-75a6-4018-976c-c7e7cd31c6f9">



Funkcja została przetestowana następującymi przypadkami:

* test_input1 = '2\*x\**3 + 2\*x\*\*2 + 1\*x + 15'
* test_input2 = '-12\*x\*\*4 - 72\*x\*\*3 + 4\*x\*\*2 + 21\*x + 15'
* test_inpur3 = '1\*x\*\*2 + 1\*x + 2'
* test_input4 = '1\*x\*\*2 + 4\*x + 4'
* test_input5 = '1\*x\*\*2 + 4' 

## Uwaga!
Funkcja nie działa dla wielomianów stopnia 1 z racji na ich oczywistą własność pierwiastka. (oraz spory problem z implementacją funkcji parsującej)



