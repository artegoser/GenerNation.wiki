Группа Функций gensteam позволяет генерировать стим ключи.
Код ниже показывает как нужно обращаться с функцией gensteam1-3.


1. `import genernation.GenerNationRU as gn`

1. `#все функции gensteam от 1 до 3 имеют одинаковые настройки в коде ниже вы можете узнать какие именно это настройки`
1. `gensteam1 = gn.gensteam1(output="no или yes", outprint="no или yes", namefile="genernation.txt")`
1. `gensteam2 = gn.gensteam2(output="no или yes", outprint="no или yes", namefile="genernation.txt")`
1. `gensteam3 = gn.gensteam3(output="no или yes", outprint="no или yes", namefile="genernation.txt")`

1. `#output имеет два значения да или нет(на английском) эта настройка может выводить все что создает функция в файл название файла это namefile`
1. `#если включена функция outprint то функция будет выводить все в коммандную строку`
1. `#давайте напишем мини программу которая будет генерировать стим ключи всех трех видов`
1. `#я буду использовать стандартные значения которые не выводят ничего в файл и не печатают автоматически вывод`

1. `gensteam1 = gn.gensteam1()`
1. `gensteam2 = gn.gensteam2()`
1. `gensteam3 = gn.gensteam3()`

1. `print(gensteam1)`
1. `print(gensteam2)`
1. `print(gensteam3)`

1. `#вывод:`
1. `#UUGO4-QHJLK-FHIOB`
1. `#W3ZF7-OF0J2-JAY1P-H70FB-ESSXW`
1. `#SQWRJ05VUAGIGO8 02`

1. `#вместе мы изучили эту группу функций и написали программу`