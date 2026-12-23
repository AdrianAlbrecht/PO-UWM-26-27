# **Programowanie Obiektowe – Java (2026Z)**

## **Lab 10: Wyrażenia lambda, interfejsy funkcyjne, referencje do metod i Stream API**

---

## 1. Cel zajęć

Celem laboratorium jest poznanie mechanizmów umożliwiających przekazywanie zachowania jako wartości oraz funkcyjnego przetwarzania danych w języku Java.

Podczas zajęć omówione zostaną:

- interfejsy funkcyjne,
- adnotacja `@FunctionalInterface`,
- wyrażenia lambda,
- przekazywanie zachowania jako argumentu,
- standardowe interfejsy funkcyjne:
    - `Predicate<T>`,
    - `Function<T,R>`,
    - `Consumer<T>`,
    - `Supplier<T>`,
    - `UnaryOperator<T>`,
    - `BinaryOperator<T>`,
- `Comparator<T>` i lambdy,
- przechwytywanie zmiennych lokalnych,
- `this` w lambdzie,
- referencje do metod,
- referencje do konstruktorów,
- tworzenie strumieni,
- operacje pośrednie i terminalne,
- leniwe wykonywanie,
- `filter`,
- `map`,
- `flatMap`,
- `distinct`,
- `sorted`,
- `limit`,
- `skip`,
- `count`,
- `findFirst`,
- `anyMatch`, `allMatch`, `noneMatch`,
- `min`, `max`,
- `reduce`,
- `toList`,
- `collect`,
- podstawowe kolektory.

Po zakończeniu zajęć osoba studencka powinna:

- rozumieć, czym jest interfejs funkcyjny,
- potrafić zastąpić prostą klasę anonimową lambdą,
- potrafić przekazać zachowanie do metody,
- dobrać podstawowy standardowy interfejs funkcyjny,
- potrafić zastosować referencję do metody,
- tworzyć i przetwarzać strumienie,
- rozróżniać operacje pośrednie i terminalne,
- rozumieć leniwe wykonywanie,
- wiedzieć, że strumień jest jednorazowy,
- potrafić przekształcić prosty kod imperatywny na Stream API,
- unikać niepotrzebnych efektów ubocznych w strumieniach.

---

# 2. Od klasy anonimowej do lambdy

Na Lab 7 tworzyliśmy klasy anonimowe:

```java
public interface ClickListener {

    void onClick();
}
```

Implementacja:

```java
ClickListener listener =
        new ClickListener() {

            @Override
            public void onClick() {
                System.out.println(
                        "Kliknięto."
                );
            }
        };
```

Kod działa, ale dla jednego prostego zachowania zawiera dużo składni.

Jeżeli interfejs posiada dokładnie jedną metodę abstrakcyjną, możemy często zastosować **wyrażenie lambda**:

```java
ClickListener listener =
        () -> System.out.println(
                "Kliknięto."
        );
```

---

# 3. Interfejs funkcyjny

**Interfejs funkcyjny** posiada dokładnie **jedną metodę abstrakcyjną**.

Przykład:

```java
@FunctionalInterface
public interface Operation {

    int calculate(
            int a,
            int b
    );
}
```

Lambda:

```java
Operation addition =
        (a, b) -> a + b;
```

Wywołanie:

```java
int result =
        addition.calculate(
                2,
                3
        );
```

---

# 4. `@FunctionalInterface`

Adnotacja:

```java
@FunctionalInterface
```

nie jest wymagana, aby interfejs był funkcyjny.

Jest jednak użyteczna, ponieważ kompilator sprawdza naszą intencję.

Poprawnie:

```java
@FunctionalInterface
public interface Printer {

    void print(String text);
}
```

Niepoprawnie:

```java
@FunctionalInterface
public interface Broken {

    void first();

    void second();
}
```

Kompilator zgłosi błąd, ponieważ interfejs posiada dwie metody abstrakcyjne.

---

# 5. Czy `default` psuje interfejs funkcyjny?

Nie.

```java
@FunctionalInterface
public interface Printer {

    void print(String text);

    default void printHeader() {
        System.out.println(
                "=== HEADER ==="
        );
    }
}
```

Interfejs nadal posiada dokładnie jedną metodę abstrakcyjną:

```java
print(...)
```

Metody `default`, `static` i `private` nie zwiększają liczby metod abstrakcyjnych.

---

# 6. Lambda nie ma samodzielnego typu

Wyrażenie:

```java
(a, b) -> a + b
```

nie posiada samodzielnego typu bez kontekstu.

To kontekst określa, jaki interfejs funkcyjny reprezentuje lambda.

Przykład:

```java
Operation addition =
        (a, b) -> a + b;
```

Typem zmiennej jest:

```text
Operation
```

Lambda dostarcza implementację jego jedynej metody abstrakcyjnej.

---

# 7. Składnia lambdy

Ogólny zapis:

```text
(parametry) -> wyrażenie
```

albo:

```text
(parametry) -> {
    instrukcje
}
```

---

## 7.1. Bez parametrów

```java
() -> System.out.println(
        "Start"
)
```

---

## 7.2. Jeden parametr

```java
text -> System.out.println(text)
```

Nawiasy są opcjonalne dla jednego parametru bez jawnie podanego typu.

Można również:

```java
(String text) ->
        System.out.println(text)
```

---

## 7.3. Kilka parametrów

```java
(a, b) -> a + b
```

---

## 7.4. Kilka instrukcji

```java
(a, b) -> {
    int result = a + b;

    System.out.println(
            "Wynik: " + result
    );

    return result;
}
```

Jeżeli ciało jest blokiem i metoda interfejsu zwraca wartość, trzeba jawnie użyć:

```java
return
```

---

# 8. Inferencja typów

Kompilator zna sygnaturę metody interfejsu.

Dla:

```java
Operation operation =
        (a, b) -> a + b;
```

wie, że:

```text
a -> int
b -> int
wynik -> int
```

Nie musimy pisać:

```java
(int a, int b) -> a + b
```

---

# 9. Lambda jako zachowanie

Jedna z najważniejszych zmian sposobu myślenia:

> Zachowanie można przekazać do metody jako argument.

Przykład:

