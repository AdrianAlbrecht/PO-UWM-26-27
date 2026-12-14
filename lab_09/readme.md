# **Programowanie Obiektowe – Java (2026Z)**

## **Lab 9: Programowanie generyczne, kolekcje i iteratory**

---

## 1. Cel zajęć

Celem laboratorium jest poznanie mechanizmu **typów generycznych** oraz podstaw Java Collections Framework.

Podczas zajęć omówione zostaną:

- klasy generyczne,
- interfejsy generyczne,
- metody generyczne,
- wiele parametrów typu,
- ograniczenia typu (`extends`),
- wildcardy: `?`, `? extends`, `? super`,
- podstawowa zasada PECS,
- ograniczenia generyków i type erasure,
- kolekcje generyczne,
- `Collection<E>`,
- `List<E>`,
- `Set<E>`,
- `Queue<E>` i `Deque<E>`,
- `Map<K,V>`,
- iteracja przez `for-each`,
- `Iterable<T>`,
- `Iterator<T>`,
- bezpieczne usuwanie elementów przez iterator,
- podstawowy dobór kolekcji do problemu.

Po zakończeniu zajęć osoba studencka powinna:

- potrafić utworzyć klasę i metodę generyczną,
- rozumieć korzyści wynikające z bezpieczeństwa typów,
- unikać typów surowych (*raw types*),
- stosować podstawowe ograniczenia typów,
- rozumieć sens `? extends` i `? super`,
- dobrać `List`, `Set`, `Queue`, `Deque` albo `Map` do problemu,
- iterować po kolekcjach,
- używać `Iterator<T>`,
- rozumieć, dlaczego `List<Dog>` nie jest podtypem `List<Animal>`,
- potrafić zaprojektować prosty generyczny kontener lub repozytorium.

> Wyrażenia lambda, referencje do metod i `Stream API` będą tematem kolejnego laboratorium.  
> Dlatego na tych zajęciach iterujemy klasycznie za pomocą `for`, `for-each` oraz `Iterator`.

---

# 2. Problem bez generyków

Załóżmy klasę:

```java
public class Box {

    private Object value;

    public Box(Object value) {
        this.value = value;
    }

    public Object getValue() {
        return this.value;
    }
}
```

Możemy w niej przechować wszystko:

```java
Box box = new Box("Java");
```

ale przy odczycie:

```java
String text =
        (String) box.getValue();
```

musimy wykonać rzutowanie.

Co gorsza, to również się skompiluje:

```java
Box box = new Box(123);

String text =
        (String) box.getValue();
```

a błąd ujawni się dopiero podczas działania programu jako:

```text
ClassCastException
```

---

# 3. Klasa generyczna

Generyki pozwalają sparametryzować typ.

```java
public class Box<T> {

    private T value;

    public Box(T value) {
        this.value = value;
    }

    public T getValue() {
        return this.value;
    }

    public void setValue(T value) {
        this.value = value;
    }
}
```

Użycie:

```java
Box<String> textBox =
        new Box<>("Java");

String text =
        textBox.getValue();
```

Nie potrzebujemy rzutowania.

---

# 4. Parametr typu

W deklaracji:

```java
class Box<T>
```

`T` jest **parametrem typu**.

W:

```java
Box<String>
```

`String` jest **argumentem typu**.

Możemy utworzyć:

```java
Box<Integer> intBox =
        new Box<>(10);

Box<Double> doubleBox =
        new Box<>(3.14);

Box<Person> personBox =
        new Box<>(new Person(...));
```

Ta sama klasa działa z różnymi typami.

---

# 5. Operator diamentowy `<>`

Jeżeli kompilator może wywnioskować typ z lewej strony:

```java
Box<String> box =
        new Box<String>("Java");
```

możemy skrócić do:

```java
Box<String> box =
        new Box<>("Java");
```

To tzw. **diamond operator**.

---

# 6. Konwencje nazw parametrów typu

Najczęściej spotykane:

| Symbol | Typowe znaczenie |
|---|---|
| `T` | Type |
| `E` | Element |
| `K` | Key |
| `V` | Value |
| `R` | Result |
| `N` | Number |

To konwencja, a nie wymaganie języka.

Można napisać:

```java
class Box<ValueType> {
}
```

ale krótkie standardowe nazwy są powszechnie stosowane.

---

# 7. Wiele parametrów typu

Klasa może mieć więcej niż jeden parametr typu.

```java
public class Pair<K, V> {

    private K key;
    private V value;

    public Pair(
            K key,
            V value
    ) {
        this.key = key;
        this.value = value;
    }

    public K getKey() {
        return this.key;
    }

    public V getValue() {
        return this.value;
    }
}
```

Użycie:

```java
Pair<String, Integer> age =
        new Pair<>(
                "Anna",
                21
        );
```

---

# 8. Generyczny interfejs

Interfejs również może mieć parametr typu.

```java
public interface Repository<T> {

    void save(T value);

    T findById(int id);
}
```

Implementacja:

```java
public class UserRepository
        implements Repository<User> {

    @Override
    public void save(User value) {
        ...
    }

    @Override
    public User findById(int id) {
        ...
    }
}
```

Dzięki temu kontrakt określa konkretny typ przechowywanego obiektu.

---

# 9. Metoda generyczna

Metoda może posiadać własny parametr typu niezależnie od tego, czy klasa jest generyczna.

