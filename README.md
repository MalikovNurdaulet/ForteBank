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



## ![PowerQuery](https://img.shields.io/badge/PowerQuery-orange) PowerQuery

<div style="display:flex; gap:16px; align-items:flex-start;">
  <pre style="flex:0 0 60%; background:#f5f5f5; padding:12px; border-radius:6px; overflow-x:auto;">
<pre><code>Text.From(
  if Number.RoundUp(Date.Day(d)/7) > 4
  then 4
  else Number.RoundUp(Date.Day(d)/7)
) & "." & Date.ToText(d, "MM")</code></pre>
  </pre>
  <span style="flex:1; color:#6C6C6C;">
    <b>Неделя + месяц</b><br>
    Результат: <code>3.07</code> — третья неделя июля.
    Используется для группировки по неделям.
  </span>
</div>


```console
Date.ToText(Date.From([Дата платежа]), "MM.yyyy")
Text.From(
    if Number.RoundUp(Date.Day(Date.From([INSERTDATE])) / 7) > 4
    then 4
    else Number.RoundUp(Date.Day(Date.From([INSERTDATE])) / 7)
) & "." & Date.ToText(Date.From([INSERTDATE]), "MM")
``` 


Date.ToText(Date.From([Дата платежа]), "MM.yyyy")
Text.From(
    if Number.RoundUp(Date.Day(Date.From([INSERTDATE])) / 7) > 4
    then 4
    else Number.RoundUp(Date.Day(Date.From([INSERTDATE])) / 7)
) & "." & Date.ToText(Date.From([INSERTDATE]), "MM")


IBM Cognos
(lower([Местоположения устройства]) like '%spotify%'
or lower([Местоположения устройства]) like '%netflix%')