```java
public static int calculate(
        int a,
        int b,
        Operation operation
) {
    return operation.calculate(
            a,
            b
    );
}
```

Użycie:

```java
int sum =
        calculate(
                10,
                5,
                (a, b) -> a + b
        );

int product =
        calculate(
                10,
                5,
                (a, b) -> a * b
        );
```

Metoda:

```java
calculate(...)
```

nie musi wiedzieć, jakie konkretne działanie otrzyma.

---

# 10. Standardowe interfejsy funkcyjne

Java zawiera wiele gotowych interfejsów funkcyjnych w:

```java
java.util.function
```

Najważniejsze:

```text
Predicate<T>
Function<T,R>
Consumer<T>
Supplier<T>
UnaryOperator<T>
BinaryOperator<T>
```

Dzięki temu często nie trzeba tworzyć własnego interfejsu.

---

# 11. `Predicate<T>`

Reprezentuje warunek:

```text
T -> boolean
```

Metoda:

```java
boolean test(T value)
```

Przykład:

```java
Predicate<String> longName =
        text -> text.length() > 5;
```

Użycie:

```java
System.out.println(
        longName.test(
                "Adrian"
        )
);
```

---

## 11.1. Łączenie predykatów

`Predicate` posiada między innymi:

```java
and(...)
or(...)
negate()
```

Przykład:

```java
Predicate<Integer> positive =
        value -> value > 0;

Predicate<Integer> even =
        value -> value % 2 == 0;

Predicate<Integer> positiveEven =
        positive.and(even);
```

---

# 12. `Function<T,R>`

Reprezentuje transformację:

```text
T -> R
```

Metoda:

```java
R apply(T value)
```

Przykład:

```java
Function<String, Integer> length =
        text -> text.length();
```

Użycie:

```java
int result =
        length.apply(
                "Java"
        );
```

---

## 12.1. `andThen` i `compose`

```java
Function<String, String> trim =
        String::trim;

Function<String, Integer> length =
        String::length;

Function<String, Integer> trimmedLength =
        trim.andThen(length);
```

Dla:

```java
trimmedLength.apply(
        "  Java  "
)
```

najpierw wykonane jest:

```text
trim
```

a następnie:

```text
length
```

---

# 13. `Consumer<T>`

Reprezentuje operację:

```text
T -> void
```

Metoda:

```java
void accept(T value)
```

Przykład:

```java
Consumer<String> printer =
        text -> System.out.println(text);
```

Użycie:

```java
printer.accept("Java");
```

---

# 14. `Supplier<T>`

Reprezentuje dostawcę wartości:

```text
() -> T
```

Metoda:

```java
T get()
```

Przykład:

```java
Supplier<String> supplier =
        () -> "Nowa wartość";
```

Użycie:

```java
String value =
        supplier.get();
```

---

# 15. `UnaryOperator<T>`

Specjalizacja `Function<T,T>`:

```text
T -> T
```

Przykład:

```java
UnaryOperator<Integer> square =
        value -> value * value;
```

---

# 16. `BinaryOperator<T>`

Specjalizacja funkcji:

```text
(T, T) -> T
```

Przykład:

```java
BinaryOperator<Integer> sum =
        (a, b) -> a + b;
```

---


# 17. `Comparator<T>` jako interfejs funkcyjny

Interfejs `Comparator<T>` pozwala określić sposób porównywania dwóch obiektów tego samego typu.

Posiada jedną metodę abstrakcyjną:

```java
int compare(T first, T second);
```

Metoda `compare()` zwraca:

- **wartość ujemną** – gdy `first` powinien występować przed `second`,
- **0** – gdy obiekty są równoważne pod względem przyjętego kryterium sortowania,
- **wartość dodatnią** – gdy `first` powinien występować po `second`.

Ponieważ `Comparator<T>` jest interfejsem funkcyjnym, możemy implementować go przy użyciu wyrażeń lambda.

---

## 17.1. Przykładowa klasa `Employee`

Utwórzmy klasę reprezentującą pracownika, posiadającą imię, nazwisko, datę zatrudnienia i pensję.

**Employee.java**

```java
import java.time.LocalDate;
import java.util.Locale;

public class Employee {

    private String firstName;
    private String lastName;
    private LocalDate hireDate;
    private double salary;

    public Employee(
            String firstName,
            String lastName,
            LocalDate hireDate,
            double salary
    ) {
        this.firstName = firstName;
        this.lastName = lastName;
        this.hireDate = hireDate;
        this.salary = salary;
    }

    public String getFirstName() {
        return this.firstName;
    }

    public String getLastName() {
        return this.lastName;
    }

    public LocalDate getHireDate() {
        return this.hireDate;
    }

    public double getSalary() {
        return this.salary;
    }

    @Override
    public String toString() {
        return this.firstName + " "
                + this.lastName + " | "
                + this.hireDate + " | "
                + String.format(
                        Locale.US,
                        "%.2f",
                        this.salary
                )
                + " zł";
    }
}
```

## 17.2. Tworzenie listy pracowników

W metodzie `main` utwórzmy listę kilku pracowników.

**Main.java**

```java
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class Main {

    public static void main(String[] args) {

        List<Employee> employees =
                new ArrayList<>();

        employees.add(new Employee(
                "Jan",
                "Kowalski",
                LocalDate.of(2022, 5, 10),
                6000
        ));

        employees.add(new Employee(
                "Anna",
                "Nowak",
                LocalDate.of(2020, 3, 15),
                8500
        ));

        employees.add(new Employee(
                "Piotr",
                "Kowalski",
                LocalDate.of(2023, 9, 1),
                5500
        ));

        employees.add(new Employee(
                "Maria",
                "Wiśniewska",
                LocalDate.of(2021, 1, 20),
                7000
        ));

        // Tutaj będziemy sortować pracowników.
    }
}
```

Na tej samej liście będziemy wykonywać różne rodzaje sortowania, wykorzystując interfejs `Comparator<Employee>`.

---

## 17.3. Sortowanie według pensji

Chcemy posortować pracowników od najmniejszej do największej pensji.

Tworzymy komparator:

```java
Comparator<Employee> bySalary =
        (first, second) -> Double.compare(
                first.getSalary(),
                second.getSalary()
        );
```

W metodzie `compare()`:

- `first` oznacza pierwszego porównywanego pracownika,
- `second` oznacza drugiego porównywanego pracownika,
- `Double.compare()` porównuje ich pensje.

Następnie sortujemy listę:

```java
employees.sort(bySalary);

employees.forEach(System.out::println);
```

Wynik:

```text
Piotr Kowalski | 2023-09-01 | 5500.00 zł
Jan Kowalski | 2022-05-10 | 6000.00 zł
Maria Wiśniewska | 2021-01-20 | 7000.00 zł
Anna Nowak | 2020-03-15 | 8500.00 zł
```

**Co się stanie, jeżeli zamienimy kolejność argumentów?**

```java
Comparator<Employee> bySalaryDescending =
        (first, second) -> Double.compare(
                second.getSalary(),
                first.getSalary()
        );
```

Otrzymamy sortowanie malejące – od największej do najmniejszej pensji.

---

## 17.4. Sortowanie według daty zatrudnienia

Chcemy wyświetlić pracowników od najwcześniej zatrudnionego.

```java
Comparator<Employee> byHireDate =
        (first, second) -> first.getHireDate()
                .compareTo(second.getHireDate());

employees.sort(byHireDate);

employees.forEach(System.out::println);
```

Wynik:

```text
Anna Nowak | 2020-03-15 | 8500.00 zł
Maria Wiśniewska | 2021-01-20 | 7000.00 zł
Jan Kowalski | 2022-05-10 | 6000.00 zł
Piotr Kowalski | 2023-09-01 | 5500.00 zł
```

Wykorzystujemy metodę `compareTo()` klasy `LocalDate`, która pozwala porównywać daty chronologicznie.

---

## 17.5. Sortowanie według nazwiska

Chcemy posortować pracowników alfabetycznie według nazwisk.

```java
Comparator<Employee> byLastName =
        (first, second) -> first.getLastName()
                .compareTo(second.getLastName());

employees.sort(byLastName);

employees.forEach(System.out::println);
```

Metoda `compareTo()` klasy `String` porównuje napisy leksykograficznie.

Zwróć uwagę, że dwóch pracowników ma nazwisko `Kowalski`.

Dla tej pary komparator zwróci `0`, ponieważ porównujemy wyłącznie nazwiska.

Nie oznacza to, że pracownicy są tym samym obiektem lub że wszystkie ich pola mają jednakowe wartości.

---

## 17.6. Sortowanie według kilku kryteriów

Co jednak, jeżeli chcemy sortować pracowników najpierw według nazwiska, a następnie według imienia?

Możemy zastosować dwa porównania.

```java
Comparator<Employee> byFullName =
        (first, second) -> {

            int result = first.getLastName()
                    .compareTo(second.getLastName());

            if (result != 0) {
                return result;
            }

            return first.getFirstName()
                    .compareTo(second.getFirstName());
        };

employees.sort(byFullName);

employees.forEach(System.out::println);
```

**Jak działa ten komparator?**

1. Najpierw porównuje nazwiska.
2. Jeżeli nazwiska są różne, zwraca wynik pierwszego porównania.
3. Jeżeli nazwiska są takie same, porównuje imiona.

Wynik:

```text
Jan Kowalski | 2022-05-10 | 6000.00 zł
Piotr Kowalski | 2023-09-01 | 5500.00 zł
Anna Nowak | 2020-03-15 | 8500.00 zł
Maria Wiśniewska | 2021-01-20 | 7000.00 zł
```

---

## 17.7. `Comparator.comparing()` i `thenComparing()`

Java udostępnia gotowe metody pozwalające uprościć tworzenie komparatorów.

Zamiast:

```java
Comparator<Employee> byLastName =
        (first, second) -> first.getLastName()
                .compareTo(second.getLastName());
```

możemy napisać:

```java
Comparator<Employee> byLastName =
        Comparator.comparing(
                Employee::getLastName
        );
```

Metoda `Comparator.comparing()` tworzy komparator na podstawie wskazanej właściwości obiektu.

Podobnie możemy zapisać sortowanie według dwóch kryteriów:

```java
Comparator<Employee> byFullName =
        Comparator.comparing(Employee::getLastName)
                .thenComparing(Employee::getFirstName);
```

Metoda `thenComparing()` określa dodatkowe kryterium wykorzystywane wtedy, gdy poprzednie porównanie zwróciło `0`.

Możemy również sortować według pensji:

```java
Comparator<Employee> bySalary =
        Comparator.comparingDouble(
                Employee::getSalary
        );
```

A następnie odwrócić kolejność:

```java
employees.sort(bySalary.reversed());
```

---

## 17.8. Podsumowanie

Najważniejsze elementy:

| Element | Zastosowanie |
|---|---|
| `Comparator<T>` | Interfejs określający sposób porównywania obiektów |
| `compare(first, second)` | Porównanie dwóch obiektów |
| `Double.compare(a, b)` | Porównywanie wartości `double` |
| `String.compareTo()` | Porównywanie napisów |
| `LocalDate.compareTo()` | Porównywanie dat |
| `Comparator.comparing()` | Tworzenie komparatora na podstawie wskazanej właściwości |
| `thenComparing()` | Dodawanie kolejnego kryterium porównania |
| `reversed()` | Odwracanie kolejności sortowania |
| `List.sort()` | Sortowanie listy przy użyciu komparatora |

**Wniosek:** `Comparator<T>` pozwala definiować różne sposoby sortowania tych samych obiektów bez konieczności modyfikowania ich klas.

W przeciwieństwie do `Comparable<T>`, który definiuje naturalny porządek obiektów, `Comparator<T>` umożliwia tworzenie wielu niezależnych kryteriów porównywania.


# 18. Nie odejmuj bezmyślnie w komparatorze

Kod:

```java
(a, b) -> a - b
```

może prowadzić do przepełnienia dla dużych wartości.

Lepsze:

```java
Integer.compare(a, b)
```

Dla obiektów warto korzystać również z metod:

```java
Comparator.comparing(...)
Comparator.comparingInt(...)
Comparator.thenComparing(...)
Comparator.reversed()
```

---

# 19. `Comparator.comparing`

Załóżmy:

```java
class Student {

    private String name;
    private int points;

    // gettery
}
```