```java
public static <T> void print(
        T value
) {
    System.out.println(value);
}
```

Użycie:

```java
print("Java");
print(123);
print(3.14);
```

---

## 9.1. Składnia

W:

```java
public static <T> T first(
        T[] values
)
```

fragment:

```java
<T>
```

deklaruje parametr typu metody.

Dopiero późniejsze:

```java
T
```

oznacza typ zwracany.

---

# 10. Generyczna metoda z dwoma typami

```java
public static <A, B> Pair<A, B> pair(
        A first,
        B second
) {
    return new Pair<>(
            first,
            second
    );
}
```

Użycie:

```java
Pair<String, Integer> result =
        pair(
                "wiek",
                21
        );
```

---

# 11. Typy surowe – raw types

Można spotkać:

```java
List list =
        new ArrayList();
```

Jest to **raw type**.

Kod traci część bezpieczeństwa typów:

```java
list.add("Java");
list.add(123);
```

Przy odczycie wracamy do rzutowania.

Preferujemy:

```java
List<String> list =
        new ArrayList<>();
```

albo:

```java
List<Object> list =
        new ArrayList<>();
```

jeżeli rzeczywiście chcemy przechowywać różne typy.

> `List` i `List<Object>` nie oznaczają tego samego.  
> `List<Object>` nadal jest poprawnie sparametryzowanym typem generycznym.

---

# 12. Generyki nie działają bezpośrednio z typami prostymi

Nie można:

```java
// Box<int> box;
```

ani:

```java
// List<double> values;
```

Używamy klas opakowujących:

```java
Box<Integer> box =
        new Box<>(10);

List<Double> values =
        new ArrayList<>();
```

Java wykonuje w wielu miejscach automatyczne:

```text
autoboxing
unboxing
```

---

# 13. Ograniczenie typu – `extends`

Czasami typ generyczny nie powinien akceptować dowolnej klasy.

Przykład:

```java
public class NumberBox<
        T extends Number
> {

    private T value;

    public NumberBox(T value) {
        this.value = value;
    }

    public double doubleValue() {
        return this.value.doubleValue();
    }
}
```

Można:

```java
new NumberBox<Integer>(10);
new NumberBox<Double>(3.14);
```

Nie można:

```java
// new NumberBox<String>("Java");
```

---

# 14. Ograniczenie interfejsem

Słowa:

```java
extends
```

używamy również wtedy, gdy ograniczeniem typu generycznego jest interfejs.

Przykład:

```java
public static <
        T extends Comparable<T>
> T max(
        T first,
        T second
) {
    if (
        first.compareTo(second) >= 0
    ) {
        return first;
    }

    return second;
}
```

`extends` w generykach oznacza:

> typ musi być zgodny z podanym ograniczeniem

niezależnie od tego, czy ograniczeniem jest klasa, czy interfejs.

---

# 15. Kilka ograniczeń

Możliwe jest:

```java
<T extends Base
        & InterfaceA
        & InterfaceB>
```

Przykład:

```java
public static <
        T extends Number
        & Comparable<T>
> T choose(T value) {
    return value;
}
```

Jeżeli występuje ograniczenie klasą, musi znajdować się jako pierwsze.

---

# 16. Generyki a dziedziczenie

Załóżmy:

```java
class Animal {
}
```

```java
class Dog extends Animal {
}
```

To jest poprawne:

```java
Animal animal = new Dog();
```

Ale to:

```java
List<Dog> dogs =
        new ArrayList<>();

// List<Animal> animals = dogs;
```

**nie jest dozwolone**.

---

# 17. Dlaczego `List<Dog>` nie jest `List<Animal>`?

Gdyby można było:

```java
List<Dog> dogs =
        new ArrayList<>();

List<Animal> animals = dogs;
```

to później:

```java
animals.add(
        new Cat()
);
```

byłoby legalne z perspektywy `List<Animal>`.

W efekcie do listy psów trafiłby kot.

Dlatego typy generyczne w Javie są w tym sensie **niezmienne** (*invariant*).

---

# 18. Wildcard `?`

Wildcard oznacza:

```text
jakiś nieznany typ
```

Przykład:

```java
public static void printAll(
        List<?> values
) {
    for (Object value : values) {
        System.out.println(value);
    }
}
```

Możemy przekazać:

```java
List<String>
List<Integer>
List<Dog>
```

---

## 18.1. Dlaczego nie można normalnie dodawać do `List<?>`?

Jeżeli mamy:

```java
List<?> values
```

nie wiemy, czy rzeczywisty typ to:

```text
List<String>
List<Integer>
List<Dog>
```

Dlatego:

```java
// values.add("Java");
```

nie jest bezpieczne.

Można natomiast odczytywać elementy jako:

```java
Object
```

---

# 19. `? extends T`

Przykład:

```java
List<? extends Number>
```

oznacza listę **jakiegoś nieznanego typu, który jest `Number` lub jego podtypem**.

Może to być np.:

```text
List<Integer>
List<Double>
List<Long>
```

Przykład:

```java
public static double sum(
        List<? extends Number> values
) {
    double result = 0;

    for (Number value : values) {
        result += value.doubleValue();
    }

    return result;
}
```

Możemy:

```java
sum(List.of(1, 2, 3));

sum(List.of(
        1.5,
        2.5,
        3.5
));
```

---

# 20. Dlaczego nie dodajemy do `? extends`?

Dla:

```java
List<? extends Number> values
```

