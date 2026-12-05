# Отчёт по Git Flow

Страница описывает TaskFlow, поскольку отдельного ТЗ на содержание не было. Chrome загрузил HTML и CSS без ошибок при ширине 390 и 1280 пикселей.

main хранит релизы, develop принимает выполненные задачи. Feature ответвляется от develop и возвращается через PR. Release идёт из develop в main и обратно. Hotfix ответвляется от main и возвращается в обе линии.

В двух feature-ветках изменена одна строка sandbox/hello.txt. Git отметил файл конфликтным. Итоговое приветствие сохраняет назначение из обеих версий.
9f0e823 merge: combine API and Git lab greetings

Hotfix исправляет опечатку в sandbox/hello.txt. Два слияния выполнены в отдельной локальной копии. git merge-base --is-ancestor подтвердил наличие исправления в обеих линиях.

~~~text
*   20d2009 (main) merge: hotfix into main
|\
| | * ebe6147 (HEAD -> develop) merge: hotfix into develop
| |/|
|/|/
| * 2d055dc (origin/hotfix/Khuzina-Dilyara-typo, origin/HEAD, hotfix/Khuzina-Dilyara-typo) fix: correct greeting typo
|/
* a81aca8 (origin/main, origin/develop) chore: initialize Git Flow lab
~~~

Для подготовки и проверок использован Codex.
