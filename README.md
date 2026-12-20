# База и Форт

«База» собирает исходники `.бз` в машинный код. «Форт» — язык приложений с исходниками `.ф`, встроенной библиотекой «Базовая», нативным компилятором и редактором.

[Последний выпуск](https://github.com/TryRedBum/baza-fort/releases/latest) · [Загрузки, курс и справочник](https://soft4u.tech/baza-fort/) · [Веб-компилятор](https://soft4u.tech/baza-fort/compiler/)

## [Выпуск 1.8.1](https://github.com/TryRedBum/baza-fort/releases/tag/v1.8.1)

| Комплект | Windows x64 | Linux x64 |
| --- | --- | --- |
| Форт и База | [Установщик](https://github.com/TryRedBum/baza-fort/releases/download/v1.8.1/baza-fort-1.8.1-windows-x64-setup.exe) · [ZIP](https://github.com/TryRedBum/baza-fort/releases/download/v1.8.1/baza-fort-1.8.1-windows-x64.zip) | [DEB](https://github.com/TryRedBum/baza-fort/releases/download/v1.8.1/baza-native_1.8.1_amd64.deb) · [TAR.GZ](https://github.com/TryRedBum/baza-fort/releases/download/v1.8.1/baza-fort-1.8.1-linux-x64.tar.gz) |
| Отдельная База | [ZIP](https://github.com/TryRedBum/baza-fort/releases/download/v1.8.1/baza-assembler-1.8.1-windows-x64.zip) | [TAR.GZ](https://github.com/TryRedBum/baza-fort/releases/download/v1.8.1/baza-assembler-1.8.1-linux-x64.tar.gz) |

* **Очереди PostgreSQL.** Несколько обработчиков могут брать задания из одной очереди. Если строка уже заблокирована, следующий обработчик получает свободные задания. Для повтора после сбоя используйте постоянный ключ операции и проверяйте его у получателя.
* **Прогноз продаж.** Метод `Базовая.Аналитика.ПрогнозПериода` учитывает завершённые рабочие дни и переносы в календаре. Продажи текущего незавершённого дня в сумму передавать не нужно.
* **Видео.** Управляйте внешним проигрывателем mpv из Форта или встраивайте видео в форму Windows x64 через libmpv. Проигрыватель и библиотека устанавливаются отдельно.
* **Обмен по OData.** Добавлены проверки версии протокола и переходов между страницами. Запрос можно отменить во время ожидания ответа.
* **Компилятор и редактор.** Исправлены поиск символов в крупных проектах и возврат из камеры в форму Android. Для поддерживаемых целочисленных операций База повторно проверяет границы и операнды перед удалением лишних проверок. Добавлены проверки контрактов и срока жизни заимствованных значений.

Проверки на физическом терминале Android со сканером и на процессоре ARM64 ещё предстоят. Прогнозы сверены на контрольных данных, сверка с исходной обезличенной выгрузкой остаётся открытой. Файлы Windows без подписи Authenticode. При проверке через WinGet защита SmartScreen остановила автоматическую установку.

<details>
<summary>Fort and Baza 1.8.1 · English release notes</summary>

* **PostgreSQL job queues.** Multiple workers can claim jobs from one queue. Each worker skips locked rows and picks up available work. To prevent a duplicate action after a crash, reuse the same operation key and check it on the receiving end.
* **Sales projections.** `Базовая.Аналитика.ПрогнозПериода` uses completed business days and calendar overrides. Exclude sales from the current day until that day is complete.
* **Video playback.** Control an external mpv player from Fort or embed video in a Windows x64 form using libmpv. Install the player or the library separately.
* **OData.** The client checks protocol versions and page transitions. You can cancel a request while waiting for a response.
* **Compiler and editor.** This release fixes symbol lookup in large projects and restores focus when you return from the Android camera. For supported integer operations, Baza verifies the operands and bounds before eliminating redundant checks. The compiler also checks contracts and the lifetime of borrowed values.

Testing on a physical Android scanner and on ARM64 hardware is pending. The sales projection passed controlled examples. Verification against the original anonymized export is still pending. Windows binaries are unsigned. SmartScreen blocked unattended installation during the WinGet test.

</details>

## Тест 1BRC на Форте 1.7.0 · Миллиард строк за 13,08 секунды

В тесте 1BRC один поток прочитал миллиард строк и рассчитал статистику по 413 станциям. В каждой из пяти пар запусков программы выдали одинаковый отчёт. Порядок запуска чередовали. В таблице приведены медианы на Windows x64 с AMD Ryzen 9 7900X.

| Показатель | Форт 1.7.0 | C# |
| --- | ---: | ---: |
| Полное время процесса | 13,081 с | 39,179 с |
| Время цикла | 13,036 с | 39,078 с |
| Пиковый рабочий набор | 5,51 МиБ | 25,58 МиБ |

[Методика, исходники и результаты пяти пар](https://soft4u.tech/baza-fort/tests/stations-billion/) · [Другие тесты](https://soft4u.tech/baza-fort/tests/)