nie wiemy, czy jest to:

```text
List<Integer>
```

czy:

```text
List<Double>
```

Dlatego:

```java
// values.add(10);
// values.add(3.14);
```

nie jest bezpieczne.

Możemy natomiast czytać jako:

```java
Number
```

---

# 21. `? super T`

Przykład:

```java
List<? super Integer>
```

może oznaczać:

```text
List<Integer>
List<Number>
List<Object>
```

Możemy bezpiecznie dodać:

```java
values.add(10);
```

ponieważ każda z tych list może przechować `Integer`.

---

# 22. Odczyt z `? super`

Dla:

```java
List<? super Integer> values
```

nie wiemy, czy element listy jest:

```text
Integer
Number
Object
```

Dlatego bezpieczny typ odczytu to:

```java
Object
```

---

# 
# 23. PECS – Producer Extends, Consumer Super

PECS to zasada ułatwiająca wybór odpowiedniego wildcarda (`?`) podczas pracy z typami generycznymi.

```text
Producer Extends
Consumer Super
```

Najważniejsze jest zrozumienie, że patrzymy na kolekcję **z perspektywy metody, która z niej korzysta**.

- **Producer (producent)** – kolekcja dostarcza elementy metodzie, czyli metoda je **odczytuje**.
- **Consumer (konsument)** – kolekcja przyjmuje elementy przekazywane przez metodę, czyli metoda je **zapisuje**.

Można to sobie wyobrazić tak:

```text
PRODUCER:
Kolekcja ──elementy──> Metoda
             ODCZYT

CONSUMER:
Metoda ──elementy──> Kolekcja
             ZAPIS
```

## 23.1. Producer – `? extends T`

Jeżeli metoda pobiera elementy z kolekcji, możemy zastosować:

```java
List<? extends Number>
```

Oznacza to listę elementów typu `Number` lub dowolnego typu dziedziczącego po `Number`, np. `Integer` czy `Double`.

Przykład:

```java
public static double sum(
        List<? extends Number> values
) {
    double result = 0;

    for (Number value : values) {
        result += value.doubleValue();
    }

    return result;
}
```

Wywołania:

```java
List<Integer> integers = List.of(1, 2, 3);
List<Double> doubles = List.of(1.5, 2.5);

System.out.println(sum(integers)); // 6.0
System.out.println(sum(doubles));  // 4.0
```

**Dlaczego `extends`?**

Metoda `sum()` nie musi wiedzieć, czy lista przechowuje `Integer`, `Double`, czy inny podtyp `Number`.

Wystarczy jej informacja, że każdy pobrany element można traktować jako `Number`.

Jednocześnie nie możemy bezpiecznie dodawać do takiej listy nowych liczb:

```java
public static void example(
        List<? extends Number> values
) {
    Number number = values.get(0); // OK

    // values.add(10);   // Błąd kompilacji!
    // values.add(2.5);  // Błąd kompilacji!
}
```

Dlaczego? Ponieważ rzeczywista lista może być typu `List<Double>`, do której nie możemy dodać `Integer`, albo typu `List<Integer>`, do której nie możemy dodać `Double`.

**Wniosek:** `? extends T` pozwala bezpiecznie odczytywać elementy jako `T`, ale nie pozwala dodawać zwykłych wartości tego typu (wyjątkiem jest `null`).

---

## 23.2. Consumer – `? super T`

Jeżeli metoda przede wszystkim dodaje elementy do kolekcji, możemy zastosować:

```java
List<? super Integer>
```

Oznacza to listę elementów typu `Integer` lub jednego z jego nadtypów, np. `Number` albo `Object`.

Przykład:

```java
public static void addDefaults(
        List<? super Integer> values
) {
    values.add(10);
    values.add(20);
}
```

Wywołania:

```java
List<Integer> integers = new ArrayList<>();
List<Number> numbers = new ArrayList<>();
List<Object> objects = new ArrayList<>();

addDefaults(integers);
addDefaults(numbers);
addDefaults(objects);
```

Wszystkie wywołania są poprawne.

**Dlaczego `super`?**

Metoda wie, że może bezpiecznie przekazywać do listy obiekty `Integer`.

Niezależnie od tego, czy lista przechowuje `Integer`, `Number`, czy `Object`, obiekt `Integer` będzie do niej pasował.

Odczyt wygląda jednak inaczej:

```java
public static void example(
        List<? super Integer> values
) {
    values.add(10); // OK

    Object value = values.get(0); // OK

    // Integer number = values.get(0);
    // Błąd kompilacji!
}
```

Nie możemy zakładać, że pobrany element jest typu `Integer`, ponieważ lista może w rzeczywistości przechowywać obiekty `Object`.

**Wniosek:** `? super T` pozwala bezpiecznie dodawać elementy typu `T` (i jego podtypów), ale podczas odczytu gwarantuje jedynie typ `Object`.

---

## 23.3. Producer i Consumer w jednej metodzie

Najłatwiej zrozumieć PECS na przykładzie kopiowania elementów między kolekcjami.

```java
public static void copyNumbers(
        List<? extends Number> source,
        List<? super Number> destination
) {
    for (Number number : source) {
        destination.add(number);
    }
}
```

Przykład użycia:

```java
List<Integer> integers = List.of(1, 2, 3);

List<Number> numbers = new ArrayList<>();

copyNumbers(integers, numbers);

System.out.println(numbers);
```

