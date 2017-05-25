# Zadanie 2

Należy stworzyć klasy encji wraz z mapowaniami JPA dla aplikacji spełniającej poniższe wymagania.

1) Uczniowie
- listowanie wszystkich uczniów
- listowanie uczniów przypisanych do grupy (klasy)
- możliwość dodawania nowych uczniów
- możliwość przypisywania uczniów do grup (klas)
- lista grup (klas)
- definiowanie nowych grup (klas)

2) Zajęcia
- lista zajęć
- możliwość definiowania nowych zajęć
- możliwość określenia dnia i godziny zajęć (cyklicznie, np. każdy poniedziałek o godzinie 13:00)
- możliwość przypisania, który uczeń chodzi na jakie zajęcia
- listowanie zajęć, które odbywają się w określonym dniu (np. dzisiejszym)
- listowanie uczniów chodzących na dane zajęcia
- określanie, który uczeń był na zajęciach w danym dniu
- listowanie uczniów, którzy byli na zajęciach w danym dniu
- listowanie uczniów, którzy nie byli na zajęciach w danym dniu, a są na nie zapisani

Encje nie muszą posiadać szczegółowych danych np. ucznia czy zajęć, wystarczy nazwa ucznia, nazwa zajęcia, nazwa grupy.
Należy większą wagę zwrócić na pozostałe atrybuty encji, które pozwolą na zrealizowanie pełnej funkcjonalności aplikacji.
Warto zwrócić uwagę na to, że dane historyczne (np. kto był na jakich zajęciach o danej godzinie) powinny zostać zachowane, nawet po zmianie aktualnych danych (np. godziny prowadzenia zajęć, bądź wypisanie ucznia z danych zajęć).