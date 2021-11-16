# BaseLoop
Класс запускающий цикл сбора данных и вывода в консоль.
### Содержит внутренние Методы:

- **LoopStatistics(List<Base.BaseIp> list)** - _запускает бесконечный цикл ICMP запросов до хостов из списка и сбор информации по их результату._ [**private**, **void**]
- **FillingPropertyBaseIp**(List<Base.BaseIp> list) - _Заполняет все экземпляры класса через свойство Ip._ [**private**, **void**]
- **CreateBaseIpList**(string host) - _Создает N экземпляров класса Base.BaseIp() от числа хопов._ [**private**, return **List<Base.BaseIp>**]
- **ConvertTableFormat**(string host) - _Делает трассировку хоста с помощью `(List<IPAddress>)Network.TraceRoute.GetTraceRoute(host)` + конверт формата `List<IPAddress>` полученного из `List<IPAddress>)Network.TraceRoute.GetTraceRoute(host)` для корректной работы дальше по коду._ [**private**, return **List<string>**]

Поле класса:
- **List<string> _ipList** - Содержит список экземпляров класса каждого IP из трассировки.

### Упрощенная схема работы:
`BaseLopp(host)` => `Network.CheckAvailability(host)` =>  `CreateBaseIpList(host)` (=> ConvertTableFormat ) return **list** => `FillingPropertyBaseIp(list)` => `LoopStatistics(list)` =>  `LoopStatistics(List<Base.BaseIp> list)` => Foreach (`Network.IcmpPing ping = new Network.IcmpPing();` => `PingReply result = ping.IcmpRequest(ip.Ip))` => `Algorithm.StatisticAlgorithm.RateLosses(ip.counterPacket, ip.counterLossPacket)` =>`View.ViewConsole view = new View.ViewConsole(list)`;

### Подробнее
Создаем экземпляр главного класса `BaseLopp(host)` => создание экземпляра  `Network.CheckAvailability()` Делает проверку доступности хоста => проверка if/else с помощью метода класса .CheckStatus() => `CreateBaseIpList(host)` в начале запускает метод `ConvertTableFormat(string host)` который делает трассировку до хоста и возвращаем List<string> со списком IP. Следом по **Count** делаем такое же количество экземпляров класса `Base.BaseIp()` в `List<Base.BaseIp> list` и возвращаем его => `FillingPropertyBaseIp(List<Base.BaseIp> list)` заполняет циклом поля классов через свойства **.HostName** и **.Ip**. => `LoopStatistics(List<Base.BaseIp> list)` запускается бесконечный цикл **while(true)** в методе. Делается ICMP запросы до хостов из передаваемого списка **list** `Network.IcmpPing ping = new Network.IcmpPing()` и `PingReply result = ping.IcmpRequest(ip.Ip)`, далее обрабатываются через if\else результаты, через свойство **.Status** и ошибки. => `Algorithm.StatisticAlgorithm.RateLosses(ip.counterPacket, ip.counterLossPacket)` Запускается алгоритм подсчета потерь через свойства get каждого экземпляра в списке => `Thread.Sleep(200)` намеренная задержка => Цикл foreach кончается => `View.ViewConsole view = new View.ViewConsole(list)` данные улетают на консоль.
 

# BaseIp
"Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum."
