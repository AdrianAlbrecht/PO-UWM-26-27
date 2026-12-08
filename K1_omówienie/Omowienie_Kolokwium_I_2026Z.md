# Omówienie Kolokwium I – Programowanie Obiektowe (2026Z)

Poniższe zestawienie przygotowano na podstawie ocen i komentarzy do prac z **2 grudnia 2026 r.** z dwóch grup laboratoryjnych. Dane przedstawiono zbiorczo, bez wskazywania konkretnych osób.

## 1. Statystyki wyników

Kolokwium składało się z **4 zadań za łącznie 40 pkt**.

| Statystyka | Grupa 1 | Grupa 2 | Łącznie |
|---|---:|---:|---:|
| Liczba ocenionych prac | 21 | 20 | **41** |
| Średnia liczba punktów | 27,62 / 40 | 30,95 / 40 | **29,24 / 40** |
| Mediana | 30,00 / 40 | 32,00 / 40 | **31,00 / 40** |
| Zaliczenia (co najmniej 51%) | 18 | 19 | **37** |
| Odsetek zaliczeń | 85,71% | 95,00% | **90,24%** |
| Wynik maksymalny (40 pkt) | 1 | 1 | **2** |

### Wyniki według zadań

| Zadanie | Maks. pkt | Średnia – grupa 1 | Średnia – grupa 2 | Średnia łącznie | Średni % punktów |
|---|---:|---:|---:|---:|---:|
| 1. Uzupełnianie kodu | 4 | 3,40 | 3,83 | **3,61** | **90,24%** |
| 2. Naprawianie błędów | 8 | 5,50 | 6,50 | **5,99** | **74,85%** |
| 3. Implementacja | 22 | 15,05 | 17,52 | **16,26** | **73,89%** |
| 4. Refaktoryzacja | 6 | 3,76 | 3,85 | **3,80** | **63,41%** |

**Wniosek:** większość osób poradziła sobie ze składnią w zadaniu 1. Więcej problemów sprawiało poprawne projektowanie klas, walidacja, hermetyzacja oraz przebudowa błędnych relacji obiektowych.

### Orientacyjny rozkład ocen z kolokwium

Poniższe stopnie to **poglądowe przeliczenie punktów z kolokwium według progów procentowych przedmiotu**, a nie oceny końcowe z całych zajęć.

| Ocena | Grupa 1 | Grupa 2 | Łącznie |
|---|---:|---:|---:|
| 2,0 | 3 | 1 | **4** |
| 3,0 | 2 | 2 | **4** |
| 3,5 | 4 | 2 | **6** |
| 4,0 | 4 | 7 | **11** |
| 4,5 | 2 | 2 | **4** |
| 5,0 | 6 | 6 | **12** |

---

### Czy rozkład wyników jest zgodny z rozkładem normalnym?

![Histogram wyników Kolokwium I – liczba studentów dla kolejnych punktów z nałożoną krzywą normalną](./histogram_kolokwium_1.png)

*Oś X przedstawia wynik od 0 do 40 pkt, a oś Y — rzeczywistą liczbę studentów przypadającą na słupek. Słupki są wyśrodkowane nad kolejnymi wartościami całkowitymi i mają szerokość 1 pkt. Ponieważ część wyników zawiera połówki punktów, np. słupek nad 38 obejmuje przedział od 37,5 do mniej niż 38,5 pkt — niekoniecznie tylko dokładnie 38 pkt. Czerwona linia oznacza teoretyczny rozkład normalny dopasowany do średniej i odchylenia standardowego wyników oraz przeskalowany do liczności na 1 pkt. Zielona przerywana linia wskazuje średnią.*

| Miara | Wynik |
|---|---:|
| Liczba ocenionych prac | **41** |
| Średnia | **29,24 pkt / 40** |
| Mediana | **31,00 pkt / 40** |
| Odchylenie standardowe | **9,64 pkt** |
| Test Shapiro–Wilka – W | **0,837** |
| Test Shapiro–Wilka – p | **0,000036** |
| Wyniki od 30 do 40 pkt | **22 z 41 (53,66%)** |
| Wyniki równe 0 pkt | **2** |

