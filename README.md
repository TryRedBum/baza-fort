# База и Форт

«База» собирает исходники `.бз` в машинный код. «Форт» — язык приложений с исходниками `.ф`, встроенной библиотекой «Базовая», нативным компилятором и редактором.

[Последний выпуск](https://github.com/TryRedBum/baza-fort/releases/latest) · [Загрузки, курс и справочник](https://soft4u.tech/baza-fort/) · [Веб-компилятор](https://soft4u.tech/baza-fort/compiler/)

## [Выпуск 1.8.2](https://github.com/TryRedBum/baza-fort/releases/tag/v1.8.2)

| Комплект | Windows x64 | Linux x64 |
| --- | --- | --- |
| Форт и База | [Установщик](https://github.com/TryRedBum/baza-fort/releases/download/v1.8.2/baza-fort-1.8.2-windows-x64-setup.exe) · [ZIP](https://github.com/TryRedBum/baza-fort/releases/download/v1.8.2/baza-fort-1.8.2-windows-x64.zip) | [DEB](https://github.com/TryRedBum/baza-fort/releases/download/v1.8.2/baza-native_1.8.2_amd64.deb) · [TAR.GZ](https://github.com/TryRedBum/baza-fort/releases/download/v1.8.2/baza-fort-1.8.2-linux-x64.tar.gz) |
| Отдельная База | [ZIP](https://github.com/TryRedBum/baza-fort/releases/download/v1.8.2/baza-assembler-1.8.2-windows-x64.zip) | [TAR.GZ](https://github.com/TryRedBum/baza-fort/releases/download/v1.8.2/baza-assembler-1.8.2-linux-x64.tar.gz) |

* **Компилятор x64.** Ускорены расчёты по последовательным записям, циклическое удвоение с накоплением суммы и поиск по строкам UTF-8. Пересоберите приложение, чтобы применить оптимизации.
* **Серверные приложения.** HTTP-сервер умеет передавать файлы по частям. В Базовой появились кольцевой буфер, наблюдение за ресурсами и ограничения для дочерних процессов. Windows-программы учитывают работу в терминальных сеансах.
* **Вычисления и видео.** В Windows режим «Авто» отличает аппаратный GPU от программного адаптера. В Linux доступны вычисления через OpenCL и запись видео через FFmpeg. Аппаратное ускорение в Linux требует отдельной проверки на совместимом оборудовании.

На Xeon E5-2670 в FortBench кандидат rc2 опередил C по медиане времени операции в 8 из 10 сравнений. C быстрее при чтении по индексам и в SQLite. При экспорте SVG, распаковке GZIP, чтении SQLite и обмене по HTTP пик памяти Форта был ниже во всех 48 парах. Windows-файлы без подписи Authenticode.

<details>
<summary>Fort and Baza 1.8.2 · English release notes</summary>

* **x64 compiler.** Rebuild your program to benefit from faster fixed-width record processing, modular doubling with accumulation and UTF-8 string operations.
* **Server applications.** The HTTP server can queue file responses and send them in chunks. The standard library provides a ring buffer, resource monitoring and limits for child processes. Windows executables are now terminal-server aware.
* **Compute and video.** On Windows, automatic device selection skips software adapters. Linux supports OpenCL compute and FFmpeg recording. Hardware acceleration on Linux still needs verification on a compatible device.

On a Xeon E5-2670, rc2 had lower median operation time than C in 8 of 10 FortBench comparisons. C was faster on indexed reads and SQLite. Fort had lower peak working set in all 48 SVG, GZIP, SQLite and HTTP pairs. Windows binaries are not Authenticode-signed.

</details>

## Тест 1BRC на Форте 1.7.0 · Миллиард строк за 13,08 секунды

В тесте 1BRC один поток прочитал миллиард строк и рассчитал статистику по 413 станциям. В каждой из пяти пар запусков программы выдали одинаковый отчёт. Порядок запуска чередовали. В таблице приведены медианы на Windows x64 с AMD Ryzen 9 7900X.

| Показатель | Форт 1.7.0 | C# |
| --- | ---: | ---: |
| Полное время процесса | 13,081 с | 39,179 с |
| Время цикла | 13,036 с | 39,078 с |
| Пиковый рабочий набор | 5,51 МиБ | 25,58 МиБ |

[Методика, исходники и результаты пяти пар](https://soft4u.tech/baza-fort/tests/stations-billion/) · [Другие тесты](https://soft4u.tech/baza-fort/tests/)
