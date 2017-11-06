Данный скрипт предназначен для просмотра текущего состояния файла описания DNS-zone.

Manual mode - yes  
В "ручном" режиме можно в качестве аргумента командной строки указать имя DNS-домена как в приведённом выше примере https://github.com/kern-panic/godaddy-api/wiki

Если домен, указанный в качестве аргумента соответствует учётной записи по-умолчанию и имеет статус "ACTIVE", то скрипт выведет файл описания DNS-zone. В противном случае будет выведено сообщение об ошибке и предложено запустить скрипт в интерактивном режиме.

Interactive mode - yes  
В интерактивном режиме будет предложено выбрать один из вариантов доменов, имеющих статус "ACTIVE".
Для продолжения необходимо ввести номер требуемого варианта и ввести Enter:

    $ golist.sh
    Вы запустили программу для просмотра файла описания dns-zone активных dns-доменов,
    через API GoDaddy
    Для продолжения выберите номер строки с именем требуемого dns-домена
    1) mydomain.consulting  7) mydomain.cloud
    2) mydomain.energy      8) mycloud.com
    3) mydomain.net         9) mydomain.pro
    4) my.domain           10) mydomain.bz
    5) mydomain.com        11) quit
    6) mydomain.org
    #? 4
    Вы выбрали DNS-домен my.domain
    [{"type":"A","name":"@","data":"184.xxx.zzz.44","ttl":600}
    ,{"type":"A","name":"test","data":"159.xxx.zzz.118","ttl":3600}
    ,{"type":"CNAME","name":"email","data":"email.secureserver.net","ttl":3600}
    ,{"type":"CNAME","name":"ftp","data":"@","ttl":3600}
    ,{"type":"CNAME","name":"www","data":"@","ttl":3600}
    ,{"type":"CNAME","name":"_domainconnect","data":"_domainconnect.gd.domaincontrol.com","ttl":3600}
    ,{"type":"MX","name":"@","data":"mailstore1.secureserver.net","priority":10,"ttl":3600}
    ,{"type":"MX","name":"@","data":"smtp.secureserver.net","priority":0,"ttl":3600}
    ,{"type":"NS","name":"@","data":"ns45.domaincontrol.com","ttl":3600}
    ,{"type":"NS","name":"@","data":"ns46.domaincontrol.com","ttl":3600}
    ]
    Goodbye!
