# BaseLoop
[**NoStatic**]

Класс запускающий цикл сбора данных и вывода в консоль.
### Методы:

- **LoopStatistics(List<Base.BaseIp> list)** - _запускает бесконечный цикл ICMP запросов до хостов из списка и сбор информации по их результату._ [**private**, **void**]
- **FillingPropertyBaseIp**(List<Base.BaseIp> list) - _Заполняет все экземпляры класса через свойство Ip._ [**private**, **void**]
- **CreateBaseIpList**(string host) - _Создает N экземпляров класса Base.BaseIp() от числа хопов._ [**private**, return **List<Base.BaseIp>**]
- **ConvertTableFormat**(string host) - _Делает трассировку хоста с помощью `(List<IPAddress>)Network.TraceRoute.GetTraceRoute(host)` + конверт формата `List<IPAddress>` полученного из `List<IPAddress>)Network.TraceRoute.GetTraceRoute(host)` для корректной работы дальше по коду._ [**private**, return **List<string>**]

### Поля класса:
- **List<string> _ipList** - Содержит список экземпляров класса каждого IP из трассировки.

### Упрощенная схема работы:
`BaseLopp(host)` => `Network.CheckAvailability(host)` =>  `CreateBaseIpList(host)` (=> ConvertTableFormat ) return **list** => `FillingPropertyBaseIp(list)` => `LoopStatistics(list)` =>  `LoopStatistics(List<Base.BaseIp> list)` => Foreach (`Network.IcmpPing ping = new Network.IcmpPing();` => `PingReply result = ping.IcmpRequest(ip.Ip))` => `Algorithm.StatisticAlgorithm.RateLosses(ip.counterPacket, ip.counterLossPacket)` =>`View.ViewConsole view = new View.ViewConsole(list)`;

### Подробнее
Создаем экземпляр главного класса `BaseLopp(host)` => создание экземпляра  `Network.CheckAvailability()` Делает проверку доступности хоста => проверка if/else с помощью метода класса .CheckStatus() => `CreateBaseIpList(host)` в начале запускает метод `ConvertTableFormat(string host)` который делает трассировку до хоста и возвращаем List<string> со списком IP. Следом по **Count** делаем такое же количество экземпляров класса `Base.BaseIp()` в `List<Base.BaseIp> list` и возвращаем его => `FillingPropertyBaseIp(List<Base.BaseIp> list)` заполняет циклом поля классов через свойства **.HostName** и **.Ip**. => `LoopStatistics(List<Base.BaseIp> list)` запускается бесконечный цикл **while(true)** в методе. Делается ICMP запросы до хостов из передаваемого списка **list** `Network.IcmpPing ping = new Network.IcmpPing()` и `PingReply result = ping.IcmpRequest(ip.Ip)`, далее обрабатываются через if\else результаты, через свойство **.Status** и ошибки. => `Algorithm.StatisticAlgorithm.RateLosses(ip.counterPacket, ip.counterLossPacket)` Запускается алгоритм подсчета потерь через свойства get каждого экземпляра в списке => `Thread.Sleep(200)` намеренная задержка => Цикл foreach кончается => `View.ViewConsole view = new View.ViewConsole(list)` данные улетают на консоль.
 

***

# BaseIp
[**NoStatic**]

Класс используется для хранения данных по каждому хосту из списка трассировки.
### Поля класса:

- `Ip` - _Ip адрес._ [string]
- `Port `- _Порт хоста_ [string]
- `percentLoss`- _Процент потерь до хоста_ [double]
- `minPing`- _Минимальный пинг_ [int]
- `middlePing`- Средняя задержка [int]      
- `maxPing`- _Максимальный пинг_ [int]
- `HostName`- _Имя хопа_ [string]
- `_pingDelay`- _Список всех значений задержки до хопа от начала до момента запроса информации по нему_ [List<uint>, **PRIVATE**]
- `counterPacket`- _Всего отправленный пакетов ICMP к хосту_ [int]
- `counterLossPacket`- _Количество отсутствия ICPM ответа от хоста_ [int]

### Свойства класса
- `PingDelay `- обращается к полю `_pingDelay`.