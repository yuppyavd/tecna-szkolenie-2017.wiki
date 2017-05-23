# Zadanie 1

Aplikacja powinna pozwalać na wprowadzenie wyrażenia matematycznego w polu tekstowym. Za pomocą przycisku w interfejsie użytkownika zawartość pola ma być wysłana na serwer, gdzie zostanie zapisana. Drugi przycisk w interfejsie powinien wysyłać prośbę o obliczenie zapisanego wyrażenia, a po otrzymaniu wyniku odpowiedź powinna być wyświetlona w drugim polu tekstowym.

## Założenia

- przesyłanie komunikatów powinno odbywać się za pomocą serwisu GWT RPC
- wyrażenie może być zapisywane w pamięci (np. pole statyczne)
- wyrażenie może mieć z góry ustaloną składnię (np. a + b, a - b, a * b, a / b)
- dodatkowo: zapis wyrażenia w bazie danych za pomocą JPA
- dodatkowo: przetwarzanie dowolnych wyrażeń zgodnych ze składnią Java/Groovy