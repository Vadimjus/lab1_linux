## Отчет лабораторная работа 1 

1. Создаем новый файл с именем `script.bash`:

<img width="406" height="48" alt="Снимок экрана 2026-01-14 131127" src="https://github.com/user-attachments/assets/30b52dd1-025a-4456-8bac-34fdc7d15003" />

<img width="891" height="551" alt="Снимок экрана 2026-01-14 132244" src="https://github.com/user-attachments/assets/3b51121f-19c9-4d07-ae87-7584a3ab5c92" />

2. Открываем наш файл `script.bash` в редакторе с помощь терминала:

3. Вписываем в файл `script.bash ` скрипт, который будет выводить приветственное сообщение в терминале:

<img width="891" height="119" alt="Снимок экрана 2026-01-14 131646" src="https://github.com/user-attachments/assets/82d395dd-3297-48f3-933b-f5bf952123a0" />

4. Вызываем наш bash-скрипт:

<img width="686" height="62" alt="Снимок экрана 2026-01-14 131531" src="https://github.com/user-attachments/assets/3224fcc3-c3eb-4dec-9575-922463a84f7d" />


### Задача:

Модифицируйте файл `script.bash` так, чтобы при его запуске в терминале в виде:

`bash script.bash Vasya Pupkin`

программа выводила:

`Welcome, Vasya Pupkin`

### Решение:

Снова открываем наш файл со скриптом и переписываем код на следующий:

<img width="404" height="24" alt="Снимок экрана 2026-01-14 131127" src="https://github.com/user-attachments/assets/b44847c2-72c9-45f2-8547-2a2d270d6203" />

<img width="892" height="125" alt="Снимок экрана 2026-01-14 131732" src="https://github.com/user-attachments/assets/9c4c287b-acda-4391-aa04-600c0ecfcbd2" />

Функция `$*` считывает информацию напрямую из терминала, добавляя ее в функцию `echo` в нашем скрипте, на выходе мы получаем:

<img width="452" height="45" alt="Снимок экрана 2026-01-14 131834" src="https://github.com/user-attachments/assets/ce313486-40c3-4a17-a344-5a1fc288bb86" />