**Co widać na wykresie?** Wyniki wyraźnie skupiają się przy górnej części skali: **22 z 41 studentów (53,66%)** uzyskało co najmniej 30 pkt, a **12 osób** co najmniej 35 pkt. Najwyższy słupek znajduje się nad wartością **38 pkt** — obejmuje **7 wyników z przedziału 37,5–38,5 pkt**. Jednocześnie występują **dwa wyniki 0 pkt**. Wykres nie przypomina symetrycznego „dzwonu”: wyraźne skupienie wysokich ocen współistnieje z pojedynczymi niskimi wynikami.

**Czy wyniki mają rozkład normalny?** Nie ma podstaw, aby przyjąć normalność tego rozkładu. Jest on **lewostronnie skośny** — większość wyników znajduje się wysoko, natomiast dłuższy ogon rozciąga się w kierunku niskich punktacji. Test Shapiro–Wilka wskazuje na istotną statystycznie niezgodność z normalnością (**W = 0,837; p = 0,000036**). Również po pominięciu dwóch zer wynik testu pozostaje istotny (**p = 0,0062**); na wykresie i w głównych statystykach **uwzględniono wszystkie 41 prac**.

**Czy kolokwium było zbyt trudne?** Nie wynika to z tych danych. Średnia wyniosła **29,24/40 pkt (73,11%)**, a próg zaliczenia osiągnęło **37 z 41 studentów (90,24%)**. Oznacza to, że większość osób poradziła sobie z kolokwium. Jednocześnie duże skupienie wyników blisko maksimum może wskazywać, że zadania **słabiej różnicują osoby najlepiej przygotowane**.

**Wniosek:** na podstawie uzyskanych wyników kolokwium można ocenić jako **raczej odpowiednio dobrane lub niezbyt trudne dla tych dwóch grup**, a z pewnością nie jako nadmiernie trudne. Nie jest jednak uzasadnione rozstrzyganie o poziomie trudności wyłącznie na podstawie podobieństwa histogramu do rozkładu normalnego: **wyniki kolokwium nie muszą mieć rozkładu normalnego**. Więcej informacji daje analiza tego, w których zadaniach tracono punkty, oraz przyczyn dwóch wyników zerowych.

---

## 2. Najczęstsze błędy i poprawne rozwiązania

Poniższe przykłady odnoszą się do problemów powracających w komentarzach do kolokwium. Pokazują poprawny **sposób myślenia**, nie pełne rozwiązania zadań egzaminacyjnych.

### 2.1. Niepoprawna walidacja w konstruktorze

Najczęstsze problemy:

- sprawdzenie danych, po którym i tak następuje **bezwarunkowe przypisanie błędnej wartości**;
- użycie `return;` w konstruktorze, po którym może powstać obiekt z niepoprawnym stanem;
- wspólna walidacja kilku pól w taki sposób, że błąd jednego pola niepotrzebnie zeruje drugie;
- niewłaściwy warunek sprawdzający `String`.

**Niepoprawnie:**

```java
public Pracownik(String imie, double pensjaBazowa) {
    if (imie == null || imie.isBlank()) {
        return;
    }

    this.imie = imie;
    this.pensjaBazowa = pensjaBazowa;
}
```

`return;` w konstruktorze jest legalny składniowo, ale **nie anuluje utworzenia obiektu**. Po takim wyjściu pole `imie` może pozostać `null`, a `pensjaBazowa` otrzymać `0.0` bez zamierzonego sprawdzenia.

**Przykład walidacji bez wyjątków i bez pustych `return`:**

```java
public Pracownik(String imie, double pensjaBazowa) {
    if (imie != null && !imie.isBlank()) {
        this.imie = imie;
    } else {
        this.imie = "Nieznany";
    }

    if (pensjaBazowa >= 0) {
        this.pensjaBazowa = pensjaBazowa;
    } else {
        this.pensjaBazowa = 0.0;
    }

    liczbaPracownikow++;
}
```

