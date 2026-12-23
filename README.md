<div align="center">

# 📊 Справочник полезных формул и скриптов для аналитика
### 
**Репозиторий:** [MalikovNurdaulet/ForteBank](https://github.com/MalikovNurdaulet/ForteBank)
</div>


> Коллекция часто используемых формул, кода и запросов для работы с данными
> в **Excel**, **Power Query** и **IBM Cognos**.

---
## ![Excel](https://img.shields.io/badge/Excel-83E22B) Excel

| Формула | Назначение |
|---|---|
| =ТЕКСТ(A2;"000000000000") | Поправлять ИИН (12) |
| =ВПР(A2;;3;0) | ВПР |
| =СЦЕП("'";A2;"'";";") | для Cognos |
| =СЦЕП("'";A2;"'";",") | для DBeaver |

---

## ![PowerQuery](https://img.shields.io/badge/PowerQuery-orange) PowerQuery

### Преобразование дату в месяц
| Вариант | Дата | Месяц |
| --- |---|---|
| 1 | 01.09.2026 00:03:52 | 09.2026|
| 2 | 06.09.2026 00:03:52 | 01.09.2026 |

```text
Date.ToText(Date.From([Дата платежа]), "MM.yyyy")
```

```text
Date.StartOfMonth(Date.From([Дата платежа]))
```

### Определение недели
| Дни | Назначение |
|---|---|
| 1-7 | 1 неделя|
| 8–14 | 2 неделя |
| 15–21 | 3 неделя |
| 22–31 | 4 неделя  |
```text
Text.From(
    if Number.RoundUp(Date.Day(Date.From([INSERTDATE])) / 7) > 4
    then 4
    else Number.RoundUp(Date.Day(Date.From([INSERTDATE])) / 7)
) & "." & Date.ToText(Date.From([INSERTDATE]), "MM")
```

---

## ![IBM Cognos](https://img.shields.io/badge/IBM-Cognos-blue) IBM Cognos

| Формула | Назначение |
|---|---|
| lower([Местоположения устройства]) like '%spotify%' | Поиск like |
| minimum([C].[C_cashback].[RB_CASHBACK_CLIENTS].[INSERTDATE]) | Мин. Дата |
| to_char([C].[C_миб_платежи].[Платежи_в_МИБ].[START_DATE];'mm.yyyy') | MM.ГГГГ |
| Case WHEN ([C].[C_dm_Transdoc_GP].[transdoc_twc].[column]) like '1%' then 'Something' ELSE 'не определено' END) | Условия |