Sortowanie po punktach:

```java
students.sort(
        Comparator.comparingInt(
                Student::getPoints
        )
);
```

Po nazwie:

```java
students.sort(
        Comparator.comparing(
                Student::getName
        )
);
```

Po punktach malejąco:

```java
students.sort(
        Comparator
                .comparingInt(
                        Student::getPoints
                )
                .reversed()
);
```

---

# 20. Zmienne lokalne i lambda

Lambda może korzystać ze zmiennej lokalnej, jeżeli jest:

```text
final
```

lub:

```text
effectively final
```

Przykład:

```java
int minimumLength = 5;

Predicate<String> predicate =
        text ->
                text.length()
                >= minimumLength;
```

To działa, jeżeli później nie wykonamy:

```java
minimumLength = 10;
```

---

# 21. Dlaczego effectively final?

Zmienna lokalna żyje zwykle na stosie konkretnego wywołania metody.

Lambda może żyć dłużej niż to wywołanie.

Java przechwytuje więc wartość w sposób wymagający, aby lokalna zmienna nie była później swobodnie modyfikowana.

Ta sama reguła pojawiła się już przy klasach lokalnych i anonimowych.

---

# 22. `this` w lambdzie

To bardzo ważna różnica pomiędzy lambdą a klasą anonimową.

W klasie anonimowej:

```java
this
```

oznacza obiekt **klasy anonimowej**.

W lambdzie:

```java
this
```

oznacza `this` z **otaczającego kontekstu**.

Przykład:

```java
public class Counter {

    private int value = 10;

    public Runnable createTask() {
        return () ->
                System.out.println(
                        this.value
                );
    }
}
```

`this` oznacza tutaj obiekt:

```text
Counter
```

Lambda nie tworzy własnego znaczenia `this`.

---

# 23. Lambda a klasa anonimowa

| Cecha | Klasa anonimowa | Lambda |
|---|---|---|
| Wymaga interfejsu funkcyjnego | ❌ | ✅ |
| Może rozszerzać klasę abstrakcyjną | ✅ | ❌ |
| Może posiadać własne pola | ✅ | ❌ jako osobny obiektowy stan |
| `this` | klasa anonimowa | kontekst zewnętrzny |
| Składnia | rozbudowana | krótka |
| Typowe użycie | bardziej złożona jednorazowa implementacja | pojedyncze zachowanie |

---

# 24. Referencje do metod

Jeżeli lambda jedynie wywołuje istniejącą metodę, można często użyć **referencji do metody**.

Lambda:

```java
text -> System.out.println(text)
```

Referencja:

```java
System.out::println
```

Obie mogą pasować np. do:

```java
Consumer<String>
```

---

# 25. Referencja do metody statycznej

Lambda:

```java
text -> Integer.parseInt(text)
```

Referencja:

```java
Integer::parseInt
```

Przykład:

```java
Function<String, Integer> parser =
        Integer::parseInt;
```

---

# 26. Referencja do metody konkretnego obiektu

```java
Consumer<String> printer =
        System.out::println;
```

Obiekt:

```java
System.out
```

już istnieje.

Referencja wskazuje jego metodę:

```java
println
```

---

# 27. Referencja do metody instancyjnej typu

Przykład:

```java
Function<String, Integer> length =
        String::length;
```

Pierwszy argument funkcji staje się obiektem, na którym wywoływana jest metoda.

Dla:

```java
length.apply("Java")
```

logicznie wykonywane jest:

```java
"Java".length()
```

---

# 28. Referencja z dwoma argumentami

Przykład:

```java
BiPredicate<String, String> same =
        String::equals;
```

Odpowiada lambdzie:

```java
(first, second) ->
        first.equals(second)
```

Pierwszy argument jest odbiorcą wywołania metody.

---

# 29. Referencja do konstruktora

Lambda:

```java
() -> new ArrayList<String>()
```

Referencja:

```java
ArrayList<String>::new
```

Przykład:

```java
Supplier<List<String>> listFactory =
        ArrayList::new;
```

---

# 30. Kiedy używać referencji do metody?

Referencja jest dobrym wyborem, gdy:

- lambda wyłącznie deleguje do istniejącej metody,
- zapis jest jednoznaczny,
- kod staje się czytelniejszy.

Nie warto jej używać na siłę.

Jeżeli:

```java
student -> student.getPoints() * 2
```

jest jasne, nie musimy tworzyć sztucznej metody tylko po to, aby móc użyć `::`.

---

# 31. Stream API

Strumień:

```java
Stream<T>
```

reprezentuje **potok przetwarzania elementów**.

Strumień:

- nie jest kolekcją,
- nie przechowuje danych jak `List`,
- pobiera dane ze źródła,
- umożliwia deklaratywne przetwarzanie,
- jest zazwyczaj jednorazowy,
- wykorzystuje operacje pośrednie i terminalne.

---

# 32. Kolekcja a strumień

Kolekcja odpowiada na pytanie:

> **Jak przechowujemy dane?**

Strumień:

> **Jak chcemy je przetworzyć?**

Przykład:

```java
List<Integer> values =
        List.of(
                1,
                2,
                3,
                4,
                5
        );
```

Kolekcja przechowuje elementy.

Strumień:

```java
values.stream()
```

tworzy potok przetwarzania tych danych.

---

# 33. Tworzenie strumienia z kolekcji

```java
Stream<String> stream =
        names.stream();
```

Najczęściej nie przechowujemy jednak strumienia w osobnej zmiennej, tylko od razu budujemy potok:

```java
names.stream()
        .filter(...)
        .map(...)
        .toList();
```

---

# 34. Strumień z tablicy

```java
String[] values = {
        "A",
        "B",
        "C"
};

Stream<String> stream =
        Arrays.stream(values);
```

---

# 35. `Stream.of`

```java
Stream<Integer> stream =
        Stream.of(
                1,
                2,
                3,
                4
        );
```

---

# 36. Strumienie nieskończone

Można utworzyć:

```java
Stream.iterate(
        1,
        value -> value + 1
)
```

Taki strumień może produkować elementy bez końca.

Dlatego trzeba ograniczyć przetwarzanie:

```java
Stream.iterate(
        1,
        value -> value + 1
)
        .limit(5)
        .forEach(
                System.out::println
        );
```

