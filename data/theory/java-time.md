## Карта понятий

```text
Instant ──atZone(zone)──▶ ZonedDateTime ──toInstant()──▶ Instant
LocalDateTime ──atZone(zone)──▶ ZonedDateTime
              └─atOffset(offset)──▶ OffsetDateTime ──toInstant()──▶ Instant
ZonedDateTime ──toOffsetDateTime()──▶ OffsetDateTime
```
LocalDateTime хранит местные поля. Для выбора момента добавь смещение или правила зоны. OffsetDateTime уже определяет момент, ZonedDateTime хранит ещё и ZoneId.

Три величины времени, три инструмента:

```text
  Момент (когда)   ── Instant, арифметика длительности  ── Duration (секунды/наносекунды)
  Календарь (какая дата) ── LocalDate/LocalDateTime ── Period (годы/месяцы/дни)
  Настенное время в зоне ── ZonedDateTime, plusDays/plusMonths (local time-line)
```

Величины времени: `Duration` = PnDTnHnMnS (только D и PT…), `Period` = PnYnMnWnD (Y/M/W/D). `Duration.parse("P1M")` — исключение.

## Выбор типа

- **Хранить и передавать момент** (createdAt, метки, БД, логи): `Instant` (на границе с внешними API — `OffsetDateTime`, он же ISO-8601 со смещением).
- **Расписания, встречи, «повтор завтра в 15:00»**: Храни местные поля, `ZoneId` и правило повторения. Для конкретного запуска вычисли момент по правилам зоны.
- **«Чистые» даты** (дата рождения, срок действия): `LocalDate`; месяц+год (карта) — `YearMonth`.
- **Строка без смещения — не момент.** Превращать её в момент можно только явно: `LocalDateTime.parse(s).atZone(zone)`.
- Ловушка для ревью: `LocalDateTime` в поле сущности «когда произошло» — баг: при смене зоны/переводе часов запись «поплывёт».

## Зоны и смещения

- `ZoneId.of("Europe/Moscow")` — регион с правилами (`ZoneRules`: когда и на сколько меняется смещение); `ZoneOffset.of("+03:00")` — фиксированное смещение.
- `zdt.withZoneSameInstant(z2)` — тот же момент, пересчитанные настенные поля (показ другому человеку).
- `zdt.withZoneSameLocal(z2)` — те же настенные поля, другой момент (почти всегда ошибка).
- Для показа пользователю вызови `instant.atZone(zone)` с зоной из профиля или запроса.

## Летнее время: gap и overlap

```text
  весна, gap:   02:00 ──скачок──▶ 03:00      02:xx не существует
                of(local, zone) для 02:30 → 03:30 с новым (летним) смещением, БЕЗ исключения
  осень, overlap: 02:00 ◀──откат── 03:00     02:xx наступает дважды
                of() по умолчанию → раннее («летнее») смещение;
                переключить: withEarlierOffsetAtOverlap() / withLaterOffsetAtOverlap()
```

- Проверка существования времени: `zone.getRules().getValidOffsets(localDateTime)` (пусто = gap, два = overlap).
- «Начало дня в зоне»: `LocalDate.atStartOfDay(zone)` — если полуночи нет, вернёт первый валидный момент (например 01:00). Не собирать 00:00 со смещением вручную.

## Wall clock vs elapsed

- Дата-единицы (`plusDays`, `plusMonths`, `ChronoUnit.DAYS`) на `ZonedDateTime` — **local time-line**: «завтра в то же время».
- Время-единицы (`plusHours`, `plus(Duration)`) — **instant time-line**: «ровно через N реальных часов».
- В сутки с переводом на один час `plusDays(1)` может дать 23 или 25 часов прошедшего времени между начальным и конечным моментом. `plusHours(24)` добавит ровно 24 часа.
- «То же число через месяц»: одна прибавка от исходной даты. Цепочки `plusMonths(1).plusMonths(1)` с 31-го числа «теряют» день (в невисокосном году 31.01 → 28.02 → 28.03). Последний день месяца: `date.with(TemporalAdjusters.lastDayOfMonth())`.

## Clock и тестируемость

- Для текущего момента или даты используй перегрузки с `Clock`. В код — `Instant.now(clock)`, `Clock` внедряй как зависимость. Для длительности внутри JVM используй разность показаний `System.nanoTime()`.
- Тесты: `Clock.fixed(instant, zone)` — замороженное время; `Clock.tickSeconds(zone)` — округление до секунды; `Clock.offset(base, d)` — сдвиг.
- Глобальные `TimeZone.setDefault` в тестах — анти-паттерн: гонки в параллельных тестах.

## Форматирование и разбор

- `DateTimeFormatter` — неизменяемый, потокобезопасный: `static final` константы. `SimpleDateFormat` — не потокобезопасен (общий `Calendar`), тянет дефолтную локаль/зону.
- Форматтер из `ofPattern("uuuu-MM-dd")` по умолчанию использует SMART, который скорректирует 2026-02-30 до конца февраля. `LocalDate.parse(s)` без явного форматтера использует строгий ISO_LOCAL_DATE и отклонит ту же строку.
- Для строгого разбора календарной даты без эры указывай `uuuu` (пролептический год). `yyyy` обозначает год эры, а `YYYY` — год на основе недель.
- Текстовое представление сохраняет разные данные: `Instant` с `Z`, `OffsetDateTime` со смещением, `ZonedDateTime` с `[ZoneId]`, для региона. Суффикс в квадратных скобках — расширение ISO 8601.

## Legacy

- `java.util.Date` ↔ `Instant`: `date.toInstant()` / `Date.from(instant)`. `getTime()` — миллисекунды, не путать с `getEpochSecond()`.
- `java.sql.Date` — «только дата»: `toInstant()` всегда бросает `UnsupportedOperationException`; корректно `toLocalDate()`, а момент — `atStartOfDay(zone).toInstant()`.
- `java.sql.Timestamp.toInstant()` — штатно; `LocalDateTime` из БД без смещения — не момент, см. выше.

## Быстрая проверка код-ревью

- Момент хранится как `Instant`/`OffsetDateTime`, а не `LocalDateTime`?
- Сравнивают моменты по `Instant`/`isBefore`, а не `equals` у `ZonedDateTime` (тот сравнивает зону и смещение)?
- Смешаны ли `plusDays` (wall) и `plusHours`/`Duration` (elapsed) там, где разница важна?
- Разбор внешних строк — со `STRICT` и `uuuu`?
- «Сейчас» приходит из внедрённого `Clock`, а не из хардкода `Instant.now()`?
- Учтены ли gap/overlap при разборе настенного времени из зоны с DST?