W tym przykładzie:

- `source` jest **producentem**, ponieważ dostarcza liczby, które metoda odczytuje,
- `destination` jest **konsumentem**, ponieważ przyjmuje liczby, które metoda do niej dodaje.

Przepływ danych:

```text
source                destination
List<Integer>         List<Number>

[1, 2, 3] ──copy──>   [1, 2, 3]

? extends Number      ? super Number
    ODCZYT                ZAPIS
```

## 23.4. Podsumowanie

| Wildcard | Główne zastosowanie | Odczyt | Zapis |
|---|---|---|---|
| `? extends T` | Producent danych | Jako `T` | Nie można bezpiecznie dodawać `T` |
| `? super T` | Konsument danych | Jako `Object` | Można dodawać `T` |

**Jak zapamiętać PECS?**

- Kolekcja **daje** metodzie elementy? → `extends`.
- Kolekcja **dostaje** elementy od metody? → `super`.

PECS jest wskazówką projektową, a nie obowiązkiem stosowania wildcardów w każdej metodzie. Jeżeli nie potrzebujemy takiej elastyczności, zwykłe `List<T>` może być prostszym rozwiązaniem.

---

# 24. Type erasure

Generyki w Javie są implementowane z wykorzystaniem mechanizmu **wymazywania typów** (*type erasure*).

Informacja o parametrach generycznych służy przede wszystkim kompilatorowi do sprawdzania bezpieczeństwa typów.

Nie należy jednak upraszczać tego do stwierdzenia:

> `List<String>` dosłownie staje się `List<Object>`.

Bardziej poprawne jest:

- parametry typu są wymazywane do odpowiednich ograniczeń,
- kompilator wstawia potrzebne rzutowania i tworzy dodatkowy kod pomocniczy, jeśli jest wymagany,
- w czasie działania nie można zwykle sprawdzić argumentu typu w taki sposób jak zwykłej klasy.

Dlatego nie można:

```java
// if (object instanceof List<String>) {
// }
```

Można natomiast:

```java
if (object instanceof List<?>) {
}
```

---

# 25. Ograniczenia wynikające z generyków

Nie można bezpośrednio:

```java
// T value = new T();
```

ani:

```java
// T[] array = new T[10];
```

Nie można też użyć typu prymitywnego jako argumentu typu.

Wiele z tych ograniczeń jest związanych z type erasure i sposobem reprezentacji typów w JVM.

---

# 26. Statyczna metoda a typ klasy

Niepoprawnie:

```java
public class Box<T> {

    // public static void print(T value) {
    // }
}
```

Statyczna metoda należy do klasy jako całości i nie jest związana z konkretnym:

```text
Box<String>
Box<Integer>
```

Może natomiast posiadać **własny** parametr typu:

```java
public static <U> void print(
        U value
) {
    System.out.println(value);
}
```

---

# 27. Java Collections Framework

Java Collections Framework to zestaw:

- interfejsów,
- implementacji,
- algorytmów pomocniczych

do przechowywania i przetwarzania grup obiektów.

Większość podstawowych typów znajduje się w:

```java
java.util
```

Uproszczona hierarchia:

```text
                  Iterable<E>
                      |
                Collection<E>
          __________/ | \__________
         /            |            \
      List<E>       Set<E>       Queue<E>
                                    |
                                 Deque<E>
```

Osobno:

```text
Map<K,V>
```

`Map` **nie dziedziczy po `Collection`**.

---

# 28. Programuj do interfejsu

Zamiast:

```java
ArrayList<String> names =
        new ArrayList<>();
```

często preferujemy:

```java
List<String> names =
        new ArrayList<>();
```

Dlaczego?

Kod deklaruje, że potrzebuje zachowania:

```text
List
```

a nie konkretnej implementacji:

```text
ArrayList
```

Możemy później zmienić:

```java
new ArrayList<>()
```

na:

```java
new LinkedList<>()
```

bez zmiany typu zmiennej i większości kodu.

---

# 29. `Collection<E>`

Podstawowe operacje wspólne dla wielu kolekcji:

```java
add(...)
remove(...)
contains(...)
size()
isEmpty()
clear()
iterator()
```

Przykład:

```java
Collection<String> values =
        new ArrayList<>();

values.add("A");
values.add("B");

System.out.println(
        values.size()
);
```

---

# 30. `List<E>`

`List`:

- zachowuje kolejność,
- pozwala na duplikaty,
- umożliwia dostęp przez indeks.

Przykład:

```java
List<String> names =
        new ArrayList<>();

names.add("Anna");
names.add("Jan");
names.add("Anna");

System.out.println(
        names.get(0)
);
```

---

# 31. `ArrayList`

Najczęściej używana implementacja `List`.

```java
List<String> names =
        new ArrayList<>();
```

Typowe operacje:

```java
names.add("Anna");
names.add("Jan");

String first =
        names.get(0);

names.set(
        1,
        "Maria"
);

names.remove(0);
```

---

# 32. `LinkedList`

`LinkedList<E>` implementuje między innymi:

```text
List<E>
Deque<E>
```

Można używać go jako listy:

```java
List<String> list =
        new LinkedList<>();
```

albo jako kolejki/deque:

```java
Deque<String> deque =
        new LinkedList<>();
```

Warto jednak pamiętać, że:

- dostęp przez indeks w `LinkedList` wymaga przejścia po elementach,
- w wielu typowych zastosowaniach listowych `ArrayList` jest prostszym domyślnym wyborem.

Nie należy automatycznie zakładać, że:

> LinkedList jest zawsze szybszy przy usuwaniu lub wstawianiu.

Koszt znalezienia odpowiedniego miejsca również ma znaczenie.

---

# 33. `Set<E>`

`Set` reprezentuje zbiór, w którym elementy nie powtarzają się zgodnie z zasadami równości używanej przez daną implementację.

Przykład:

```java
Set<String> names =
        new HashSet<>();

names.add("Anna");
names.add("Jan");
names.add("Anna");

System.out.println(names.size());
```

Wynik:

```text
2
```

---

# 34. Najważniejsze implementacje `Set`

### `HashSet`

- szybkie typowe operacje,
- nie gwarantuje kolejności iteracji,
- wykorzystuje `hashCode()` i `equals()`.

### `LinkedHashSet`

- zachowuje kolejność wstawiania,
- nadal eliminuje duplikaty.

### `TreeSet`

- utrzymuje elementy w porządku,
- wymaga możliwości porównania elementów.

Przykład:

```java
Set<Integer> values =
        new TreeSet<>();

values.add(30);
values.add(10);
values.add(20);

System.out.println(values);
```

Wynik:

```text
[10, 20, 30]
```

---

# 35. `equals()` i `hashCode()` a `HashSet`

Jeżeli przechowujemy własne obiekty w:

```java
HashSet
```

ich logiczna równość zależy od:

```java
equals()
hashCode()
```

Przykład dwóch obiektów:

```java
new Student(123, "Anna")
new Student(123, "Anna")
```

bez poprawnie nadpisanych:

```java
equals()
hashCode()
```

może zostać potraktowany jako dwa różne elementy.

Dobra zasada:

> Jeżeli dwa obiekty są równe według `equals()`, muszą mieć taki sam `hashCode()`.

---

# 36. `Queue<E>`

Kolejka zazwyczaj reprezentuje model:

```text
FIFO
First In, First Out
```

Przykład:

```java
Queue<String> queue =
        new ArrayDeque<>();

queue.offer("A");
queue.offer("B");
queue.offer("C");

System.out.println(
        queue.poll()
);
```

Wynik:

```text
A
```

---

# 37. `offer`, `poll`, `peek`

Typowe metody kolejki:

| Metoda | Znaczenie |
|---|---|
| `offer(e)` | dodanie |
| `poll()` | pobranie i usunięcie; `null` gdy brak |
| `peek()` | podgląd bez usuwania; `null` gdy brak |

Istnieją również:

```text
add
remove
element
```

które w pewnych sytuacjach różnią się zachowaniem dotyczącym wyjątków.

---

# 38. `Deque<E>`

`Deque` oznacza kolejkę dwustronną.

Możemy dodawać i usuwać elementy z obu stron:

```java
Deque<String> deque =
        new ArrayDeque<>();

deque.addFirst("B");
deque.addFirst("A");
deque.addLast("C");

System.out.println(
        deque.removeFirst()
);

System.out.println(
        deque.removeLast()
);
```

`ArrayDeque` może być wykorzystywany również jako stos:

```java
deque.push("A");
deque.push("B");

System.out.println(
        deque.pop()
);
```

---

# 39. `PriorityQueue`

`PriorityQueue` nie działa jak zwykłe FIFO.

Element pobierany jako pierwszy wynika z ich porządku.

```java
Queue<Integer> queue =
        new PriorityQueue<>();

queue.offer(30);
queue.offer(10);
queue.offer(20);

while (!queue.isEmpty()) {
    System.out.println(
            queue.poll()
    );
}
```

Wynik:

```text
10
20
30
```

Nie należy zakładać, że iterowanie `for-each` po `PriorityQueue` zwróci elementy w kolejności priorytetów. Uporządkowanie jest gwarantowane przy operacjach kolejki, takich jak kolejne `poll()`.

---

# 40. `Map<K,V>`

`Map` przechowuje pary:

```text
klucz -> wartość
```

Przykład:

```java
Map<String, Integer> ages =
        new HashMap<>();

ages.put(
        "Anna",
        21
);

ages.put(
        "Jan",
        24
);

System.out.println(
        ages.get("Anna")
);
```

---

# 41. Właściwości `Map`

- klucze są unikalne,
- wartości mogą się powtarzać,
- `Map` nie jest podtypem `Collection`.

Typowe metody:

```java
put(...)
get(...)
getOrDefault(...)
remove(...)
containsKey(...)
containsValue(...)
size()
keySet()
values()
entrySet()
```

---

# 42. `HashMap`

Najczęściej stosowana mapa.

```java
Map<String, Integer> counts =
        new HashMap<>();
```

Nie gwarantuje kolejności iteracji.

Własne typy używane jako klucze powinny mieć poprawnie zaprojektowane:

```java
equals()
hashCode()
```

---

# 43. `LinkedHashMap`

Zachowuje kolejność iteracji wynikającą z kolejności wstawiania (w typowej konfiguracji).

```java
Map<String, Integer> map =
        new LinkedHashMap<>();
```

---

# 44. `TreeMap`

Utrzymuje klucze w uporządkowaniu.

```java
Map<Integer, String> map =
        new TreeMap<>();

map.put(3, "C");
map.put(1, "A");
map.put(2, "B");

System.out.println(map);
```