W tym wariancie **każde pole jest sprawdzane niezależnie**, a utworzony obiekt zawsze ma ustalony stan. Wartości zastępcze powinny być jednak zgodne z założeniami zadania.

> **Ważne:** jest to *zastępowanie błędnych wartości wartościami domyślnymi*, a nie odrzucanie konstrukcji obiektu. Jeżeli wymaganie mówi, że **nie wolno utworzyć obiektu z błędnymi argumentami**, potrzebny jest inny mechanizm, np. zgłoszenie wyjątku lub sprawdzenie danych przed wywołaniem konstruktora.

Przy sprawdzaniu pamiętajmy o kolejności:

**Niepoprawnie**:

```java
if (pensjaBazowa <= 0) {
        this.pensjaBazowa = 3600.0;
    }
this.pensjaBazowa = pensjaBazowa;
```

W tym przykładzie wykonujemy walidację w przypadku negatywnej wartości, ale obojętnie czy wejdzie w instrukcję warunkową czy też nie, program nadpisuje finalnie wartość na tą przyjętą z arguymentu konstruktora, zatem taka walidacja jest bezwartościowa i niepoprawna.

### 2.2. Hermetyzacja to nie tylko `private`

Samo zamienienie `public` na `private` nie daje jeszcze sensownego dostępu do stanu obiektu.

```java
public class Konto {
    private String wlasciciel;
    private double saldo;

    public String getWlasciciel() {
        return this.wlasciciel;
    }

    public double getSaldo() {
        return this.saldo;
    }

    public void wplac(double kwota) {
        if (kwota > 0) {
            this.saldo += kwota;
        }
    }
}
```

Jeżeli zadanie wymaga zmiany pola, można dodać **kontrolowany setter**. Nie każde pole musi jednak mieć setter: np. saldo konta lepiej zmieniać przez `wplac()` niż dowolne `setSaldo()`.

### 2.3. Pola instancji, `static` i `this`

**Błąd:** właściciel konta, saldo albo premia wszystkich obiektów przechowywane jako pola `static`.

```java
// ŹLE – wszystkie konta współdzieliłyby saldo:
private static double saldo;
```

**Poprawnie:**

```java
private double saldo;

public Konto(String wlasciciel, double saldo) {
    this.wlasciciel = wlasciciel;
    this.saldo = saldo;
}
```

Z kolei `static` jest właściwy dla **licznika wszystkich utworzonych obiektów**:

```java
private static int liczbaPracownikow;

public static int getLiczbaPracownikow() {
    return liczbaPracownikow;
}
```

Licznik powinien być zwiększany we wspólnym konstruktorze klasy bazowej, aby zliczał także obiekty klas pochodnych.

### 2.4. `String`, `void`, `toString()` i dwa miejsca po przecinku

Jeśli metoda ma deklarację:

```java
public String podajInformacje()
```

**musi zwracać `String`**, a nie tylko coś wypisywać. Przykład z formatowaniem wynagrodzenia do **dwóch miejsc po przecinku**:

```java
import java.util.Locale;

public String podajInformacje() {
    return this.imie + " – "
            + String.format(
                    Locale.forLanguageTag("pl-PL"),
                    "%.2f",
                    this.obliczPensje()
            )
            + " zł";
}
```

lub

```java
public String podajInformacje(){
         return "%s - %.2f zł".formatted(this.imie, this.obliczPensje());
    }
```

Dla pensji `6500` otrzymamy:

```text
Anna – 6500,00 zł
```

Następnie można nadpisać metodę odziedziczoną z `Object`:

```java
@Override
public String toString() {
    return getClass().getSimpleName()
            + ": " + podajInformacje();
}
```

Wtedy:

```java
System.out.println(pracownik);
```

wyświetla np.:

```text
Programista: Anna – 6500,00 zł
```

**Uwaga dotycząca `void`:** metoda `void` może legalnie zawierać `return;` jako wcześniejsze zakończenie działania. Nie jest to samo w sobie błędem Javy. Błędem jest użycie go w miejscu, w którym nie spełnia wymagań zadania lub pozostawia obiekt w nieprawidłowym stanie.

### 2.5. Dziedziczenie: `super(...)` i `super.metoda()`

Konstruktor podklasy powinien poprawnie inicjalizować klasę bazową:

```java
public Programista(String imie, double pensja, double premia) {
    super(imie, pensja);

    if (premia >= 0) {
        this.premia = premia;
    } else {
        this.premia = 0.0;
    }
}
```

Jeżeli zadaniem jest **rozszerzyć** istniejące zachowanie, nie trzeba kopiować całej implementacji:

```java
@Override
public void pokaz() {
    System.out.print("PREMIUM – ");
    super.pokaz();
}
```

W ten sposób wykorzystujemy kod klasy bazowej, zamiast go dublować.

### 2.6. Klasa anonimowa to nie kolejna nazwana klasa

Gdy zadanie wymaga jednorazowej, anonimowej implementacji interfejsu:

```java
Premiowalny jednorazowaPremia = new Premiowalny() {
    @Override
    public double obliczPremie() {
        return 500.0;
    }
};

System.out.println(jednorazowaPremia.obliczPremie());
```

Nie wystarczy zadeklarować interfejsu ani przygotować nazwanej klasy. Trzeba także **utworzyć obiekt, wywołać metodę i pokazać wynik**, jeżeli wymaga tego polecenie.

### 2.7. `IS-A`, `HAS-A` i polimorfizm

Nie każda relacja między klasami powinna być dziedziczeniem:

```java
// ŹLE: samochód nie jest rodzajem silnika.
class Samochod extends Silnik { }
```

**Kompozycja (`HAS-A`):**

```java
class Samochod {
    private final Silnik silnik = new Silnik();

    public void jedz() {
        silnik.uruchom();
        System.out.println("Samochód jedzie.");
    }
}
```

**Polimorfizm zamiast łańcucha `instanceof`:**

```java
abstract class Zwierze {
    public abstract void wydajDzwiek();
}
```
```java
class Pies extends Zwierze {
    @Override
    public void wydajDzwiek() {
        System.out.println("Hau");
    }
}
```
```java
class Kot extends Zwierze {
    @Override
    public void wydajDzwiek() {
        System.out.println("Miau");
    }
}
```

Kod korzystający z hierarchii nie musi rozpoznawać konkretnego zwierzęcia:

```java
public static void wydajDzwiek(Zwierze zwierze) {
    if (zwierze != null) {
        zwierze.wydajDzwiek();
    }
}
```

---

## 3. Przed oddaniem projektu sprawdźcie

- Czy **wszystkie wymagane zadania** są rzeczywiście ukończone i pokazane w `main`?
- Czy nazwy pakietów odpowiadają katalogom i czy każda publiczna klasa/interfejs jest w odpowiednim pliku?
- Czy **cały oddawany projekt się kompiluje**?
- Czy walidacja naprawdę wpływa na przypisywane wartości, także gdy poprawne jest tylko jedno z kilku pól?
- Czy obiekty mają własny stan, a tylko dane współdzielone należą do `static`?
- Czy użyto `@Override`, gdy metoda rzeczywiście nadpisuje metodę odziedziczoną?
- Czy wymagane `toString()`, klasy anonimowe, licznik obiektów i prezentacja wyników zostały zaimplementowane?
- Czy użyte relacje `IS-A` / `HAS-A` odpowiadają rzeczywistemu znaczeniu klas?

**Podsumowanie:** punktowane jest nie tylko to, czy program wyświetli oczekiwany tekst, ale również **poprawne wykorzystanie mechanizmów programowania obiektowego i zgodność z poleceniem**.
