1) Скачиваем установочный файл MssqlLocalDb тут https://www.microsoft.com/en-us/download/details.aspx?id=29062
На странице жмем Download, заем в списке ставим галочку ТОЛЬКО на ENU\x64\SqlLocalDB.MSI

2) Запускаем скачанный файл и устанавливаем SqlLocalDb
3) В Visual studio открываем вкладку "View" там нажимаем на "Server explorer" 
![](http://joxi.ru/eAOMywdhxKop8m.jpg)

4) В появившемся окне пишем на строке Data Connection нажимаем правой кнопкой мыши и выбираем "Create new sql database"
и пишем там параметры как на скрине ниже
![](http://joxi.ru/1A51w8ohn6RGEA.jpg)

Действиями выше будет создана локальная база данных для нашего приложения.

Затем нужно открыть Package Manager Console (В поиске visual studio можно найти путем ввода слова Package)
![](http://joxi.ru/E2pLJaqT9p6GO2.jpg)

Снизу откроется окно.
Сначала выбираем проект по умолчанию "Food.EntityFramework" затем 
вводим команду EntityFrameworkCore/Update-Databae и нажимаем enter
Получим такую штуку
![](http://joxi.ru/Drllyd0Hvz8y5r.jpg)

Таким образом мы накатили наши скрипты миграции на созданную базу данных и привели ее в актуальное для приложения состояние