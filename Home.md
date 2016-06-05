WEWNĘTRZNY SYSTEM DLA FIRMY
* rezerwacja sal
* kalendarz firmowy (eventy delegacje, nieobecności)
* sygnalizacja wolnych miejsc parkingowych
* logowanie godzin pracy
* system rezerwacji multisport i luxmed
* wnioski urlopowe
* przydział zadań
* komunikator
* grupy projektowe
* naliczanie premii i nadgodzin
* system awansów
* punkty za pomoc (nagroda specjalna, max 5 na pracownika)

***
* lista userow http://localhost:8000/api/rest/v1/users/[session-id]/
* dane o userze http://localhost:8000/api/rest/v1/users/[session-id]/[user-id]/
* lista pokoi http://localhost:8000/api/rest/v1/rooms/[session-id]/
* dane o pokoju http://localhost:8000/api/rest/v1/rooms/[session-id]/[room-id]/
* rezerwacja pokoju http://localhost:8000/api/rest/v1/rooms/[session-id]/[room-id]/register?start=[timestamp]&end=[timestamp]
* lista miejsc parkingowych http://localhost:8000/api/rest/v1/parkspots/[session-id]/
* zajecie miejsca parkingowego http://localhost:8000/api/rest/v1/parkspots/[session-id]/[parkspot-id]/take/
* zwolnienie miejsca parkingowego http://localhost:8000/api/rest/v1/parkspots/[session-id]/[parkspot-id]/free/
* lista kuponow na zarcie http://localhost:8000/api/rest/v1/food/[session-id]/
* dane kuponu na zarcie http://localhost:8000/api/rest/v1/food/[session-id]/[ticket-id]
* lista grup projektowych http://localhost:8000/api/rest/v1/groups/[session-id]/
* dane grupy projektowej http://localhost:8000/api/rest/v1/groups/[session-id]/[group-id]/
* lista taskow http://localhost:8000/api/rest/v1/tasks/[session-id]/
* dane taska http://localhost:8000/api/rest/v1/tasks/[session-id]/[task-id]/
* dodanie komentarza do taska http://localhost:8000/api/rest/v1/tasks/[session-id]/[task-id]/comment/?text=[comment]
* dodanie nowego taska http://localhost:8000/api/rest/v1/tasks/[session-id]/add/?name=[text]&description=[text]&start=[timestamp]&deadline=[timestamp]
* aktualizacja taska http://localhost:8000/api/rest/v1/tasks/[session-id]/[task-id]/update/[ P A R A M E T R Y]
Dostepne parametry: name, description, deadline, done, add_member, role (parametry sa opcjonalne, ale jesli uzyty jest add_member to musi wystapic tez role)
* lista rol uzytkownikow http://localhost:8000/api/rest/v1/roles/[session-id]/
* dawanie punktow http://localhost:8000/api/rest/v1/users/[session-id]/[user-id]/kudos/?points=[points] (aktualny uzytkownik przekazjue punkty uzytkownikowi spod user-id)
* lista eventow http://localhost:8000/api/rest/v1/events/[session-id]/
* dane eventu http://localhost:8000/api/rest/v1/events/[session-id]/[event-id]/
* dodanie nowego eventu http://localhost:8000/api/rest/v1/events/[session-id]/add/?name=[text]&note=[text]&start=[timestamp]&end=[timestamp]&place_int=[room-id] _ALBO_ place_ext=[text]&private=[true/false]&type=[event-type-id]
* aktualizacja eventu http://localhost:8000/api/rest/v1/events/[session-id]/[task-id]/update/[ P A R A M E T R Y]
Dostepne parametry: name, note, start, end, place_int, place_ext, private, type, add_member, role (parametry sa opcjonalne, ale jesli uzyty jest add_member to musi wystapic tez role)
* lista typow eventow http://localhost:8000/api/rest/v1/events/[session-id]/types/
* dane typu eventu http://localhost:8000/api/rest/v1/events/[session-id]/types/[event-type-id]/
* wylogowanie localhost:8000/api/rest/v1/logout/[session-id]/
* lista wiadomosci dla aktualnego uzytkownika http://localhost:8000/api/rest/v1/messages/[session-id]/
* dane wiadomosci http://localhost:8000/api/rest/v1/messages/[session-id]/1/
* wyslanie wiadomosci http://localhost:8000/api/rest/v1/messages/[session-id]/write/?to=[user-id]&text=[text]
* start liczenia czasu http://localhost:8000/api/rest/v1/time_start/[session-id]/
* stop liczenia czasu http://localhost:8000/api/rest/v1/time_stop/[session-id]/