---

# 37. Operacje pośrednie

Operacje pośrednie (*intermediate*):

- zwracają kolejny strumień,
- zazwyczaj są leniwe,
- budują potok operacji.

Przykłady:

```text
filter
map
flatMap
distinct
sorted
limit
skip
peek
```

---

# 38. Operacje terminalne

Operacja terminalna:

- uruchamia przetwarzanie,
- zwraca wynik albo efekt końcowy,
- kończy użycie danego strumienia.

Przykłady:

```text
forEach
count
findFirst
min
max
reduce
toList
collect
anyMatch
allMatch
noneMatch
```

---

# 39. `filter`

`filter` oczekuje:

```java
Predicate<T>
```

Przykład:

```java
List<Integer> even =
        values.stream()
                .filter(
                        value ->
                                value % 2 == 0
                )
                .toList();
```

`filter`:

- nie zmienia typu elementu,
- decyduje, które elementy przechodzą dalej.

---

# 40. `map`

`map` oczekuje:

```java
Function<T,R>
```

i może zmienić typ elementów.

Przykład:

```java
List<Integer> lengths =
        names.stream()
                .map(
                        String::length
                )
                .toList();
```

Źródło:

```text
Stream<String>
```

po `map`:

```text
Stream<Integer>
```

---

# 41. `filter` vs `map`

### `filter`

```text
T -> boolean
```

odrzuca lub zachowuje element.

### `map`

```text
T -> R
```

zamienia element w inną wartość.

Przykład:

```java
names.stream()
        .filter(
                name ->
                        name.length() >= 4
        )
        .map(
                String::toUpperCase
        )
        .toList();
```

---

# 42. `flatMap`

`map` może utworzyć zagnieżdżoną strukturę.

Załóżmy:

```java
List<List<String>> groups
```

Jeżeli chcemy uzyskać jeden strumień wszystkich elementów:

```java
List<String> all =
        groups.stream()
                .flatMap(
                        List::stream
                )
                .toList();
```

`flatMap` spłaszcza wiele strumieni do jednego.

---

# 43. `distinct`

Usuwa powtarzające się elementy zgodnie z:

```java
equals()
hashCode()
```

Przykład:

```java
List<String> unique =
        names.stream()
                .distinct()
                .toList();
```

---

# 44. `sorted`

Naturalne sortowanie:

```java
names.stream()
        .sorted()
        .toList();
```

Z komparatorem:

```java
names.stream()
        .sorted(
                Comparator.comparingInt(
                        String::length
                )
        )
        .toList();
```

---

# 45. `limit`

Ogranicza liczbę elementów:

```java
values.stream()
        .limit(3)
        .toList();
```

---

# 46. `skip`

Pomija określoną liczbę pierwszych elementów:

```java
values.stream()
        .skip(3)
        .toList();
```

---

# 47. Leniwe wykonywanie

Rozważmy:

```java
Stream<Integer> stream =
        values.stream()
                .filter(
                        value -> {
                            System.out.println(
                                    "filter: "
                                    + value
                            );

                            return value > 10;
                        }
                )
                .map(
                        value -> {
                            System.out.println(
                                    "map: "
                                    + value
                            );

                            return value * 2;
                        }
                );
```

Na tym etapie nie ma jeszcze operacji terminalnej.

Zwykle **żaden element nie zostanie przetworzony**.

Dopiero:

```java
stream.findFirst();
```

uruchamia potok.

---

# 48. Przetwarzanie element po elemencie

Strumień nie musi wykonywać:

```text
filter dla wszystkich
potem map dla wszystkich
```

Może przetwarzać:

```text
element 1 -> filter -> map
element 2 -> filter -> map
...
```

Dzięki temu operacja krótkiego spięcia:

```java
findFirst()
```

może zatrzymać pracę, gdy wynik zostanie znaleziony.

---

# 49. Short-circuit

Przykłady operacji mogących zakończyć przetwarzanie przed odwiedzeniem wszystkich elementów:

```text
findFirst
anyMatch
allMatch
noneMatch
limit
```

Przykład:

```java
boolean found =
        values.stream()
                .anyMatch(
                        value ->
                                value > 100
                );
```

Jeżeli pasujący element zostanie znaleziony, dalsze elementy mogą nie być sprawdzane.

---

# 50. Strumień jest jednorazowy

Niepoprawnie:

```java
Stream<String> stream =
        names.stream();

long count =
        stream.count();

// stream.forEach(...);
```

Po operacji terminalnej strumień jest zużyty.

Ponowne użycie może zakończyć się:

```text
IllegalStateException
```

Jeżeli potrzebujemy ponownie przetworzyć źródło:

```java
names.stream()
```

tworzymy nowy strumień.

---

# 51. `count`

```java
long count =
        names.stream()
                .filter(
                        name ->
                                name.startsWith("A")
                )
                .count();
```

---

# 52. `findFirst`

```java
Optional<String> first =
        names.stream()
                .filter(
                        name ->
                                name.length() > 5
                )
                .findFirst();
```

Wynikiem jest:

```java
Optional<String>
```

ponieważ element może nie istnieć.

---

# 53. `Optional` – minimum potrzebne do Stream API

Na tym etapie wystarczy znać podstawowe operacje:

```java
isPresent()
isEmpty()
orElse(...)
orElseThrow(...)
ifPresent(...)
```

Przykład:

```java
String result =
        names.stream()
                .filter(
                        name ->
                                name.length() > 5
                )
                .findFirst()
                .orElse(
                        "Brak"
                );
```

---

# 54. `anyMatch`, `allMatch`, `noneMatch`

```java
boolean anyAdult =
        ages.stream()
                .anyMatch(
                        age -> age >= 18
                );
```

```java
boolean allPositive =
        values.stream()
                .allMatch(
                        value -> value > 0
                );
```

```java
boolean noneEmpty =
        names.stream()
                .noneMatch(
                        String::isBlank
                );
```

---

# 55. `min` i `max`

Wymagają komparatora:

```java
Optional<Integer> max =
        values.stream()
                .max(
                        Integer::compare
                );
```

Dla studentów:

```java
Optional<Student> best =
        students.stream()
                .max(
                        Comparator.comparingInt(
                                Student::getPoints
                        )
                );
```

