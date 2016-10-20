**# 1.Tworzenie obiektów w bazie. #**

1. Tworzenie nowego użytkownika - argumentami metody są Stringi.

`		Dao dao = new Dao();

		dao.addUser(String userName, String userEmail, String userPassword);`

2. Tworzenie nowej postaci - pierwszy argumentem jest obiekt klasy User, następnymi dane wybrane przez użytkownika na etapie tworzenia postaci. W tabelach character_table, variable_table i door_table tworzone są rekordy z domyślnymi wartościami dla nowej postaci.

`		Dao dao = new Dao();

		dao.addCharacter(User user, String characterName, int gold, int agility, int stamina, int luck);`


**# 2. Pobieranie wartości danego pola. #**