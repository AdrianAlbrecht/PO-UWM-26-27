# **Programowanie Obiektowe – Java (2026Z)**

## **Lab 8: Wyjątki i obsługa błędów**

---

### **Podsumowanie Kolokwium nr 1 - wyniki statystyczne i najczęstsze błędy**

Link do omówienia: [Omowienie_Kolokwium_I_2026Z.md](../K1_omówienie/Omowienie_Kolokwium_I_2026Z.md)

---

## 1. Cel zajęć

Celem laboratorium jest poznanie mechanizmu wyjątków w języku Java oraz nauczenie się projektowania kodu, który potrafi poprawnie reagować na sytuacje nieprawidłowe.

Podczas zajęć omówione zostaną:

- hierarchia `Throwable`,
- różnica pomiędzy `Error` i `Exception`,
- wyjątki **checked** i **unchecked**,
- `try`, `catch` i `finally`,
- obsługa wielu rodzajów wyjątków,
- `multi-catch`,
- `throw`,
- `throws`,
- propagowanie wyjątków,
- własne klasy wyjątków,
- wyjątki domenowe,
- ponowne rzucanie wyjątku,
- przyczyna wyjątku (`cause`),
- `try-with-resources`,
- interfejs `AutoCloseable`,
- podstawowe dobre praktyki obsługi błędów.

Po zakończeniu zajęć osoba studencka powinna:

- rozumieć podstawową hierarchię wyjątków w Javie,
- potrafić odróżnić wyjątek checked od unchecked,
- poprawnie używać `try-catch-finally`,
- świadomie stosować `throw` oraz `throws`,
- tworzyć własne klasy wyjątków,
- poprawnie propagować wyjątki pomiędzy metodami,
- umieć bezpiecznie pracować z zasobami,
- rozumieć, dlaczego nie należy łapać każdego wyjątku przez `catch (Exception e)`,
- potrafić odróżnić błąd użytkownika, błąd domenowy oraz błąd programistyczny.

---

# 2. Po co są wyjątki?

Podczas wykonywania programu może wystąpić sytuacja, w której normalne wykonanie operacji nie jest możliwe.

Przykłady:

```text
próba otwarcia nieistniejącego pliku
niepoprawny format liczby
brak środków na koncie
odwołanie do null
indeks poza zakresem tablicy
dzielenie liczby całkowitej przez zero
```

Bez mechanizmu wyjątków moglibyśmy zwracać specjalne wartości:

```java
public int divide(int a, int b) {
    if (b == 0) {
        return -1;
    }

    return a / b;
}
```

ale taki projekt jest problematyczny.

Wartość:

```text
-1
```

może przecież być również poprawnym wynikiem działania.

Wyjątki pozwalają **oddzielić normalny wynik operacji od sytuacji wyjątkowej**.

---

# 3. Wyjątek jest obiektem

W Javie wyjątki są obiektami.

Przykład:

```java
IllegalArgumentException exception =
        new IllegalArgumentException(
                "Niepoprawny argument."
        );
```

Możemy taki obiekt rzucić:

```java
throw exception;
```

lub krócej:

```java
throw new IllegalArgumentException(
        "Niepoprawny argument."
);
```

---

# 4. Hierarchia `Throwable`

W uproszczeniu:

```text
                    Throwable
                   /         \
                Error       Exception
                              |
                       RuntimeException
```

Pełna hierarchia jest oczywiście znacznie większa.

Najważniejsze na tym etapie jest rozróżnienie:

```text
Error
Exception
RuntimeException
```

---

# 5. `Error`

`Error` reprezentuje zwykle poważny problem dotyczący działania JVM lub środowiska wykonawczego.

Przykłady:

```text
OutOfMemoryError
StackOverflowError
NoClassDefFoundError
```

W typowym kodzie aplikacyjnym nie projektujemy obsługi takich problemów przez zwykłe:

```java
try {
    ...
} catch (Error error) {
    ...
}
```

Nie są one przeznaczone do obsługi w taki sam sposób jak typowe błędy domenowe lub błędy wejścia użytkownika.

---

# 6. `Exception`

`Exception` reprezentuje sytuacje wyjątkowe, z którymi aplikacja może mieć do czynienia.

Przykładowo:

```text
IOException
SQLException
ParseException
```

Część wyjątków jest sprawdzana przez kompilator.

Inne, dziedziczące po:

```java
RuntimeException
```

nie wymagają jawnego `catch` albo `throws`.

---

# 7. Checked exceptions

Wyjątek **checked** to taki wyjątek dziedziczący po `Exception`, który nie jest podklasą `RuntimeException`.

Przykłady:

```text
IOException
FileNotFoundException
SQLException
ParseException
```

Jeżeli metoda może zgłosić taki wyjątek, programista musi:

1. obsłużyć go przez `try-catch`

albo:

2. zadeklarować go za pomocą `throws`.

Przykład:

```java
public static String readFirstLine(
        String path
) throws IOException {

    ...
}
```

---

# 8. Unchecked exceptions

Wyjątki dziedziczące po:

```java
RuntimeException
```

są wyjątkami **unchecked**.

Przykłady:

```text
NullPointerException
IllegalArgumentException
IllegalStateException
IndexOutOfBoundsException
ArithmeticException
NumberFormatException
ClassCastException
```

Kompilator nie wymaga:

```java
catch
```

ani:

```java
throws
```

dla tych wyjątków.

---

# 9. Checked czy unchecked?

Nie istnieje jedna reguła pasująca do każdego projektu, ale użytecznym uproszczeniem jest:

### Checked

Może mieć sens, gdy kod wywołujący **realnie może i powinien zareagować** na problem.

Przykład:

```text
nie udało się odczytać pliku
```

### Unchecked

Często opisuje:

- naruszenie kontraktu metody,
- niepoprawny argument,
- niewłaściwy stan obiektu,
- błąd programistyczny.

Przykład:

```java
if (age < 0) {
    throw new IllegalArgumentException(
            "Wiek nie może być ujemny."
    );
}
```

Własne wyjątki domenowe mogą być zarówno checked, jak i unchecked – wybór powinien wynikać z projektu.

---

# 10. `try-catch`

Podstawowa konstrukcja:

```java
try {
    // kod, który może rzucić wyjątek
} catch (SomeException exception) {
    // reakcja na wyjątek
}
```

Przykład:

```java
try {
    int number =
            Integer.parseInt(
                    "abc"
            );

    System.out.println(number);
} catch (NumberFormatException exception) {
    System.out.println(
            "Niepoprawny format liczby."
    );
}
```

Program nie kończy się niekontrolowanie – wyjątek został obsłużony.

---

# 11. Informacje z obiektu wyjątku

Obiekt wyjątku zawiera informacje o błędzie.

Przykładowo:

```java
catch (NumberFormatException exception) {

    System.out.println(
            exception.getMessage()
    );

    System.out.println(
            exception.getClass()
                    .getSimpleName()
    );
}
```

Można również wyświetlić stos wywołań:

```java
exception.printStackTrace();
```

`printStackTrace()` jest przydatne podczas nauki i debugowania, ale w większych aplikacjach zwykle stosuje się odpowiedni mechanizm logowania.

---

# 12. Stos wywołań i propagacja wyjątku

Załóżmy:

```java
public static void methodC() {
    throw new IllegalStateException(
            "Błąd w C"
    );
}
```

```java
public static void methodB() {
    methodC();
}
```

```java
public static void methodA() {
    methodB();
}
```

Jeżeli wyjątek nie zostanie obsłużony w `methodC()`, propaguje się do:

```text
methodB()
```

następnie:

```text
methodA()
```

i dalej do kodu wywołującego.

JVM może wtedy wyświetlić **stack trace** pokazujący drogę prowadzącą do miejsca wystąpienia problemu.

---

# 13. Wiele bloków `catch`

Można reagować inaczej na różne wyjątki:

```java
try {
    ...
} catch (NumberFormatException exception) {

    System.out.println(
            "Niepoprawna liczba."
    );

} catch (ArithmeticException exception) {

    System.out.println(
            "Błąd obliczeń."
    );
}
```

---

# 14. Kolejność bloków `catch`

Bardziej szczegółowe wyjątki muszą znajdować się wcześniej niż ich klasy bazowe.

Poprawnie:

```java
try {
    ...
} catch (NumberFormatException exception) {
    ...
} catch (RuntimeException exception) {
    ...
} catch (Exception exception) {
    ...
}
```

Niepoprawnie:

```java
try {
    ...
} catch (Exception exception) {
    ...
}

// Ten catch byłby nieosiągalny:
// catch (NumberFormatException exception) {
// }
```

Pierwszy `catch` przechwyciłby już również `NumberFormatException`.

---

# 15. Multi-catch

Jeżeli dla kilku niezależnych wyjątków reakcja jest identyczna:

```java
try {
    ...
} catch (
        IOException
        | SecurityException exception
) {
    System.out.println(
            "Nie udało się wykonać operacji."
    );
}
```

można użyć:

```text
multi-catch
```

Nie można jednak łączyć w multi-catch dwóch typów, jeżeli jeden jest podtypem drugiego.

---

# 16. `finally`

Blok:

```java
finally
```

jest wykonywany po zakończeniu `try` i ewentualnego `catch` w normalnym przebiegu działania mechanizmu wyjątków.

```java
try {
    System.out.println("try");
} catch (Exception exception) {
    System.out.println("catch");
} finally {
    System.out.println("finally");
}
```

`finally` wykonuje się zarówno wtedy, gdy:

- wyjątek nie wystąpi,
- wyjątek wystąpi i zostanie obsłużony,
- wyjątek zostanie ponownie rzucony.

---

## 16.1. Czy `finally` wykonuje się absolutnie zawsze?

Nie należy formułować reguły:

> `finally` zawsze się wykona bez żadnych wyjątków.

Przykładowo zakończenie procesu/JVM może uniemożliwić jego wykonanie.

Dla normalnego przepływu sterowania związanego z `try-catch` można jednak traktować `finally` jako mechanizm wykonujący kod końcowy niezależnie od sukcesu operacji.

---

# 17. `finally` i zasoby

Historycznie `finally` był często używany do zamykania zasobów:

```java
BufferedReader reader = null;

try {
    reader = new BufferedReader(
            new FileReader("data.txt")
    );

    ...
} finally {
    if (reader != null) {
        reader.close();
    }
}
```

Taki kod jest jednak:

- długi,
- podatny na błędy,
- trudniejszy do czytania.

Dla zasobów implementujących `AutoCloseable` preferujemy dziś:

```text
try-with-resources
```

---

# 18. `throw`

`throw` służy do **rzucenia konkretnego obiektu wyjątku**.

```java
public void setAge(int age) {

    if (age < 0) {
        throw new IllegalArgumentException(
                "Wiek nie może być ujemny."
        );
    }

    this.age = age;
}
```

Po wykonaniu:

```java
throw
```

normalny tok danej metody zostaje przerwany.

---

# 19. `throws`

`throws` znajduje się w deklaracji metody.

Informuje:

> Ta metoda może zakończyć się wskazanym wyjątkiem i nie obsługuje go w tym miejscu.

Przykład:

```java
public static String readFile(
        String path
) throws IOException {

    ...
}
```

`throws` nie rzuca wyjątku samodzielnie.

To deklaracja możliwości jego propagacji.

---

# 20. `throw` vs `throws`

| Element | Znaczenie |
|---|---|
| `throw` | rzuca konkretny obiekt wyjątku |
| `throws` | deklaruje możliwe wyjątki metody |

Przykład:

```java
public void withdraw(
        double amount
) throws InsufficientFundsException {

    if (amount > this.balance) {
        throw new InsufficientFundsException(
                "Brak środków."
        );
    }
}
```

W tym samym kodzie występują oba mechanizmy.

---

# 21. Własny wyjątek checked

Możemy utworzyć:

```java
public class InvalidEmailException
        extends Exception {

    public InvalidEmailException(
            String message
    ) {
        super(message);
    }
}
```

Metoda:

```java
public static void validateEmail(
        String email
) throws InvalidEmailException {

    if (email == null
            || !email.contains("@")) {

        throw new InvalidEmailException(
                "Niepoprawny adres e-mail."
        );
    }
}
```

Kod wywołujący musi zareagować:

```java
try {
    validateEmail("abc");
} catch (InvalidEmailException exception) {
    System.out.println(
            exception.getMessage()
    );
}
```

---

# 22. Własny wyjątek unchecked