---

# 56. `reduce`

`reduce` łączy wiele elementów w jeden wynik.

Suma:

```java
int sum =
        values.stream()
                .reduce(
                        0,
                        Integer::sum
                );
```

Można czytać:

```text
zacznij od 0
i kolejno połącz wszystkie elementy przez Integer::sum
```

---

## 56.1. `reduce` bez wartości początkowej

```java
Optional<Integer> sum =
        values.stream()
                .reduce(
                        Integer::sum
                );
```

Wynikiem jest `Optional`, ponieważ pusty strumień nie ma wartości do zredukowania.

---

# 57. `toList()`

Współczesna Java pozwala:

```java
List<String> result =
        names.stream()
                .filter(...)
                .toList();
```

Ważne:

> Lista zwracana przez `Stream.toList()` jest niemodyfikowalna.

Dlatego:

```java
// result.add("X");
```

spowoduje:

```text
UnsupportedOperationException
```

Jeżeli potrzebujemy modyfikowalnej `ArrayList`:

```java
List<String> result =
        names.stream()
                .filter(...)
                .collect(
                        Collectors.toCollection(
                                ArrayList::new
                        )
                );
```

---

# 58. `collect`

`collect` służy do mutowalnej redukcji i budowania struktur wynikowych.

Przykłady:

```java
Collectors.toList()
Collectors.toSet()
Collectors.toMap(...)
Collectors.joining(...)
Collectors.groupingBy(...)
```

---

# 59. `Collectors.toSet`

```java
Set<String> unique =
        names.stream()
                .map(
                        String::toLowerCase
                )
                .collect(
                        Collectors.toSet()
                );
```

---

# 60. `Collectors.joining`

```java
String joined =
        names.stream()
                .collect(
                        Collectors.joining(
                                ", "
                        )
                );
```

Wynik:

```text
Anna, Jan, Maria
```

---

# 61. `Collectors.toMap`

Załóżmy:

```java
List<Student> students
```

Mapa:

```text
albumNumber -> Student
```

```java
Map<Integer, Student> byAlbum =
        students.stream()
                .collect(
                        Collectors.toMap(
                                Student::getAlbumNumber,
                                Function.identity()
                        )
                );
```

Jeżeli klucze mogą się powtarzać, trzeba podać sposób rozwiązania konfliktu.

---

# 62. `groupingBy`

Grupowanie:

```java
Map<String, List<Student>> byGroup =
        students.stream()
                .collect(
                        Collectors.groupingBy(
                                Student::getGroup
                        )
                );
```

To bardzo przydatny przykład operacji, która bez Stream API wymagałaby ręcznego budowania mapy list.

---

# 63. Podejście imperatywne vs Stream API

Imperatywnie:

```java
List<String> result =
        new ArrayList<>();

for (String name : names) {
    if (
        name.length() >= 4
    ) {
        result.add(
                name.toUpperCase()
        );
    }
}
```

Funkcyjnie:

```java
List<String> result =
        names.stream()
                .filter(
                        name ->
                                name.length() >= 4
                )
                .map(
                        String::toUpperCase
                )
                .toList();
```

Żadna forma nie jest automatycznie „zawsze lepsza”.

Stream API jest szczególnie wygodne, gdy kod opisuje **potok transformacji danych**.

---

# 64. Efekty uboczne

Niepożądany przykład:

```java
List<String> result =
        new ArrayList<>();

names.stream()
        .filter(...)
        .forEach(
                result::add
        );
```

Strumień modyfikuje zewnętrzną kolekcję.

Czytelniej:

```java
List<String> result =
        names.stream()
                .filter(...)
                .toList();
```

Preferujemy, aby operacje takie jak:

```text
filter
map
sorted
```

były możliwie wolne od efektów ubocznych.

---

# 65. `peek`

`peek` jest operacją pośrednią:

```java
values.stream()
        .peek(
                value ->
                        System.out.println(
                                "Przed: "
                                + value
                        )
        )
        .map(...)
        .toList();
```

Może być pomocna do diagnostyki potoku.

Nie należy wykorzystywać jej jako głównego sposobu realizowania logiki biznesowej przez efekty uboczne.

---

# 66. `map` nie modyfikuje obiektu automatycznie

Przykład:

```java
List<String> upper =
        names.stream()
                .map(
                        String::toUpperCase
                )
                .toList();
```

Oryginalna lista:

```java
names
```

pozostaje bez zmian.

Strumień zwraca nowy wynik.

---

# 67. Kolejność operacji ma znaczenie

Porównaj:

```java
values.stream()
        .map(expensiveOperation)
        .filter(predicate)
        .toList();
```

z:

```java
values.stream()
        .filter(predicate)
        .map(expensiveOperation)
        .toList();
```

Jeżeli filtr może wcześniej odrzucić dużo elementów, druga wersja może wykonać mniej kosztownych transformacji.

Projektując potok, warto myśleć o:

- czytelności,
- liczbie przetwarzanych elementów,
- możliwości krótkiego spięcia.

---

# 68. Strumień a modyfikacja źródła

Nie należy modyfikować źródłowej kolekcji w trakcie przetwarzania strumienia w sposób ingerujący w jego strukturę.

Przykład ryzykowny:

```java
names.stream()
        .forEach(
                name ->
                        names.add("X")
        );
```

Potok powinien być traktowany jako operacja nad stabilnym źródłem danych.

---

# 69. Primitive streams

Dla liczb Java posiada wyspecjalizowane strumienie:

```text
IntStream
LongStream
DoubleStream
```

Przykład:

```java
int sum =
        IntStream.rangeClosed(
                1,
                100
        )
                .sum();
```

Pozwalają uniknąć części kosztów boxing/unboxing.

---

# 70. `mapToInt`

Załóżmy:

```java
List<Student> students
```

Średnia punktów:

```java
double average =
        students.stream()
                .mapToInt(
                        Student::getPoints
                )
                .average()
                .orElse(0.0);
```

`mapToInt` tworzy:

```text
IntStream
```

który posiada między innymi:

```text
sum
average
min
max
```

---

# 71. Typowe błędy

## 71.1. Interfejs z dwiema metodami abstrakcyjnymi