Wynik:

```text
{1=A, 2=B, 3=C}
```

Klucze muszą być porównywalne naturalnie albo mapa musi otrzymać odpowiedni `Comparator`.

`Comparator` omówimy szerzej przy wyrażeniach lambda.

---

# 45. Iterowanie po `Map`

Najczęściej chcemy jednocześnie klucz i wartość.

```java
for (
    Map.Entry<String, Integer> entry
            : ages.entrySet()
) {
    System.out.println(
            entry.getKey()
            + " -> "
            + entry.getValue()
    );
}
```

Możemy również iterować po:

```java
ages.keySet()
```

albo:

```java
ages.values()
```

---

# 46. Jak dobrać kolekcję?

### Potrzebuję kolejności i duplikatów

```text
List
```

### Potrzebuję unikalności

```text
Set
```

### Potrzebuję modelu FIFO

```text
Queue
```

### Potrzebuję dodawania/usuwania z obu końców

```text
Deque
```

### Potrzebuję klucz → wartość

```text
Map
```

### Potrzebuję elementów uporządkowanych

Rozważ:

```text
TreeSet
TreeMap
PriorityQueue
```

zależnie od rodzaju problemu.

---

# 47. `Iterable<T>`

Interfejs:

```java
Iterable<T>
```

oznacza, że po obiekcie można iterować.

Najważniejsza metoda:

```java
Iterator<T> iterator();
```

Kolekcje implementujące `Iterable` mogą być używane w:

```java
for (T element : collection) {
}
```

---

# 48. `Iterator<T>`

Iterator reprezentuje obiekt pozwalający przechodzić po elementach kolekcji.

```java
Iterator<String> iterator =
        names.iterator();

while (iterator.hasNext()) {
    String value =
            iterator.next();

    System.out.println(value);
}
```

Najważniejsze metody:

```java
hasNext()
next()
remove()
```

---

# 49. Po co iterator, skoro istnieje `for-each`?

`for-each` jest prostszy:

```java
for (String name : names) {
    System.out.println(name);
}
```

Iterator daje jednak większą kontrolę.

Szczególnie ważny przypadek:

> bezpieczne usuwanie elementów podczas iteracji.

---

# 50. Usuwanie podczas iteracji

Nie należy modyfikować struktury typowej kolekcji bezpośrednio podczas iteracji:

```java
for (String value : values) {
    if (value.isBlank()) {
        values.remove(value);
    }
}
```

Może to doprowadzić do:

```text
ConcurrentModificationException
```

Poprawnie:

```java
Iterator<String> iterator =
        values.iterator();

while (iterator.hasNext()) {
    String value =
            iterator.next();

    if (value.isBlank()) {
        iterator.remove();
    }
}
```

Iterator wie, jak bezpiecznie zaktualizować stan iteracji.

---

# 51. Własna klasa `Iterable`

Możemy stworzyć własny typ obsługujący `for-each`.

```java
public class NumberRange
        implements Iterable<Integer> {

    private int from;
    private int to;

    public NumberRange(
            int from,
            int to
    ) {
        this.from = from;
        this.to = to;
    }

    @Override
    public Iterator<Integer> iterator() {
        return new RangeIterator();
    }

    private class RangeIterator
            implements Iterator<Integer> {

        private int current = from;

        @Override
        public boolean hasNext() {
            return this.current <= to;
        }

        @Override
        public Integer next() {
            return this.current++;
        }
    }
}
```

Użycie:

```java
for (
    int value
    : new NumberRange(3, 7)
) {
    System.out.println(value);
}
```

---

# 52. `Iterator.next()` i koniec danych

Jeżeli iterator nie ma kolejnego elementu:

```java
iterator.hasNext() == false
```

nie należy wywoływać:

```java
iterator.next()
```

Poprawna implementacja własnego iteratora powinna w takim przypadku zgłaszać:

```text
NoSuchElementException
```

Dlatego lepsza wersja:

```java
@Override
public Integer next() {
    if (!this.hasNext()) {
        throw new NoSuchElementException();
    }

    return this.current++;
}
```

---

# 53. Kolekcje niemodyfikowalne

Java posiada wygodne fabryki:

```java
List.of(...)
Set.of(...)
Map.of(...)
```

Przykład:

```java
List<String> names =
        List.of(
                "Anna",
                "Jan"
        );
```

Próba:

```java
names.add("Maria");
```

zakończy się:

```text
UnsupportedOperationException
```

---

# 54. `List.of()` a `Collections.unmodifiableList()`

To nie jest dokładnie to samo.

```java
List<String> original =
        new ArrayList<>(
                List.of("A", "B")
        );

List<String> view =
        Collections.unmodifiableList(
                original
        );
```

Nie można modyfikować przez:

```java
view
```

ale można nadal zmienić:

```java
original
```

a zmiana będzie widoczna w `view`.

`List.of(...)` tworzy kolekcję niemodyfikowalną, która nie jest takim widokiem na podaną modyfikowalną listę.

---

# 55. Typowe błędy

## 55.1. Raw type

```java
List list =
        new ArrayList();
```

Tracimy bezpieczeństwo generyków.

---

## 55.2. Próba użycia typu prostego

```java
// List<int> values;
```

Poprawnie:

```java
List<Integer> values;
```

---

## 55.3. Założenie, że `List<Dog>` jest `List<Animal>`

```java
// List<Animal> animals = dogs;
```

