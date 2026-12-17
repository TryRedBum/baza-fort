# База и Форт

«База» собирает исходники `.бз` в машинный код. «Форт» — язык приложений с исходниками `.ф`, встроенной библиотекой «Базовая», нативным компилятором и редактором.

[Последний выпуск](https://github.com/TryRedBum/baza-fort/releases/latest) · [Загрузки, курс и справочник](https://soft4u.tech/baza-fort/) · [Веб-компилятор](https://soft4u.tech/baza-fort/compiler/)

## [Выпуск 1.8.0](https://github.com/TryRedBum/baza-fort/releases/tag/v1.8.0)

| Комплект | Windows x64 | Linux x64 |
| --- | --- | --- |
| Форт и База | [Установщик](https://github.com/TryRedBum/baza-fort/releases/download/v1.8.0/baza-fort-1.8.0-windows-x64-setup.exe) · [ZIP](https://github.com/TryRedBum/baza-fort/releases/download/v1.8.0/baza-fort-1.8.0-windows-x64.zip) | [DEB](https://github.com/TryRedBum/baza-fort/releases/download/v1.8.0/baza-native_1.8.0_amd64.deb) · [TAR.GZ](https://github.com/TryRedBum/baza-fort/releases/download/v1.8.0/baza-fort-1.8.0-linux-x64.tar.gz) |
| Отдельная База | [ZIP](https://github.com/TryRedBum/baza-fort/releases/download/v1.8.0/baza-assembler-1.8.0-windows-x64.zip) | [TAR.GZ](https://github.com/TryRedBum/baza-fort/releases/download/v1.8.0/baza-assembler-1.8.0-linux-x64.tar.gz) |

* **Крупные проекты.** Компилятор выделяет память по мере добавления модулей, имён, параметров и локальных переменных. В «Базе» расширены возможности макросов, объектных секций и проверки сохранности значений в регистрах и стеке.
* **Точные суммы.** На Windows и Linux x64 обычное число поддерживает до 28 знаков после точки. Можно выбрать правило округления и перевести значение в целые единицы без потери точности. У совместимого формата `число<д>` остаются четыре знака.
* **Формы Windows.** В одном окне можно разместить несколько независимых элементов `РазличияТекста`. Конструктор принимает большие макеты и длинные подписи.
* **Android ARM64.** Для форм добавлены обработчики жизненного цикла и сканирования, навигация, работа с документами и восстановление данных через SQLite.
* **Веб и отчёты.** «Базовая» помогает разбирать поля формы и вести сеансы, обновлять сводки SQLite при изменении документов, выгружать CSV и строить графики SVG.
* **Обмен с 1С.** Клиент `Базовая.Веб.OData` читает метаданные и страницы данных. На учебной базе 1С 8.3 через OData 3.0 проверили создание, проведение и отмену проведения документа. При потере ответа сначала сверьте состояние документа по ключу.

Во время разработки проверили проект из 523 файлов на Windows и Linux. Это размер контрольного примера. Для веб-компилятора и защищённых проектов действуют отдельные квоты. Испытания на физическом складском терминале и независимая проверка всех профилей OData продолжаются по плану 1.8.1.

<details>
<summary>Fort and Baza 1.8.0 · English release notes</summary>

* **Larger projects.** The compiler grows its storage as you add modules, names, parameters and local variables. Baza can expand larger macros, write larger object files and track more named values across register and stack operations.
* **Exact decimals.** On Windows and Linux x64, ordinary numbers support up to 28 decimal places. You can choose a rounding rule or convert an amount to whole units without silently losing precision. The legacy `число<д>` format keeps four decimal places.
* **Windows forms.** You can put several independent `РазличияТекста` text comparison controls in one window. The designer also supports larger layouts and longer captions.
* **Android ARM64.** Forms now support lifecycle and scanner events, navigation, document access and restoring saved data from SQLite.
* **Web apps and reporting.** The standard library can parse form fields, manage sessions, update SQLite summaries when documents change, export CSV and draw SVG charts.
* **1C integration.** The `Базовая.Веб.OData` client reads metadata and paginated results. Tests against a 1C 8.3 training database covered creating, posting and unposting documents over OData 3.0. If a response is lost, check the document by its key before retrying.

Development builds handled a 523-file project on Windows and Linux. That figure describes the test case. The web compiler and protected projects retain separate quotas. Testing on a physical warehouse terminal and independent checks of the remaining OData profiles are planned for 1.8.1.

</details>

## Тест 1BRC на Форте 1.7.0 · Миллиард строк за 13,08 секунды

В тесте 1BRC один поток прочитал миллиард строк и рассчитал статистику по 413 станциям. В каждой из пяти пар запусков программы выдали одинаковый отчёт. Порядок запуска чередовали. В таблице приведены медианы на Windows x64 с AMD Ryzen 9 7900X.

| Показатель | Форт 1.7.0 | C# |
| --- | ---: | ---: |
| Полное время процесса | 13,081 с | 39,179 с |
| Время цикла | 13,036 с | 39,078 с |
| Пиковый рабочий набор | 5,51 МиБ | 25,58 МиБ |

[Методика, исходники и результаты пяти пар](https://soft4u.tech/baza-fort/tests/stations-billion/) · [Другие тесты](https://soft4u.tech/baza-fort/tests/)