Nie można użyć go jako celu lambdy.

---

## 71.2. Modyfikowanie przechwyconej zmiennej

```java
int counter = 0;

// values.forEach(
//     value -> counter++
// );
```

`counter` nie może być modyfikowany w ten sposób jako przechwycona zmienna lokalna.

---

## 71.3. Ponowne użycie strumienia

```java
Stream<String> stream =
        names.stream();

stream.count();

// stream.findFirst();
```

Strumień został już zakończony.

---

## 71.4. Brak operacji terminalnej

```java
names.stream()
        .filter(
                name -> {
                    System.out.println(name);
                    return true;
                }
        );
```

Bez terminalnej operacji potok nie musi zostać wykonany.

---

## 71.5. `map` zamiast `filter`

Niepoprawny sposób myślenia:

> „Chcę wybrać tylko pełnoletnich, więc użyję map.”

Do wyboru elementów służy:

```java
filter
```

---

## 71.6. `filter` zamiast `map`

Jeżeli chcemy:

```text
Student -> String
```

potrzebujemy:

```java
map
```

a nie `filter`.

---

## 71.7. Efekty uboczne w `map`

```java
.map(
    student -> {
        student.setPoints(
                student.getPoints() + 10
        );

        return student;
    }
)
```

Może działać, ale `map` jest wtedy wykorzystywane do modyfikowania istniejącego stanu, co może utrudniać rozumienie kodu.

---

# **Zadania**

## Zadanie 1 – własny interfejs funkcyjny

Utwórz:

```java
@FunctionalInterface
public interface MathOperation {

    double calculate(
            double a,
            double b
    );
}
```

Utwórz lambdy realizujące:

```text
dodawanie
odejmowanie
mnożenie
dzielenie
```

Napisz metodę:

```java
calculate(
        double a,
        double b,
        MathOperation operation
)
```

---

## Zadanie 2 – `Predicate`

Utwórz:

```java
Predicate<String>
```

sprawdzające:

1. czy tekst jest niepusty,
2. czy ma co najmniej 5 znaków,
3. czy zawiera cyfrę.

Połącz je za pomocą:

```java
and(...)
```

w walidator hasła.

---

## Zadanie 3 – `Function`

Utwórz:

```java
Function<String, String> trim
```

oraz:

```java
Function<String, Integer> length
```

Połącz je przez:

```java
andThen(...)
```

tak, aby dla:

```text
"  Java  "
```

otrzymać:

```text
4
```

---

## Zadanie 4 – `Consumer` i `Supplier`

Utwórz:

```java
Supplier<String>
```

generujący tekst:

```text
"Nowe zadanie"
```

oraz:

```java
Consumer<String>
```

wyświetlający:

```text
[LOG] <tekst>
```

Połącz ich użycie w `main`.

---

## Zadanie 5 – sortowanie studentów

Utwórz klasę:

```text
Student
```

z polami:

```text
name
points
```

Utwórz listę studentów.

Posortuj ją kolejno:

1. po punktach rosnąco,
2. po punktach malejąco,
3. po nazwie,
4. po punktach, a przy remisie po nazwie.

Wykorzystaj:

```java
Comparator.comparingInt(...)
Comparator.comparing(...)
thenComparing(...)
reversed()
```

---

## Zadanie 6 – klasa anonimowa → lambda

Przepisz:

```java
Comparator<String> comparator =
        new Comparator<String>() {

            @Override
            public int compare(
                    String first,
                    String second
            ) {
                return Integer.compare(
                        first.length(),
                        second.length()
                );
            }
        };
```

najpierw jako lambdę, a następnie – jeżeli to możliwe – z wykorzystaniem metod `Comparator`.

---

## Zadanie 7 – referencje do metod

Zastąp lambdy referencjami do metod tam, gdzie zapis pozostaje czytelny:

```java
text -> System.out.println(text)
```

```java
text -> text.length()
```

```java
text -> Integer.parseInt(text)
```

```java
() -> new ArrayList<String>()
```

```java
(a, b) -> a.equals(b)
```

Dla każdego przypadku określ rodzaj referencji.

---

## Zadanie 8 – pierwsza transformacja Stream API

Dla:

```java
List<Integer> values =
        List.of(
                1, 2, 3, 4, 5,
                6, 7, 8, 9, 10
        );
```

utwórz listę:

- tylko liczb parzystych,
- pomnożonych przez `10`.

Wynik:

```text
[20, 40, 60, 80, 100]
```

Użyj:

```java
filter
map
toList
```

---

## Zadanie 9 – napisy

Dla listy imion:

```text
Anna
Jan
Aleksandra
Piotr
Alicja
```

wybierz imiona:

- rozpoczynające się od `A`,
- mające co najmniej 5 znaków,

a następnie zamień je na wielkie litery.

---

## Zadanie 10 – `map`

Dla:

```java
List<Student>
```

utwórz:

```java
List<String>
```

zawierającą wyłącznie nazwiska/imiona studentów.

Nie zmieniaj oryginalnej listy.

---

## Zadanie 11 – `flatMap`

Dla:

```java
List<List<String>> groups
```

połącz wszystkie grupy w jedną:

```java
List<String>
```

Następnie:

- usuń duplikaty,
- posortuj alfabetycznie.

---

## Zadanie 12 – `findFirst`

Znajdź pierwszą liczbę z listy, która:

```text
jest większa od 100
i jest podzielna przez 7
```

Jeżeli nie istnieje, zwróć:

```text
-1
```

Użyj:

```java
findFirst()
orElse(...)
```

---

## Zadanie 13 – `anyMatch`, `allMatch`, `noneMatch`

Dla listy studentów sprawdź:

1. czy istnieje student z wynikiem `100`,
2. czy wszyscy mają co najmniej `51` punktów,
3. czy żaden student nie ma ujemnej liczby punktów.

---

## Zadanie 14 – `min` i `max`

Dla listy produktów:

```text
name
price
```

znajdź:

- najtańszy produkt,
- najdroższy produkt.

Wynik obsłuż przez `Optional`.

---

## Zadanie 15 – `reduce`

Oblicz za pomocą `reduce`:

1. sumę liczb,
2. iloczyn liczb,
3. najdłuższy napis z listy.

