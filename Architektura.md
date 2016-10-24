Klient:

Aplikacja Android. Być może z użyciem Xamarin - wtedy za darmo też WUP
Przy starcie appka sprawdza czy ma zachowany GUID w local storage. Jeśli nie to toworzy nowy. Łączy się do serwera podając swój GUID i pobiera archiwalne wpisy. 

O określonych w konfiguracji porach wyświetla monit o dokonanie pomiaru. User wpisuje dane po czym klient wysyła je na serwer.

Serwer:

POST /measurement/GUID
Zapisuje pomiar

GET /measurement/GUID
Pobiera historię pomiarów

GET /GUID
Wyświetla panel z historią i pomiarami

GET /report/GUID
Przygotowuje raport do druku

Autoryzacja mogła by się odbywać na podstawie push notification:

Kiedy user przegląda dane na swoim telefonie to jest OK. Kiedy natomiast próbuje wbić przez przeglądarkę to dostaje push notification z jednorazowym kodem który da mu dostęp