Jeżeli wyjątek rozszerza:

```java
RuntimeException
```

nie wymaga jawnej obsługi.

```java
public class NegativeAmountException
        extends RuntimeException {

    public NegativeAmountException(
            String message
    ) {
        super(message);
    }
}
```

Użycie:

```java
if (amount < 0) {
    throw new NegativeAmountException(
            "Kwota nie może być ujemna."
    );
}
```

---

# 23. Wyjątek domenowy

Własne wyjątki są szczególnie użyteczne, gdy opisują problem charakterystyczny dla domeny aplikacji.

Przykłady:

```text
InsufficientFundsException
SeatAlreadyReservedException
ProductOutOfStockException
InvalidPeselException
CourseFullException
```

Kod:

```java
throw new InsufficientFundsException(
        "Brakuje %.2f zł."
                .formatted(
                        amount - this.balance
                )
);
```

jest znacznie bardziej informacyjny niż:

```java
throw new Exception("Błąd");
```

---

# 24. Nie używaj `throws Exception` bez potrzeby

Kod:

```java
public void withdraw(
        double amount
) throws Exception {
}
```

jest zbyt ogólny.

Kod wywołujący nie wie, **jaki konkretnie problem** może wystąpić.

Lepsze:

```java
public void withdraw(
        double amount
) throws InsufficientFundsException {
}
```

albo wyjątek unchecked bez deklaracji `throws`, zależnie od przyjętego projektu.

---

# 25. Ponowne rzucenie wyjątku

Możemy przechwycić wyjątek, wykonać dodatkową operację i rzucić go ponownie.

```java
try {
    readConfiguration();
} catch (IOException exception) {

    System.err.println(
            "Nie udało się odczytać konfiguracji."
    );

    throw exception;
}
```

To może mieć sens np. dla:

- logowania,
- dodania kontekstu,
- wykonania częściowego cleanupu.

---

# 26. Opakowanie wyjątku i `cause`

Czasami chcemy zamienić wyjątek niskiego poziomu na wyjątek bardziej odpowiadający domenie aplikacji.

```java
try {
    readFile();
} catch (IOException exception) {

    throw new ConfigurationException(
            "Nie można załadować konfiguracji.",
            exception
    );
}
```

Konstruktor własnego wyjątku:

```java
public ConfigurationException(
        String message,
        Throwable cause
) {
    super(message, cause);
}
```

Dzięki temu nie tracimy informacji o pierwotnej przyczynie.

Możemy ją odczytać:

```java
exception.getCause();
```

---

# 27. `try-with-resources`

Jeżeli pracujemy z zasobem implementującym:

```java
AutoCloseable
```

możemy użyć:

```java
try (Resource resource = ...) {
    ...
}
```

Przykład:

```java
try (
    BufferedReader reader =
            new BufferedReader(
                    new FileReader("data.txt")
            )
) {
    System.out.println(
            reader.readLine()
    );
}
```

Po opuszczeniu bloku zasób zostanie automatycznie zamknięty.

---

# 28. Pełny przykład z plikiem

```java
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class FileExample {

    public static void main(String[] args) {

        try (
            BufferedReader reader =
                    new BufferedReader(
                            new FileReader(
                                    "data.txt"
                            )
                    )
        ) {
            String line;

            while (
                (line = reader.readLine())
                        != null
            ) {
                System.out.println(line);
            }

        } catch (IOException exception) {

            System.out.println(
                    "Błąd odczytu pliku: "
                    + exception.getMessage()
            );
        }
    }
}
```

Nie trzeba ręcznie wykonywać:

```java
reader.close();
```

w `finally`.

---

# 29. Kilka zasobów

```java
try (
    BufferedReader input =
            new BufferedReader(
                    new FileReader("input.txt")
            );

    BufferedWriter output =
            new BufferedWriter(
                    new FileWriter("output.txt")
            )
) {
    ...
}
```

Zasoby są zamykane automatycznie w **odwrotnej kolejności** do ich utworzenia.

---

# 30. `AutoCloseable`

Możemy utworzyć własny zasób:

```java
public class DemoResource
        implements AutoCloseable {

    public DemoResource() {
        System.out.println(
                "Otwarcie zasobu."
        );
    }

    public void use() {
        System.out.println(
                "Użycie zasobu."
        );
    }

    @Override
    public void close() {
        System.out.println(
                "Zamknięcie zasobu."
        );
    }
}
```

Użycie:

```java
try (
    DemoResource resource =
            new DemoResource()
) {
    resource.use();
}
```

Wynik:

```text
Otwarcie zasobu.
Użycie zasobu.
Zamknięcie zasobu.
```

---

# 31. Wyjątek podczas zamykania zasobu

W `try-with-resources` możliwa jest sytuacja, w której:

1. kod wewnątrz `try` rzuca wyjątek,
2. `close()` również rzuca wyjątek.

Java zachowuje wyjątek główny, a wyjątek z zamykania może zostać zapisany jako:

```text
suppressed exception
```

Można go odczytać:

```java
exception.getSuppressed();
```

Na tym etapie wystarczy wiedzieć, że `try-with-resources` potrafi zachować oba problemy bez utraty pierwotnego wyjątku.

---

# 32. Walidacja i wyjątki

Wyjątek może być dobrym sposobem egzekwowania niezmienników klasy.

```java
public class Product {

    private double price;

    public Product(double price) {
        this.setPrice(price);
    }

    public void setPrice(double price) {
        if (price < 0) {
            throw new IllegalArgumentException(
                    "Cena nie może być ujemna."
            );
        }

        this.price = price;
    }
}
```

Obiekt nie powinien znaleźć się w stanie:

```text
price < 0
```

---

# 33. Wyjątek czy `boolean`?

Nie każda nieudana operacja musi rzucać wyjątek.

Przykład:

```java
public boolean withdraw(
        double amount
)
```

może zwrócić:

```text
false
```

jeżeli brak środków jest **normalnie oczekiwaną sytuacją**, którą użytkownik często obsługuje.

Z kolei:

```java
withdraw(-100)
```

może oznaczać naruszenie kontraktu metody i uzasadniać:

```java
IllegalArgumentException
```

Dobór mechanizmu zależy od znaczenia sytuacji w domenie programu.

---

# 34. Wyjątki nie powinny sterować normalną logiką

Zły przykład:

```java
try {
    array[index];
} catch (ArrayIndexOutOfBoundsException exception) {
    // koniec pętli
}
```

Wyjątek jest używany jako zwykły mechanizm sterowania iteracją.

Lepsze:

```java
for (
    int i = 0;
    i < array.length;
    i++
) {
    ...
}
```

Wyjątki powinny reprezentować sytuacje wyjątkowe, a nie zastępować `if`, `for` czy poprawne sprawdzanie danych.

---

# 35. Nie łap wyjątków, których nie potrafisz obsłużyć

Zły przykład:

```java
try {
    ...
} catch (Exception exception) {
}
```

Problem:

- wyjątek został ukryty,
- program może działać dalej w niepoprawnym stanie,
- debugowanie staje się trudniejsze.

Jeżeli nie potrafisz sensownie obsłużyć wyjątku, często lepiej pozwolić mu propagować się wyżej.

---

# 36. Nie wyświetlaj tylko „Błąd”

Mało użyteczne:

```java
catch (IOException exception) {
    System.out.println("Błąd");
}
```

Lepsze:

```java
catch (IOException exception) {
    System.out.println(
            "Nie udało się odczytać pliku config.txt: "
            + exception.getMessage()
    );
}
```

Komunikat powinien dostarczać użytecznego kontekstu.

---

# 37. Nie łap `NullPointerException`, aby ukryć błąd projektu

Przykład:

```java
try {
    user.getAddress().getCity();
} catch (NullPointerException exception) {
}
```

Zwykle nie jest to poprawny sposób obsługi braku danych.

Lepiej zrozumieć:

- który obiekt może być `null`,
- dlaczego,
- czy taki stan jest dozwolony,
- jak powinien być reprezentowany.

---

# 38. Przykład – konto bankowe

Własny wyjątek:

```java
public class InsufficientFundsException
        extends Exception {

    public InsufficientFundsException(
            String message
    ) {
        super(message);
    }
}
```

Klasa:

```java
public class BankAccount {

    private double balance;

    public BankAccount(
            double initialBalance
    ) {
        if (initialBalance < 0) {
            throw new IllegalArgumentException(
                    "Saldo początkowe nie może być ujemne."
            );
        }

        this.balance = initialBalance;
    }

    public void withdraw(
            double amount
    ) throws InsufficientFundsException {

        if (amount <= 0) {
            throw new IllegalArgumentException(
                    "Kwota wypłaty musi być dodatnia."
            );
        }

        if (amount > this.balance) {
            throw new InsufficientFundsException(
                    "Brak wystarczających środków."
            );
        }

        this.balance -= amount;
    }

    public double getBalance() {
        return this.balance;
    }
}
```

Zwróć uwagę:

```text
amount <= 0
```

jest naruszeniem kontraktu metody – użyto `IllegalArgumentException`.

Natomiast:

```text
amount > balance
```

jest problemem domenowym – użyto własnego wyjątku.

---

# 39. Obsługa

```java
BankAccount account =
        new BankAccount(1000);

try {
    account.withdraw(1500);

    System.out.println(
            "Wypłata zakończona."
    );

} catch (
    InsufficientFundsException exception
) {
    System.out.println(
            "Nie udało się wypłacić: "
            + exception.getMessage()
    );
}
```

---

# 40. Typowe błędy

## 40.1. `throw` zamiast `throws`

Niepoprawna idea:

```java
// public void method() throw IOException
```

Poprawnie:

```java
public void method()
        throws IOException {
}
```

---

## 40.2. `throws` zamiast `throw`

`throws` nie tworzy wyjątku.

Aby faktycznie go zgłosić:

```java
throw new IllegalArgumentException(
        "Błąd"
);
```

---

## 40.3. Łapanie klasy bazowej przed podklasą

Niepoprawnie:

```java
try {
    ...
} catch (Exception exception) {
    ...
} catch (IOException exception) {
    ...
}
```

Drugi `catch` jest nieosiągalny.

---

## 40.4. Pusty `catch`

```java
try {
    ...
} catch (IOException exception) {
}
```

Ukrywa problem.

---

## 40.5. Zbyt ogólne `throws Exception`

```java
public void save()
        throws Exception {
}
```

Jeżeli znasz konkretny rodzaj problemu, deklaruj konkretny typ.

---

## 40.6. Ręczne zamykanie zasobu mimo możliwości użycia `try-with-resources`

Zamiast skomplikowanego:

```java
try {
    ...
} finally {
    ...
}
```

dla `AutoCloseable` zwykle preferuj:

```java
try (...) {
    ...
}
```

---

# **Zadania**

## Zadanie 1 – parsowanie liczby

Pobierz od użytkownika tekst i spróbuj zamienić go na:

```java
int
```

za pomocą:

```java
Integer.parseInt(...)
```

Obsłuż:

```text
NumberFormatException
```

Program nie powinien kończyć działania niekontrolowanym stack trace'em przy błędnych danych.

---

## Zadanie 2 – bezpieczne dzielenie

Napisz metodę:

```java
public static int divide(
        int a,
        int b
)
```

Przetestuj dzielenie przez `0`.

Najpierw pozwól JVM zgłosić:

```text
ArithmeticException
```

Następnie obsłuż wyjątek w kodzie wywołującym.

Odpowiedz:

> Czy dla tej metody lepsze byłoby wcześniejsze sprawdzenie `b == 0`, czy łapanie `ArithmeticException`?

Uzasadnij odpowiedź.

---

## Zadanie 3 – `checkAge`

Napisz:

```java
public static void checkAge(
        int age
)
```

Metoda ma rzucać:

```java
IllegalArgumentException
```

jeżeli:

```text
age < 18
```

Przetestuj kilka wartości.

---

## Zadanie 4 – checked exception

Utwórz:

```text
InvalidEmailException
```

dziedziczący po:

```java
Exception
```

oraz:

```java
validateEmail(String email)
```

Metoda ma sprawdzać co najmniej:

- `email != null`,
- obecność `@`,
- obecność kropki po `@`.

Jeżeli format jest błędny:

```java
throw new InvalidEmailException(...)
```

Obsłuż wyjątek w `main`.

---

## Zadanie 5 – wyjątek domenowy konta

Utwórz:

```text
InsufficientFundsException
```