Nie działa.

---

## 55.4. Dodawanie do `? extends`

```java
List<? extends Number> values =
        List.of(1, 2, 3);

// values.add(4);
```

Typ konkretnej listy jest nieznany.

---

## 55.5. Oczekiwanie kolejności w `HashSet` albo `HashMap`

Nie należy pisać kodu zależnego od konkretnej kolejności iteracji tych struktur.

---

## 55.6. Używanie `List`, gdy potrzebna jest unikalność

Jeżeli głównym wymaganiem jest:

```text
brak duplikatów
```

rozważ:

```text
Set
```

---

## 55.7. Usuwanie z kolekcji w `for-each`

```java
for (String value : values) {
    values.remove(value);
}
```

może zakończyć się:

```text
ConcurrentModificationException
```

---

# **Zadania**

## Zadanie 1 – `Box<T>`

Utwórz generyczną klasę:

```text
Box<T>
```

posiadającą:

```text
value
```

oraz:

```java
getValue()
setValue(...)
```

Przetestuj:

```java
Box<String>
Box<Integer>
Box<Double>
```

Spróbuj przypisać `String` do `Box<Integer>` i sprawdź, na jakim etapie pojawia się błąd.

---

## Zadanie 2 – `Pair<K,V>`

Utwórz:

```text
Pair<K,V>
```

przechowujący:

```text
key
value
```

Dodaj:

```java
getKey()
getValue()
```

Przetestuj między innymi:

```java
Pair<String, Integer>
Pair<Integer, String>
```

---

## Zadanie 3 – metoda generyczna

Napisz:

```java
public static <T> T first(
        List<T> values
)
```

zwracającą pierwszy element listy.

Dla pustej listy zgłoś:

```java
IllegalArgumentException
```

Przetestuj dla kilku różnych typów.

---

## Zadanie 4 – `NumberBox<T>`

Utwórz:

```java
NumberBox<T extends Number>
```

z metodami:

```java
doubleValue()
square()
```

Przetestuj:

```java
Integer
Double
Long
```

Spróbuj użyć:

```java
String
```

i sprawdź komunikat kompilatora.

---

## Zadanie 5 – generyczne maksimum

Napisz metodę:

```java
public static <
        T extends Comparable<T>
> T max(
        T first,
        T second
)
```

Przetestuj dla:

```text
Integer
String
```

---

## Zadanie 6 – `? extends`

Napisz:

```java
public static double sum(
        List<? extends Number> values
)
```

Przetestuj dla:

```java
List<Integer>
List<Double>
```

Następnie spróbuj dodać element do `values` wewnątrz metody.

Wyjaśnij błąd kompilatora.

---

## Zadanie 7 – `? super`

Napisz:

```java
public static void addDefaults(
        List<? super Integer> values
)
```

dodającą:

```text
10
20
30
```

Przetestuj dla:

```java
List<Integer>
List<Number>
List<Object>
```

Sprawdź, jaki typ można bezpiecznie przypisać do zmiennej przy odczycie elementu z takiej listy.

---

## Zadanie 8 – merge

Napisz metodę:

```java
public static <T> List<T> merge(
        List<? extends T> first,
        List<? extends T> second
)
```

zwracającą nową listę zawierającą elementy obu list.

Nie modyfikuj list wejściowych.

Przykład:

```text
[A, B] + [C, D]
→
[A, B, C, D]
```

---

## Zadanie 9 – dobierz kolekcję

Dla każdego problemu wybierz:

```text
List
Set
Queue
Deque
Map
```

i uzasadnij:

1. lista studentów w kolejności zapisów, dopuszczalne powtarzające się nazwiska,
2. unikalne adresy e-mail,
3. zadania oczekujące do wykonania FIFO,
4. historia operacji z możliwością obsługi obu końców,
5. numer albumu → student,
6. unikalne tagi artykułu,
7. kolejność odwiedzonych stron.

---

## Zadanie 10 – `List`

Utwórz:

```java
List<String>
```

przechowującą imiona.

Wykonaj:

- dodawanie,
- pobieranie po indeksie,
- zmianę elementu,
- usunięcie,
- sprawdzenie `contains`,
- iterację `for-each`.

Następnie zmień implementację:

```java
ArrayList
```

na:

```java
LinkedList
```

bez zmiany typu zmiennej.

---

## Zadanie 11 – unikalne elementy

Napisz:

```java
public static <T> Set<T> unique(
        List<T> values
)
```

Przykład:

```text
[A, B, A, C, B]
→
[A, B, C]
```

Zastanów się, czy kolejność wyniku ma znaczenie.

Jeżeli ma być zachowana kolejność pierwszego wystąpienia, dobierz odpowiednią implementację `Set`.

---

## Zadanie 12 – zliczanie słów

Dla:

```java
List<String> words
```

utwórz:

```java
Map<String, Integer>
```

zawierającą liczbę wystąpień każdego słowa.

Przykład:

```text
[java, oop, java, class, oop, java]
```

wynik:

```text
java  -> 3
oop   -> 2
class -> 1
```

Nie korzystaj jeszcze ze Stream API.

---

## Zadanie 13 – `Map.Entry`

Dla mapy:

```java
Map<String, Double> products
```

przechowującej:

```text
nazwa produktu -> cena
```

wyświetl wszystkie wpisy przez:

```java
entrySet()
```

Następnie znajdź najdroższy produkt bez używania Stream API.

