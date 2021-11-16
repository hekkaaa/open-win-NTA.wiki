# LogAppend
[NoStatic]

Формирует в лог все что прилетает ему в string формате.

### Методы:
- `Log(string logMessage)` - _Записывает в существующий файл прилетающую информацию или создает новый и записывает._ [public, static, void]

### Принцип работы:
По пути `..\..\..\..\ConsoleApp-open-win-NTR\Logfiles\Logs.txt` ищет файл и записывает или создает там файл **Logs.txt**. 
Добавляет время и дату `DateTime.Now.ToLongTimeString()} {DateTime.Now.ToLongDateString()` записи и следующей строчкой полученную информацию из аргумента `string logMessage`.