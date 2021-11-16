# CheckAvailability
[**NoStatic**]

Класс используется для проверки доступности хоста. 
### Поля класса
- `host` - _IP хоста._ [ string ]
- `message ` - _Записывается ответ при Exception из поля .Message + свои дополнения. Используется для записи в лог файла. default значение = "OK"_ [ string ]

### Свойства класса

- `Info` - содержит только **get** и обращается к полю `message`.

### Принцип работы:
Делает 4 ICMP запроса через `PingReply result = ping.IcmpRequest(this.host, 3000)` => если хотя бы 1 успешен то хост считает доступным. Иначе выдается в консоль **"Отсутствует подключение к интернету, либо адрес не существует"** + запись в лог + остановка работы программы.


***

# DnsInfo
[**Static**]

Класс для получения информации о Hostname, Aliases и AddresList указанного хоста.

### Методы
- `DnsHostname(string host)` - _`Dns.GetHostEntry(host).HostName` возвращает имя, а не IP адрес, если его нет то возвращаем пустое поле string "\t"._ [**public**, return **string**]

- `DnsAliases(string host)`- _ `Dns.GetHostEntry(host).Aliases` возвращает аллиасы хоста если они есть, при отсутствии таковых срабатывает Exception, информация помещается в лог_ [**public**, return **string[]**]

- `DnsAddressList(string host)`- _`Dns.GetHostEntry(host).Location` возвращает адрес листы хоста если они есть, при отсутствии таковых срабатывает Exception, информация помещается в лог_ [**public**, return **IPAddress[]**]

### Принцип работы:
С помощью **.Net** статического класса **Dns** получаем информацию через свойства .Hostname например. Добавляем в аргументы нужный IP в string значении.
***

# IcmpPing
[**NoStatic**]

Формирование и реализация ICMP запроса до указанного хоста.

### Методы
- `IcmpRequest()` - _(перегрузка) обрабатывает только ошибку `throw new NotImplementedException()`_ [**internal**, **void**]

- `IcmpRequest(string hosname)` - _принимает ip в качестве string и вызывает private метод `IcmpRequestMethod()`_ [**public**, return **PingReply**]

- IcmpRequest(string hosname, int timeout) - принимает ip в качестве string + время ожидания ICMP ответа от хоста. Вызывает private метод - -`IcmpRequestMethod()`_ [**public**, return **PingReply**]

- `IcmpRequestMethod(string hosname, int timeout)` -  _Совершает 1 ICMP запрос к указанному хосту `PingReply res = ping.Send(hosname, timeout)`, обрабатывает Exception._ [**private**, return **PingReply**]

- `IcmpRequestMethod(string hosname, int timeout)` -  _Совершает 1 ICMP запрос к указанному хосту с ожиданием ответа как указанно timeout `PingReply res = ping.Send(hosname, timeout)`, обрабатывает Exception._ [**private**, return **PingReply**]

- `IcmpRequestMethod(string hosname)` -  _Совершает 1 ICMP запрос к указанному хосту с ожиданием ответа timeout в 1000 по умолчанию `PingReply res = ping.Send(hosname, timeout)`, обрабатывает Exception._ [**private**, return **PingReply**]

### Принцип работы:
Получаем IP адрес и с помощью создания экземпляра класса **.Net** делаем **ICMP** запрос `PingReply res = ping.Send(hosname, timeout)`. Далее обрабатываем информацию через Exception или возвращаем полученную информацию в виде типа **PingReply**

***

# TraceRoute
[**NoStatic**]

Создание списка хопов до указанного хоста.

### Поля класса
- `Data` - содержит "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa" что в переводе на **byte**считается как 32 byte. Нужен для "веса" пакета ICMP   [conxt, string, PRIVATE]

### Методы
- `GetTraceRoute(string hostNameOrAddress)` - _Запускает private `GetTraceRoute(hostNameOrAddress, 1)` нужен лишь для принятия hostname_. [**public**, static, return **IEnumerable<IPAddress>**]

-  GetTraceRoute(string hostNameOrAddress, int ttl) - Формирует ICMP и записывает результат в виде Ip адреса в LIST. [**private**, static, return **IEnumerable<IPAddress>**]

### Принцип работы:
Делает ICMP запрос с ttl 1, timeout 10000 и весом пакета в 32 byte. Повторяет запрос делая ttl+1 каждый раз пока не дойдем до указанного хоста. Тем самым получаем List с Ip адресами до хоста. Она же и таблица трассировки.