Данный скрипт предназначен для создания резервных копий файла описания DNS-zone.

Резервные копии по-умолчанию сохраняются в каталог /var/backups/godaddy/my.domain   
Если каталог не существует, то он будет создан.

Резервные копии хранятся 14 дней. При каждом запуске скрипта выполняется проверка временных меток файлов резервных копий и более старые удаляются.

Рекомендуется выполнять резервное копирование ежедневно средствами cron.daily

Скрипт [[gobackup.sh|gobackup.sh]] так же вызывается при каждом запуске [[godelete.sh|godelete.sh]] и [[gopatch.sh|gopatch.sh]] для выбранного домена перед началом изменений DNS-записей.

Manual mode - yes   
Для запуска скрипта в "ручном" режиме нужно в командной строке в качестве аргумента указать значение "all" или имя DNS-домена для которого нужно выполнить резервное копирование.
При запуске скрипта с аргументом "all" будет выполнено резервное копирование файлов описания DNS-zone для всех активных доменов для учётной записи GoDaddy:

    $ gobackup.sh all
    Start backup procedure
    Finishing backup for mydomain.consulting dns-zone
    Finishing backup for mydomain.energy dns-zone
    Finishing backup for mydomain.net dns-zone
    Finishing backup for my.domain dns-zone
    Finishing backup for mydomain.com dns-zone
    Finishing backup for mydomain.org dns-zone
    Finishing backup for mydomain.cloud dns-zone
    Finishing backup for mycloud.com dns-zone
    Finishing backup for mydomain.pro dns-zone
    Finishing backup for mydomain.bz dns-zone
    Goodbye!

В случае указания в качестве аргумента конкретного DNS-домена, то будет выполнено резервное копирование только для этого DNS-домена.

Если при указании конкретного домена была допущена ошибка, то скрипт выявит это и завершиться с соответствующим сообщением:

    $ gobackup.sh mail.ru
    Вы ввели не правильное dns-имя домена
    Запустите программу без аргументов для перехода в интерактивный режим

Interactive mode - yes   
Для перехода в интерактивный режим достаточно запустить в командной строке данный скрипт без аргументов:

    $ gobackup.sh
    Вы запустили программу для создания резервных копий активных dns-доменов,
    через API GoDaddy
    Для продолжения выберите номер строки с именем требуемого dns-домена
    1) mydomain.consulting  7) mydomain.cloud
    2) mydomain.energy      8) mycloud.com
    3) mydomain.net         9) mydomain.pro
    4) my.domain           10) mydomain.bz
    5) mydomain.com        11) quit
    6) mydomain.org
    #? 11
    Goodbye!

После запуска скрипта будет выполнена проверка и выявление всех активных DNS-доменов для учётной записи GoDaddy. После чего будет предложено выбрать какой-либо один из активных DNS-доменов для создания резервной копии его файла описания DNS-zone.   
После выбора номера выбранного домена или команда "quit" будет выполнена запрошенная операция и работа программы будет завершена.