Nie używaj gotowego `sum()`.

---

## Zadanie 16 – średnia punktów

Dla:

```java
List<Student>
```

oblicz średnią punktów przy użyciu:

```java
mapToInt(...)
average()
```

Jeżeli lista jest pusta, wynik ma wynosić:

```text
0.0
```

---

## Zadanie 17 – zliczanie

Policz, ilu studentów:

- zaliczyło (`>= 51`),
- nie zaliczyło (`< 51`).

Użyj dwóch potoków albo jednego bardziej rozbudowanego rozwiązania.

---

## Zadanie 18 – mapa studentów

Z:

```java
List<Student>
```

utwórz:

```java
Map<Integer, Student>
```

gdzie kluczem jest:

```text
albumNumber
```

Użyj:

```java
Collectors.toMap(...)
```

Zastanów się, co stanie się, jeżeli dwa obiekty mają ten sam numer albumu.

Dodaj sposób rozwiązania konfliktu.

---

## Zadanie 19 – grupowanie

Student posiada:

```text
name
group
points
```

Utwórz:

```java
Map<String, List<Student>>
```

grupując studentów po:

```text
group
```

Użyj:

```java
Collectors.groupingBy(...)
```

---

## Zadanie 20 – refaktoryzacja pętli

Otrzymujesz:

```java
List<String> result =
        new ArrayList<>();

for (Student student : students) {

    if (student.getPoints() >= 51) {

        String name =
                student.getName()
                        .toUpperCase();

        result.add(name);
    }
}
```

Przepisz za pomocą:

```text
stream
filter
map
toList
```

Następnie odpowiedz:

> Czy wersja strumieniowa jest w tym przypadku czytelniejsza?

Uzasadnij, a nie odpowiadaj automatycznie „tak”.

---

## Zadanie 21 – znajdź brakującą operację

Dlaczego poniższy kod niczego nie wyświetla?

```java
values.stream()
        .filter(
                value -> {
                    System.out.println(
                            value
                    );

                    return value > 5;
                }
        );
```

Popraw kod.

Wyjaśnij pojęcie:

```text
lazy evaluation
```

---

## Zadanie 22 – zużyty strumień

Napraw:

```java
Stream<String> stream =
        names.stream();

long count =
        stream.count();

Optional<String> first =
        stream.findFirst();
```

Wyjaśnij:

> Dlaczego przechowywanie strumienia w zmiennej i wielokrotne wykorzystywanie go jest często złym pomysłem?

---

## Zadanie 23 – efekt uboczny

Otrzymujesz:

```java
List<String> result =
        new ArrayList<>();

names.stream()
        .filter(
                name ->
                        name.length() >= 5
        )
        .forEach(
                result::add
        );
```

Przepisz kod tak, aby wynik był zwracany przez potok bez modyfikowania zewnętrznej listy.

---

## Zadanie 24 – `toList()` i modyfikacja

Wykonaj:

```java
List<String> result =
        names.stream()
                .filter(
                        name ->
                                name.startsWith("A")
                )
                .toList();
```

Następnie:

```java
result.add("Adam");
```

Sprawdź zachowanie.

Przebuduj kod tak, aby otrzymać modyfikowalną:

```java
ArrayList<String>
```

---

## Zadanie 25 – większe zadanie przekrojowe

Utwórz klasę:

```text
Product
```

z polami:

```text
id
name
category
price
available
```

Przygotuj listę co najmniej 15 produktów.

Za pomocą Stream API:

1. wybierz tylko dostępne produkty,
2. wybierz produkty droższe niż `100`,
3. posortuj malejąco po cenie,
4. utwórz listę ich nazw,
5. znajdź najdroższy produkt,
6. oblicz średnią cenę dostępnych produktów,
7. sprawdź, czy istnieje produkt tańszy niż `10`,
8. pogrupuj produkty według kategorii,
9. utwórz mapę:
   ```text
   id -> Product
   ```
10. połącz nazwy wszystkich produktów w jeden `String` rozdzielony przecinkami.

Nie modyfikuj oryginalnej listy.

---

# **Zadanie dodatkowe – pipeline diagnostyczny**

Dla:

```java
List<Integer> values =
        List.of(
                3,
                20,
                5,
                40,
                7,
                60
        );
```

utwórz potok:

```java
values.stream()
```

który:

1. wypisuje przez `peek` element przed filtrowaniem,
2. zachowuje wartości `> 10`,
3. wypisuje element po filtrowaniu,
4. mnoży przez `2`,
5. wypisuje element po `map`,
6. pobiera tylko pierwszy wynik.

Przed uruchomieniem przewidź dokładną kolejność komunikatów.

Następnie uruchom program i wyjaśnij:

- dlaczego nie zostały przetworzone wszystkie elementy,
- jak działa leniwość,
- jak działa `findFirst()` jako operacja krótkiego spięcia.

---

# **Co celowo pomijamy?**

Na tym laboratorium nie rozwijamy szerzej:

```text
parallelStream()
Stream.parallel()
współbieżności strumieni
spliteratorów
własnych Collectorów
bardzo zaawansowanych collectorów
reaktywnego programowania
```

`parallelStream()` nie jest „szybszym streamem”, który powinno się automatycznie włączać dla wydajności. Wymaga osobnego rozumienia współbieżności, charakterystyki danych i kosztów operacji.

---

# **Po zajęciach**

Po laboratorium należy potrafić wyjaśnić:

```text
interfejs funkcyjny
lambda
referencja do metody
referencja do konstruktora
Predicate
Function
Consumer
Supplier
Comparator
```

oraz:

```text
Stream
operacja pośrednia
operacja terminalna
lazy evaluation
short-circuit
```

Należy rozumieć różnicę pomiędzy:

```java
filter(...)
```

i:

```java
map(...)
```

oraz wiedzieć, dlaczego:

```java
Stream
```

nie jest kolekcją.

Należy również potrafić napisać prosty potok:

```java
source.stream()
        .filter(...)
        .map(...)
        .sorted(...)
        .toList();
```

oraz rozumieć, kiedy klasyczna pętla może być czytelniejsza od Stream API.

Kolejne laboratorium będzie poświęcone **zdarzeniom i wzorcowi Observer oraz refleksji i adnotacjom**.