jako wyjątek checked.

Klasa:

```text
BankAccount
```

ma posiadać:

```java
withdraw(double amount)
```

Reguły:

- wartość `<= 0` → `IllegalArgumentException`,
- brak środków → `InsufficientFundsException`,
- poprawna kwota → zmniejszenie salda.

Wyjaśnij, dlaczego użyto dwóch różnych typów wyjątków.

---

## Zadanie 6 – kolejność `catch`

Dla:

```java
try {
    ...
}
```

spróbuj utworzyć kolejno:

```java
catch (Exception e)
catch (RuntimeException e)
catch (NumberFormatException e)
```

Sprawdź reakcję kompilatora.

Następnie ustaw poprawną kolejność.

Wyjaśnij dlaczego.

---

## Zadanie 7 – multi-catch

Napisz metodę wykonującą operację, która może zakończyć się:

```text
NumberFormatException
```

lub:

```text
IndexOutOfBoundsException
```

Jeżeli reakcja na oba problemy jest identyczna, wykorzystaj:

```java
catch (
    NumberFormatException
    | IndexOutOfBoundsException exception
)
```

---

## Zadanie 8 – propagacja

Utwórz metody:

```text
methodA()
methodB()
methodC()
```

`methodA()` wywołuje `methodB()`, a `methodB()` wywołuje `methodC()`.

`methodC()` ma rzucić własny:

```text
DataProcessingException
```

Sprawdź:

1. co się stanie bez obsługi,
2. jak wygląda stack trace,
3. co się stanie, jeżeli wyjątek zostanie obsłużony dopiero w `methodA()`.

---

## Zadanie 9 – `finally`

Napisz program:

```java
try {
    ...
} catch (...) {
    ...
} finally {
    ...
}
```

Przetestuj trzy sytuacje:

1. bez wyjątku,
2. z wyjątkiem obsłużonym,
3. z wyjątkiem ponownie rzuconym.

Zapisz kolejność komunikatów.

---

## Zadanie 10 – odczyt pliku

Utwórz plik:

```text
data.txt
```

z kilkoma wierszami.

Napisz metodę:

```java
printFile(String path)
        throws IOException
```

używając:

```java
BufferedReader
```

W `main` obsłuż:

```text
IOException
```

Przetestuj:

- istniejący plik,
- nieistniejący plik.

---

## Zadanie 11 – `try-with-resources`

Przepisz poprzednie zadanie tak, aby:

```java
BufferedReader
```

był tworzony w:

```java
try (...)
```

Nie używaj ręcznego:

```java
reader.close();
```

ani `finally` wyłącznie w celu zamknięcia pliku.

---

## Zadanie 12 – własny `AutoCloseable`

Utwórz:

```text
DatabaseConnection
```

implementujący:

```java
AutoCloseable
```

Konstruktor ma wyświetlać:

```text
Połączenie otwarte.
```

Metoda:

```java
query()
```

ma wyświetlać:

```text
Wykonuję zapytanie.
```

`close()`:

```text
Połączenie zamknięte.
```

Użyj klasy w:

```java
try (...)
```

i sprawdź kolejność komunikatów.

---

## Zadanie 13 – opakowanie wyjątku

Utwórz:

```text
ConfigurationException
```

z konstruktorami:

```java
ConfigurationException(
        String message
)

ConfigurationException(
        String message,
        Throwable cause
)
```

Metoda:

```java
loadConfiguration(...)
```

ma złapać:

```text
IOException
```

i rzucić:

```text
ConfigurationException
```

z zachowaniem przyczyny.

W `main` wyświetl:

```java
exception.getMessage()
exception.getCause()
```

---

## Zadanie 14 – napraw kod

Otrzymujesz:

```java
public static int readNumber(
        String text
) throws Exception {

    try {
        return Integer.parseInt(text);
    } catch (Exception e) {
        return 0;
    }
}
```

Przeanalizuj:

1. Czy `throws Exception` jest potrzebne?
2. Czy łapanie `Exception` jest właściwe?
3. Czy zwracanie `0` przy błędzie nie powoduje utraty informacji?
4. Jak odróżnić poprawnie sparsowane `"0"` od błędnego `"abc"`?

Przebuduj metodę.

---