---

## Zadanie 14 – kolejka

Zasymuluj prostą kolejkę klientów.

Użyj:

```java
Queue<String>
```

Operacje:

```java
offer(...)
peek()
poll()
```

Dodaj pięciu klientów i obsłuż ich w kolejności FIFO.

---

## Zadanie 15 – `Deque`

Użyj:

```java
Deque<String>
```

jako stosu historii poleceń.

Dodawaj polecenia przez:

```java
push(...)
```

i wykonuj operację:

```text
UNDO
```

przez:

```java
pop()
```

Sprawdź zachowanie dla pustego stosu.

---

## Zadanie 16 – iterator i usuwanie

Dla:

```java
List<Integer> values =
        new ArrayList<>(
                List.of(
                        1, 2, 3, 4,
                        5, 6, 7, 8
                )
        );
```

usuń wszystkie liczby parzyste **podczas iteracji**.

Najpierw spróbuj zrobić to przez:

```java
for-each
```

i przeanalizuj problem.

Następnie popraw rozwiązanie za pomocą:

```java
Iterator<Integer>
```

i:

```java
iterator.remove()
```

---

## Zadanie 17 – własny `Iterable`

Utwórz klasę:

```text
NumberRange
```

przyjmującą:

```text
from
to
```

Klasa ma implementować:

```java
Iterable<Integer>
```

tak, aby działało:

```java
for (
    int value
    : new NumberRange(5, 10)
) {
    System.out.println(value);
}
```

Własny iterator ma zgłaszać:

```java
NoSuchElementException
```

po próbie pobrania elementu za końcem.

---

## Zadanie 18 – `HashSet` i własne obiekty

Utwórz klasę:

```text
Student
```

z polami:

```text
albumNumber
name
```

Dodaj dwa obiekty z takim samym numerem albumu i nazwą do:

```java
HashSet<Student>
```

Najpierw bez nadpisywania:

```java
equals()
hashCode()
```

sprawdź liczbę elementów.

Następnie zaimplementuj logiczną równość studentów według:

```text
albumNumber
```

i ponownie sprawdź wynik.

---

## Zadanie 19 – niemodyfikowalna lista

Utwórz:

```java
List<String> original =
        new ArrayList<>(
                List.of("A", "B")
        );
```

Następnie:

```java
List<String> view =
        Collections.unmodifiableList(
                original
        );
```

Sprawdź:

1. czy `view.add(...)` działa,
2. czy `original.add(...)` działa,
3. czy zmiana `original` jest widoczna przez `view`.

Porównaj zachowanie z:

```java
List.of(...)
```

---

## Zadanie 20 – repozytorium generyczne

Utwórz:

```java
public interface Repository<
        ID,
        T
> {
    void save(T value);
    T findById(ID id);
    List<T> findAll();
}
```

Następnie zaimplementuj:

```text
InMemoryStudentRepository
```

dla:

```text
ID = Integer
T = Student
```

Dane przechowuj w:

```java
Map<Integer, Student>
```

Wymagania:

- `save()` dodaje albo nadpisuje studenta o danym ID,
- `findById()` zwraca odpowiedni obiekt albo `null`,
- `findAll()` zwraca listę wszystkich studentów.

---

# **Zadanie dodatkowe – generyczny magazyn**

Utwórz:

```java
public class Warehouse<T>
        implements Iterable<T>
```

Magazyn powinien wewnętrznie używać:

```java
List<T>
```

i udostępniać:

```java
add(T element)
remove(T element)
contains(T element)
size()
iterator()
```

Następnie utwórz:

```text
Product
Book
```

i sprawdź:

```java
Warehouse<Product>
Warehouse<Book>
```

Dodaj metodę generyczną:

```java
public static <
        T
> void copy(
        Warehouse<? extends T> source,
        Warehouse<? super T> destination
)
```

kopiującą wszystkie elementy ze źródła do magazynu docelowego.

Na końcu wyjaśnij, gdzie w tej metodzie zastosowana została zasada:

```text
Producer Extends
Consumer Super
```

---

# **Co celowo pomijamy na tym laboratorium?**

Poniższe elementy należą do Java Collections Framework lub generyków, ale nie są wymagane jako rdzeń tego laboratorium:

```text
WeakHashMap
IdentityHashMap
ConcurrentHashMap
PriorityBlockingQueue
EnumSet
EnumMap
zaawansowane scenariusze wildcard capture
szczegóły bridge methods
```

W razie potrzeby mogą zostać potraktowane jako materiał dodatkowy.

Nie używamy również jeszcze:

```text
lambda
method reference
Stream API
```

ponieważ są tematem kolejnego laboratorium.

---

# **Po zajęciach**

Po laboratorium należy potrafić wyjaśnić:

```text
T
E
K
V
raw type
bounded type
wildcard
? extends
? super
PECS
type erasure
```

oraz dobrać podstawową strukturę:

```text
List
Set
Queue
Deque
Map
```

do problemu.

Należy również potrafić pracować z:

```java
Iterable<T>
Iterator<T>
```

i wyjaśnić, dlaczego:

```java
List<Dog>
```

nie jest podtypem:

```java
List<Animal>
```

mimo że:

```java
Dog
```

jest podtypem:

```java
Animal
```

Kolejne laboratorium będzie poświęcone **wyrażeniom lambda, interfejsom funkcyjnym, referencjom do metod i Stream API**.
