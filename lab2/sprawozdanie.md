# Laboratorium 2 — od problemu do planu rozwiązania

[Repozytorium GitHub](https://github.com/kondziuk3/agenci-ai-laboratoria)

Aplikacja agenta — Codex Desktop · model `gpt-6.2-sol` · rozumowanie `xhigh`.

[Zapis pracy nad Labem 2 (JSONL Codexa)](sesje/sesja-1.jsonl) obejmuje rozmowę, wywołania narzędzi, ich wyniki i mini-obronę. W kopii publicznej zamaskowano nazwę lokalnego użytkownika Windows i pominięto wewnętrzne metadane aplikacji.

## 1. Cel i zakres

Lokalny prototyp przyjmie tekst pojedynczej wiadomości i zwróci etykietę `ham` lub `spam`. Ma posłużyć do sprawdzenia, czy na danych ćwiczeniowych da się odróżniać te dwie kategorie. Będzie działał na plikach, bez połączenia ze skrzynką i bez usuwania wiadomości. W tym laboratorium wykonałem z agentem rozpoznanie danych i przygotowałem plan. Uczenie modelu i pomiar jego jakości są krokami na następne laboratorium.

## 2. Podejście i uzasadnienie

| Zbiór kursowy | Razem | `ham` | `spam` | Przeznaczenie |
|---|---:|---:|---:|---|
| `train.csv` | 180 | 120 | 60 | Dopasowanie reprezentacji i modelu |
| `validation.csv` | 60 | 40 | 20 | Ocena przewidywań |

W odczycie CSV sprawdziliśmy `message_id`, `text` i `label`. Wszystkie trzy pola są wypełnione. Identyfikatory są unikalne, a sprawdzenie pełnego tekstu po ujednoliceniu wielkości liter i białych znaków nie wykazało powtórzeń w zbiorach ani wspólnych wiadomości między nimi według tej reguły. Sumy SHA-256 plików zgadzają się z manifestem paczki. To uzasadnia zachowanie podziału i wszystkich rekordów w pierwszym podejściu. [Opis danych kursowych](https://agents-ml-course-2026.czuba-przemyslaw.chatgpt.site/lab-2-data)

Wykorzystam `text`, czyli temat i treść wiadomości. Po ujednoliceniu wielkości liter opiszę tekst wektorem TF-IDF dla pojedynczych słów. Ta metoda uwzględnia wystąpienia słów i obniża wagę tych, które pojawiają się w wielu wiadomościach. Pomija kolejność słów i interpunkcję jako osobną cechę. `message_id` posłuży do połączenia wyników z danymi, a `label` do uczenia i oceny. [Reprezentacja tekstu w scikit-learn](https://scikit-learn.org/stable/modules/feature_extraction.html#text-feature-extraction)

Wybrałem **regresję logistyczną**, bo jest dla mnie prosta do zrozumienia i pozwala oszacować prawdopodobieństwo klasy. Model dopasuje wagi cech tak, by na przykładach uczących rozdzielać `ham` i `spam`. Obsługuje rzadkie wektory TF-IDF, a regularyzacja ogranicza nadmierne dopasowanie wag do małej próbki. Alternatywą jest **wielomianowy naiwny Bayes**. Jest prosty i szybki, naturalnie współpracuje ze zliczeniami słów i można go też wypróbować z TF-IDF. Opiera się jednak na uproszczeniu, że w danej klasie cechy słów są od siebie warunkowo niezależne. Na początek wybieram model liniowy z oszacowaniem klasy, na którym łatwo omówić wpływ słów na decyzję. [Regresja logistyczna](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html) · [Wielomianowy naiwny Bayes](https://scikit-learn.org/stable/modules/generated/sklearn.naive_bayes.MultinomialNB.html)

## 3. Kroki i zależności

1. **Odczyt danych.** Wczytam oba CSV parserem rozumiejącym pola wielowierszowe. Zachowam pliki kursowe i przypisanie wiadomości do zbiorów. Do pracy modelu przygotuję tekst, a etykiety i identyfikatory zachowam obok niego.
2. **Uczenie na `train.csv`.** Dopasuję słownik i wagi TF-IDF na tekstach treningowych. Model dostanie tak obliczone wektory oraz znane etykiety. Po uczeniu zapiszę razem dopasowany TF-IDF, model i regułę zamiany jego wyniku na etykietę. Pozwoli to użyć dokładnie tego samego przekształcenia po ponownym wczytaniu. [Zasady unikania przecieku danych](https://scikit-learn.org/stable/common_pitfalls.html#data-leakage)
3. **Przewidywanie na `validation.csv`.** Wczytam zapisane elementy i przekształcę tekst 60 wiadomości słownikiem i wagami z treningu. Podczas przewidywania wejściem jest sam tekst. Zapiszę `message_id`, przewidywaną etykietę i wynik modelu dla spamu, żeby móc sprawdzić każdą wiadomość osobno.
4. **Porównanie.** Połączę przewidywania z etykietami walidacyjnymi po `message_id`. Sprawdzę, czy każda wiadomość ma dokładnie jedną odpowiedź. Zachowam zestawienie etykiet i przewidywań oraz obliczone miary. Tę samą kolejność zastosuję do nowej wiadomości, przy czym znana etykieta jest potrzebna dopiero do oceny.

## 4. Planowana ocena

W macierzy pomyłek rozpiszę trafienia i oba rodzaje błędów. **Fałszywy alarm** to wiadomość `ham` oznaczona jako `spam`, a **przeoczony spam** to `spam` oznaczony jako `ham`. Większym kosztem jest dla mnie fałszywy alarm, bo mogę przeoczyć ważną wiadomość, podczas gdy spam w skrzynce mogę usunąć ręcznie.

- **Odsetek fałszywych alarmów** — ile z 40 prawidłowych wiadomości model oznaczył jako spam.
- **Precyzja dla spamu** — jaka część wiadomości oznaczonych przez model jako spam faktycznie nim jest.
- **Czułość dla spamu** — ile z 20 rzeczywistych spamów wykryto. Pokażę też liczbę przeoczonych.

Jako punkt odniesienia użyję reguły „zawsze `ham`”. Przy tych proporcjach dałaby 40 poprawnych odpowiedzi na 60, czyli ok. 67% trafności, przy zerowej wykrywalności spamu. To wynik obliczony z liczebności klas, bez uruchamiania modelu.

## 5. Niewiadome i możliwe korekty

- **Podobne wiadomości.** Porównanie sprawdziło powtórzenia pełnego tekstu według podanej reguły. README zaznacza, że podobne wątki mogły pozostać. Przed interpretacją oceny sprawdzę bliskie podobieństwa w osobnej analizie z zachowaniem podziału. Jeśli wiele wyników dotyczy powiązanych wiadomości, opiszę to jako ograniczenie i do niezależnego pomiaru użyłbym w przyszłości osobnego zbioru.
- **Przydatność pojedynczych słów.** Przed końcową oceną obejrzę błędy z wewnętrznych prób na danych treningowych. Jeśli sens wiadomości regularnie ginie bez sąsiedztwa słów, porównam wariant z parami kolejnych słów. W każdej próbie dopasuję TF-IDF wyłącznie na części użytej do uczenia.
- **Kompromis błędów i zakres wyniku.** Jeżeli próby na danych treningowych pokażą dużo fałszywych alarmów, sprawdzę na tych danych, czy ostrożniejsza reguła oznaczania spamu zmniejsza ten koszt i ile spamu wtedy pozostaje niewykryte. Zbiór walidacyjny posłuży do oceny ustalonego rozwiązania. Wynik będzie dotyczył małego, historycznego zbioru z ustalonymi proporcjami, więc ocena współczesnej poczty wymagałaby osobnych aktualnych danych.
