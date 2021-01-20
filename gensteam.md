Группа Функций gensteam позволяет генерировать стим ключи.
Код ниже показывает как нужно обращаться с функцией gensteam1-3.


    import genernation.GenerNationRU as gn

    #все функции gensteam от 1 до 3 имеют одинаковые настройки в коде ниже вы можете узнать какие именно это настройки
    gensteam1 = gn.gensteam1(output="no или yes", outprint="no или yes", namefile="genernation.txt")
    gensteam2 = gn.gensteam2(output="no или yes", outprint="no или yes", namefile="genernation.txt")
    gensteam3 = gn.gensteam3(output="no или yes", outprint="no или yes", namefile="genernation.txt")

    #output имеет два значения да или нет(на английском) эта настройка может выводить все что создает функция в файл название файла это namefile
    #если включена функция outprint то функция будет выводить все в коммандную строку
    #давайте напишем мини программу которая будет генерировать стим ключи всех трех видов
    #я буду использовать стандартные значения которые не выводят ничего в файл и не печатают автоматически вывод

    gensteam1 = gn.gensteam1()
    gensteam2 = gn.gensteam2()
    gensteam3 = gn.gensteam3()

    print(gensteam1)
    print(gensteam2)
    print(gensteam3)

    #вывод:
    #UUGO4-QHJLK-FHIOB
    #W3ZF7-OF0J2-JAY1P-H70FB-ESSXW
    #SQWRJ05VUAGIGO8 02

    #вместе мы изучили эту группу функций и написали программу