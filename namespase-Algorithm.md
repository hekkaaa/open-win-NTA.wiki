# StatisticAlgorithm
[Static]

Рассчитывает необходимые соотношения для вывода статистики по хосту.

### Методы
- `RateLosses(double a, double b)` - _расчет соотношения потерь от общего количества отправленных потерь. **Формула**: `c = b * 100 / a;`_ [public, static, return double]

- `UpdateMinMaxPing(Base.BaseIp ip, uint ping)` - _Проверка новой информации о задержке до хоста с предыдущими данными. Замена min и max значений если они превышены новым._ [public, static, void]

- `MeanPing(Base.BaseIp ip)` - Получение средней задержки. Формула: `ip.middlePing = result / ip.PingDelay.Count;` [public, static, void]