## Zadanie 15 – nie używaj wyjątku jako pętli

Otrzymujesz:

```java
int i = 0;

while (true) {
    try {
        System.out.println(
                values[i]
        );

        i++;
    } catch (
        ArrayIndexOutOfBoundsException e
    ) {
        break;
    }
}
```

Przepisz kod bez używania wyjątków jako mechanizmu sterującego pętlą.

---

## Zadanie 16 – system rezerwacji

Utwórz:

```text
Seat
ReservationService
```

oraz własne wyjątki:

```text
SeatAlreadyReservedException
InvalidSeatException
```

`ReservationService.reserve(int seatNumber)` ma:

- zgłosić niepoprawny numer miejsca,
- zgłosić próbę ponownej rezerwacji,
- oznaczyć miejsce jako zajęte w poprawnym przypadku.

Zdecyduj samodzielnie:

> Który wyjątek powinien być checked, a który unchecked?

Uzasadnij wybór.

---

## Zadanie 17 – refaktoryzacja

Otrzymujesz:

```java
public void saveUser(
        User user
) {
    try {
        if (user == null) {
            throw new Exception();
        }

        if (user.getName() == null) {
            throw new Exception();
        }

        database.save(user);

    } catch (Exception e) {
        System.out.println("Błąd");
    }
}
```

Przebuduj kod.

W szczególności:

- nie używaj `Exception` do każdego problemu,
- zastosuj konkretne wyjątki,
- nie ukrywaj błędu pustym/ogólnym komunikatem,
- zdecyduj, które problemy powinny być wykrywane przed operacją zapisu.

---

# **Zadanie dodatkowe – mini-system bankowy**

Zaprojektuj:

```text
BankAccount
TransferService
```

oraz wyjątki:

```text
InvalidAmountException
InsufficientFundsException
SameAccountTransferException
```

Metoda:

```java
transfer(
        BankAccount source,
        BankAccount destination,
        double amount
)
```

powinna:

1. zweryfikować argumenty,
2. sprawdzić kwotę,
3. sprawdzić saldo,
4. uniemożliwić przelew na to samo konto,
5. wykonać transfer.

Wymagania:

- nie używaj ogólnego `Exception`,
- zaprojektuj sensowną hierarchię własnych wyjątków,
- zdecyduj, które wyjątki będą checked, a które unchecked,
- wykorzystaj `cause`, jeśli dodasz dodatkową warstwę usług,
- napisz kod obsługujący każdy problem na odpowiednim poziomie.

Na końcu uzasadnij decyzje projektowe.

---

# **Dobre praktyki – podsumowanie**

### Preferuj konkretne wyjątki

Zamiast:

```java
throw new Exception();
```

stosuj:

```java
throw new InsufficientFundsException(
        "Brak środków."
);
```

### Nie ukrywaj błędów

Unikaj:

```java
catch (Exception e) {
}
```

### Nie łap problemu zbyt wcześnie

Obsługuj wyjątek tam, gdzie masz wystarczający kontekst, aby sensownie na niego zareagować.

### Nie używaj wyjątków jako zwykłej logiki sterującej

Najpierw stosuj normalne warunki i pętle.

### Dla zasobów preferuj `try-with-resources`

Jeżeli obiekt implementuje:

```java
AutoCloseable
```

zwykle powinien być używany w:

```java
try (...)
```

### Zachowuj pierwotną przyczynę

Przy zmianie typu wyjątku:

```java
throw new MyException(
        "Dodatkowy kontekst",
        originalException
);
```

---

# **Po zajęciach**

Po laboratorium należy potrafić wyjaśnić różnicę pomiędzy:

```text
Throwable
Error
Exception
RuntimeException
```

oraz:

```text
checked exception
unchecked exception
```

Należy rozróżniać:

```java
throw
```

od:

```java
throws
```

oraz umieć samodzielnie wykorzystać:

```text
try
catch
finally
try-with-resources
AutoCloseable
```

Należy również rozumieć, dlaczego poniższy kod jest zazwyczaj złą praktyką:

```java
try {
    ...
} catch (Exception exception) {
}
```

Kolejne laboratorium będzie poświęcone **typom i metodom generycznym, ograniczeniom typów, kolekcjom generycznym oraz iteratorom**.
