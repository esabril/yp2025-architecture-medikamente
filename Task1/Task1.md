# Задание 1. Анализ As-Is и меры защиты конфиденциальных данных

## 1. Краткое резюме As-Is

В текущей архитектуре «Медикаменте» конфиденциальные данные находятся близко к рабочим местам пользователей: в Excel-файлах, 
PDF/JPG-сканах, общих папках файлового сервера и файловых базах 1С. Доступ в основном ограничен доменной аутентификацией,
но нет системной авторизации на уровне данных, аудита действий, классификации данных, контроля внутренних потоков, 
управления жизненным циклом данных и технической проверки API-контрактов.

**Главный риск:** компания уже обрабатывает персональные данные, медицинские сведения, платежные данные и договорные документы, 
но не управляет ими как защищаемыми активами. Это противоречит принципам Privacy by Design, Data Minimization, 
Least Privilege и Data Lineage.

## 2. Конфиденциальные данные, которые не учтены во внутренних системах

| Данные                       | Где появляются сейчас                                         | Почему не учтены системно                                          | Класс             |
|------------------------------|---------------------------------------------------------------|--------------------------------------------------------------------|-------------------|
| ФИО пациента                 | Patients.xlsx, Journal-Doctor-FIO.xlsx, папка пациента, сканы | Нет единого справочника и владельца данных                         | PII.IDENTITY      |
| Дата рождения                | Patients.xlsx, имя папки Pacient1-FIO-BD, анкеты              | Используется в имени папки и файлах без маскирования               | PII.IDENTITY      |
| Телефон и email              | Excel, анкеты, Outlook                                        | Попадают в ручные коммуникации и файлы без аудита                  | PII.CONTACT       |
| Адрес прописки               | Расширенная анкета, сканы/PDF/JPG                             | Хранится как файл, не выделен как отдельный чувствительный атрибут | PII.ADDRESS       |
| Место работы или учебы       | Расширенная анкета, сканы                                     | Избыточно для части процессов, нет минимизации                     | PII.SOCIAL        |
| Хронические заболевания      | Анкета, медицинская карта                                     | Особо чувствительные медицинские сведения, нет отдельного домена   | MED.HISTORY       |
| Медицинские карты            | JPG/PDF/сканы в папках пациента                               | Нет RBAC/ABAC, нет аудита чтения и изменения                       | MED.RECORD        |
| Назначения и записи к врачу  | Journal-Doctor-FIO.xlsx                                       | В журнале смешаны расписание, ФИО и контакты                       | MED.SCHEDULE      |
| Результаты анализов          | RegistryByDate.xlsx, файлы лаборатории, папки пациента        | Нет защищенного API и контракта обмена                             | MED.LAB_RESULT    |
| Договоры с клиентами         | Сканы/PDF на файловом сервере                                 | Нет учета срока хранения, удаления и прав доступа                  | LEGAL.CONTRACT    |
| Данные оплат                 | Excel, ККМ, 1С Бухгалтерия                                    | Есть двойной учет, Excel не контролируется                         | FIN.PAYMENT       |
| Кадровые и зарплатные данные | 1С Бухгалтерия                                                | Попадают в одну файловую систему 1С без явного разделения доменов  | HR.INTERNAL       |
| Данные для BI/ML/AI          | Выгрузки Excel, ноутбуки Jupyter/Python                       | Нет обезличивания, каталогизации и lineage                         | ANALYTICS.DATASET |


### Диаграммы потока данных As-Is

#### 1. Регистрация пациента

```mermaid
flowchart LR
    Patient[Пациент]
    Reception[Ресепшен]

    P1((1. Регистрация<br/>пациента))
    P2((2. Сохранение<br/>анкеты и документов))

    D1[(D1. Patients.xlsx<br/>список пациентов)]
    D2[(D2. Папка пациента<br/>Pacient1-FIO-BD)]
    D3[(D3. PDF/JPG/сканы<br/>анкета, договор, документы)]

    Patient -->|ФИО, дата рождения,<br/>телефон, email| Reception
    Patient -->|адрес, работа/учеба,<br/>хронические заболевания| Reception
    Reception -->|ручной ввод| P1
    P1 -->|запись пациента| D1
    Reception -->|сканирование и загрузка| P2
    P2 -->|создание папки с ФИО и датой рождения| D2
    P2 -->|сохранение файлов пациента| D3
    D2 --- D3

    R1[[Риски:<br/>нет минимизации данных;<br/>ФИО и дата рождения в имени папки;<br/>нет аудита доступа;<br/>нет тегирования PII/MED]]
    D1 -.-> R1
    D2 -.-> R1
    D3 -.-> R1

    classDef external fill:#eee4ff,stroke:#6b46c1,color:#111;
    classDef actor fill:#e6f0ff,stroke:#2b6cb0,color:#111;
    classDef process fill:#d7ebff,stroke:#2b6cb0,color:#111;
    classDef datastore fill:#ffd6d6,stroke:#b30000,color:#111;
    classDef risk fill:#fff3bf,stroke:#b7791f,color:#111;

    class Patient external;
    class Reception actor;
    class P1,P2 process;
    class D1,D2,D3 datastore;
    class R1 risk;
```

#### 2. Запись пациента к специалисту

```mermaid
flowchart LR
    Patient[Пациент]
    Reception[Ресепшен]
    Doctor[Медицинский специалист]

    P1((1. Прием запроса<br/>на запись))
    P2((2. Ведение журнала<br/>записей))
    P3((3. Просмотр и изменение<br/>журнала врачом))

    D1[(D1. Patients.xlsx<br/>данные пациента)]
    D2[(D2. Journal-Doctor-FIO.xlsx<br/>журнал одного врача)]

    Patient -->|ФИО, телефон,<br/>желаемый специалист и время| Reception
    Reception -->|поиск или уточнение пациента| P1
    P1 -->|проверка данных пациента| D1
    Reception -->|ручной ввод записи| P2
    P2 -->|дата, время, врач,<br/>ФИО пациента, контакты| D2
    Doctor -->|просмотр своего расписания| P3
    P3 -->|чтение и редактирование журнала| D2
    D2 -->|расписание и данные пациента| Doctor

    R1[[Риски:<br/>Excel как база расписания;<br/>нет object-level доступа;<br/>врач может видеть лишние данные;<br/>нет аудита изменений]]
    D1 -.-> R1
    D2 -.-> R1

    classDef external fill:#eee4ff,stroke:#6b46c1,color:#111;
    classDef actor fill:#e6f0ff,stroke:#2b6cb0,color:#111;
    classDef process fill:#d7ebff,stroke:#2b6cb0,color:#111;
    classDef datastore fill:#ffd6d6,stroke:#b30000,color:#111;
    classDef risk fill:#fff3bf,stroke:#b7791f,color:#111;

    class Patient external;
    class Reception,Doctor actor;
    class P1,P2,P3 process;
    class D1,D2 datastore;
    class R1 risk;
```

#### 3. Медицинские карты, заключения и сканы

```mermaid
flowchart LR
    Patient[Пациент]
    Reception[Ресепшен]
    Doctor[Медицинский специалист]

    P1((1. Сбор медицинских<br/>и договорных данных))
    P2((2. Сохранение файлов<br/>на общем диске))
    P3((3. Работа врача<br/>с медицинскими файлами))

    D1[(D1. Папка пациента<br/>на FileServer)]
    D2[(D2. Медкарты, заключения,<br/>PDF/JPG/сканы)]
    D3[(D3. Договоры<br/>и согласия)]

    Patient -->|анкеты, жалобы,<br/>медицинские сведения| Reception
    Patient -->|договоры и согласия| Reception
    Reception -->|сканирование и ручное сохранение| P1
    P1 -->|файлы пациента| P2
    P2 -->|сохранение в папке пациента| D1
    D1 --- D2
    D1 --- D3
    Doctor -->|осмотр, заключение,<br/>дополнение медкарты| P3
    P3 -->|чтение и изменение| D2
    D2 -->|медицинская история| Doctor

    R1[[Риски:<br/>медицинские сведения лежат в файлах;<br/>нет RBAC/ABAC;<br/>нет шифрования и DLP;<br/>нет lifecycle и удаления по запросу]]
    D1 -.-> R1
    D2 -.-> R1
    D3 -.-> R1

    classDef external fill:#eee4ff,stroke:#6b46c1,color:#111;
    classDef actor fill:#e6f0ff,stroke:#2b6cb0,color:#111;
    classDef process fill:#d7ebff,stroke:#2b6cb0,color:#111;
    classDef datastore fill:#ffd6d6,stroke:#b30000,color:#111;
    classDef risk fill:#fff3bf,stroke:#b7791f,color:#111;

    class Patient external;
    class Reception,Doctor actor;
    class P1,P2,P3 process;
    class D1,D2,D3 datastore;
    class R1 risk;
```

#### 4. Лабораторные анализы

```mermaid
flowchart LR
    Lab[Медицинская лаборатория]
    Reception[Ресепшен]
    Doctor[Медицинский специалист]

    P1((1. Назначение<br/>анализов))
    P2((2. Формирование<br/>реестра за день))
    P3((3. Получение<br/>результатов))
    P4((4. Сохранение<br/>результатов пациенту))

    D1[(D1. RegistryByDate.xlsx<br/>реестр анализов)]
    D2[(D2. Laboratory Registry<br/>папка реестров)]
    D3[(D3. Папка пациента<br/>результаты анализов)]

    Doctor -->|назначение анализов| P1
    P1 -->|данные назначения| Reception
    Reception -->|ручное внесение в Excel| P2
    P2 -->|реестр анализов за день| D1
    D2 --- D1
    D1 -->|передача реестра вручную/файлом| Lab
    Lab -->|результаты анализов<br/>файлом или сканом| P3
    P3 -->|результаты| D1
    Reception -->|перенос результата<br/>в папку пациента| P4
    P4 -->|PDF/JPG/файл результата| D3
    Doctor -->|просмотр результатов| D3

    R1[[Риски:<br/>нет защищенного API;<br/>нет псевдонимизации patient_id;<br/>реестр содержит PII и MED;<br/>нет проверки, что пациент видит только свои данные]]
    D1 -.-> R1
    D2 -.-> R1
    D3 -.-> R1

    classDef external fill:#eee4ff,stroke:#6b46c1,color:#111;
    classDef actor fill:#e6f0ff,stroke:#2b6cb0,color:#111;
    classDef process fill:#d7ebff,stroke:#2b6cb0,color:#111;
    classDef datastore fill:#ffd6d6,stroke:#b30000,color:#111;
    classDef risk fill:#fff3bf,stroke:#b7791f,color:#111;

    class Lab external;
    class Reception,Doctor actor;
    class P1,P2,P3,P4 process;
    class D1,D2,D3 datastore;
    class R1 risk;
```

#### 5. Прием оплаты и бухгалтерский учет

```mermaid
flowchart LR
    Patient[Пациент]
    Cashier[Кассир]
    Accountant[Бухгалтерия]
    Tax[Налоговые органы]

    P1((1. Прием<br/>оплаты))
    P2((2. Дублирование<br/>учета оплат))
    P3((3. Процессинг<br/>платежей))
    P4((4. Подготовка<br/>отчетности))

    D1[(D1. ККМ)]
    D2[(D2. Excel-учет оплат)]
    D3[(D3. 1С Бухгалтерия<br/>файловый режим)]

    Patient -->|оплата медицинской услуги| Cashier
    Cashier -->|пробитие оплаты| P1
    P1 -->|фискальные данные| D1
    D1 -->|информация о принятии средств<br/>TCP/IP + OLE| D3
    Cashier -->|ручное дублирование оплаты| P2
    P2 -->|сумма, пациент, услуга,<br/>статус оплаты| D2
    Accountant -->|сверка и обработка| P3
    P3 -->|данные оплат из Excel| D2
    P3 -->|проводки и бухгалтерский учет| D3
    Accountant -->|налоги, зарплата,<br/>кадры, бухгалтерия| P4
    P4 -->|документы и отчетность| D3
    D3 -->|налоговая отчетность| Tax

    R1[[Риски:<br/>двойной учет Excel + 1С;<br/>Excel с платежами не контролируется;<br/>платежный контур может содержать лишние PII;<br/>нет аудита ручных исправлений]]
    D1 -.-> R1
    D2 -.-> R1
    D3 -.-> R1

    classDef external fill:#eee4ff,stroke:#6b46c1,color:#111;
    classDef actor fill:#e6f0ff,stroke:#2b6cb0,color:#111;
    classDef process fill:#d7ebff,stroke:#2b6cb0,color:#111;
    classDef datastore fill:#ffd6d6,stroke:#b30000,color:#111;
    classDef risk fill:#fff3bf,stroke:#b7791f,color:#111;

    class Patient,Tax external;
    class Cashier,Accountant actor;
    class P1,P2,P3,P4 process;
    class D1,D2,D3 datastore;
    class R1 risk;
```

#### 6. Учет ТМЦ и обмен между 1С

```mermaid
flowchart LR
    Warehouse[Склад]
    Accountant[Бухгалтерия]

    P1((1. Учет ТМЦ<br/>и закупок))
    P2((2. Обмен данными<br/>между 1С))
    P3((3. Использование<br/>данных в бухгалтерии))

    D1[(D1. 1С Торговля и склад<br/>файловый режим)]
    D2[(D2. 1С Бухгалтерия<br/>файловый режим)]

    Warehouse -->|ТМЦ, закупки оборудования,<br/>складские операции| P1
    P1 -->|складские данные| D1
    D1 <-->|OLE / внутриплатформенный обмен| P2
    P2 <-->|обмен данными| D2
    Accountant -->|бухгалтерская обработка| P3
    P3 -->|проводки, документы,<br/>финансовый учет| D2

    R1[[Риски:<br/>файловый режим 1С;<br/>непрозрачный обмен OLE;<br/>нет явных контрактов данных;<br/>нет lineage между складом и бухгалтерией]]
    D1 -.-> R1
    D2 -.-> R1

    classDef actor fill:#e6f0ff,stroke:#2b6cb0,color:#111;
    classDef process fill:#d7ebff,stroke:#2b6cb0,color:#111;
    classDef datastore fill:#ffd6d6,stroke:#b30000,color:#111;
    classDef risk fill:#fff3bf,stroke:#b7791f,color:#111;

    class Warehouse,Accountant actor;
    class P1,P2,P3 process;
    class D1,D2 datastore;
    class R1 risk;
```

#### 7. Коммуникации и напоминания

```mermaid
flowchart LR
    Patient[Пациент]
    Reception[Ресепшен]
    Doctor[Медицинский специалист]

    P1((1. Подготовка<br/>напоминания))
    P2((2. Отправка<br/>сообщения))

    D1[(D1. Journal-Doctor-FIO.xlsx<br/>данные о записи)]
    D2[(D2. Outlook)]
    D3[(D3. Exchange Mail Server)]

    Reception -->|проверка записей на завтра| P1
    P1 -->|чтение даты, времени,<br/>пациента и врача| D1
    P1 -->|текст напоминания| P2
    P2 -->|email-сообщение| D2
    D2 -->|отправка через почтовый сервер| D3
    D3 -->|напоминание о приеме| Patient
    D3 -->|напоминание о приеме| Doctor

    R1[[Риски:<br/>ручной процесс;<br/>почтовые сообщения могут содержать PII/MED;<br/>нет DLP и шаблонов минимизации;<br/>нет аудита факта уведомления]]
    D1 -.-> R1
    D2 -.-> R1
    D3 -.-> R1

    classDef external fill:#eee4ff,stroke:#6b46c1,color:#111;
    classDef actor fill:#e6f0ff,stroke:#2b6cb0,color:#111;
    classDef process fill:#d7ebff,stroke:#2b6cb0,color:#111;
    classDef datastore fill:#ffd6d6,stroke:#b30000,color:#111;
    classDef risk fill:#fff3bf,stroke:#b7791f,color:#111;

    class Patient external;
    class Reception,Doctor actor;
    class P1,P2 process;
    class D1,D2,D3 datastore;
    class R1 risk;
```

#### 8. Отчетность, BI, ML и AI на текущих данных

```mermaid
flowchart LR
    Analyst[Бизнес-аналитик]
    Management[Руководство]

    P1((1. Ручной сбор<br/>данных))
    P2((2. Обработка<br/>в Jupyter/Python))
    P3((3. Подготовка<br/>отчетов))

    D1[(D1. Patients.xlsx)]
    D2[(D2. Журналы записи Excel)]
    D3[(D3. Медицинские файлы PDF/JPG)]
    D4[(D4. Реестры анализов Excel)]
    D5[(D5. Excel-учет оплат)]
    D6[(D6. 1С Бухгалтерия)]
    D7[(D7. Локальные ноутбуки<br/>и промежуточные файлы)]

    Analyst -->|выбор источников вручную| P1
    D1 -->|Excel-данные пациентов| P1
    D2 -->|журналы записей| P1
    D3 -->|сканы и документы при необходимости| P1
    D4 -->|реестры анализов| P1
    D5 -->|оплаты| P1
    D6 -->|финансовые данные| P1
    P1 -->|выгрузки и файлы| P2
    P2 -->|Jupyter/Python,<br/>расчеты и преобразования| D7
    P2 -->|подготовленные данные| P3
    P3 -->|P&L, ABC-анализ,<br/>управленческие отчеты| Management

    R1[[Риски:<br/>нет Data Lineage;<br/>нет обезличивания для аналитики;<br/>PII/MED попадает в ноутбуки;<br/>нет контроля выгрузок и ML-датасетов]]
    D1 -.-> R1
    D2 -.-> R1
    D3 -.-> R1
    D4 -.-> R1
    D5 -.-> R1
    D7 -.-> R1

    classDef external fill:#eee4ff,stroke:#6b46c1,color:#111;
    classDef actor fill:#e6f0ff,stroke:#2b6cb0,color:#111;
    classDef process fill:#d7ebff,stroke:#2b6cb0,color:#111;
    classDef datastore fill:#ffd6d6,stroke:#b30000,color:#111;
    classDef risk fill:#fff3bf,stroke:#b7791f,color:#111;

    class Management external;
    class Analyst actor;
    class P1,P2,P3 process;
    class D1,D2,D3,D4,D5,D6,D7 datastore;
    class R1 risk;
```

## 3. Аудит мер безопасности данных

| Требование или практика | Текущее состояние                                                                           | Риск                                                      | Что улучшить                                                              |
|-------------------------|---------------------------------------------------------------------------------------------|-----------------------------------------------------------|---------------------------------------------------------------------------|
| Privacy by Design       | Защита не встроена в процессы, данные сначала собираются в файлы                            | Безопасность добавляется постфактум и неполно             | Встроить классификацию, авторизацию, аудит и минимизацию в новые сервисы  |
| Data Minimization       | В анкетах собираются адрес, работа/учеба, хронические заболевания без явной привязки к цели | Избыточный сбор увеличивает ущерб при утечке              | Для каждого поля указать цель, обязательность и срок хранения             |
| Least Privilege         | Есть доменная аутентификация, но нет точных прав на категории данных                        | Сотрудники видят больше данных, чем нужно                 | Ввести RBAC/ABAC на уровне сервисов, документов и атрибутов               |
| Data Lineage            | Потоки Excel, PDF, JPG и 1С не трассируются                                                 | Невозможно доказать, где были данные и кто их обрабатывал | Внедрить Data Catalog, lineage для ETL/API/отчетов                        |
| Audit Trail             | Чтение и изменение файлов не аудируются как бизнес-события                                  | Нельзя расследовать несанкционированный доступ            | Писать immutable audit log для чтения, изменения, выгрузки и удаления     |
| Encryption at Rest      | Файлы и файловые базы не описаны как зашифрованные                                          | Кража диска или копии файлов раскрывает данные            | TDE для БД, шифрование object storage, backup encryption                  |
| Encryption in Transit   | Внутренние обмены TCP/IP/OLE и файловые операции не описаны как защищенные                  | Перехват или подмена внутри сети                          | TLS/mTLS для API, защищенные каналы интеграций                            |
| DLP и контроль выгрузок | Отсутствуют                                                                                 | Массовая выгрузка Excel/PDF наружу незаметна              | DLP на рабочих местах, почте, файловом хранилище и порталах               |
| Retention и удаление    | Сроки хранения и прекращение обработки не реализованы                                       | Нарушение запросов субъекта и накопление лишних данных    | Политики retention, legal hold, deletion workflow                         |
| API Security            | Интеграции еще не стандартизированы                                                         | API может раскрыть данные одного пациента другому         | API Gateway, OAuth2/OIDC, scopes, object-level authorization              |
| Monitoring и alerting   | Есть стек Victoria Metrics, но не описан мониторинг доступа к данным                        | Нет реакции на аномалии доступа                           | SIEM/алерты по массовым чтениям, отказам авторизации, необычным действиям |

## 4. Список данных для защиты и способы защиты

| Категория         | Примеры                   | Защита при хранении                                  | Защита при передаче                     | Маскирование/обфускация                                | Обезличивание                              |
|-------------------|---------------------------|------------------------------------------------------|-----------------------------------------|--------------------------------------------------------|--------------------------------------------|
| PII.IDENTITY      | ФИО, дата рождения        | Шифрование БД и backups, tokenization для patient_id | TLS/mTLS                                | Показывать инициалы или частичное ФИО без need-to-know | Псевдонимизация для аналитики              |
| PII.CONTACT       | Телефон, email            | Шифрование колонок или секретных полей               | TLS, запрет отправки в открытых каналах | +7 *** ***-12-34, masked email                         | Хеширование для дедупликации               |
| PII.ADDRESS       | Адрес прописки            | Column-level encryption                              | TLS/mTLS                                | Скрывать квартиру/дом при отсутствии прав              | Удаление или агрегация до города/района    |
| PII.SOCIAL        | Работа/учеба              | Шифрование и строгий ABAC                            | TLS                                     | Отображать только при медицинской необходимости        | Исключать из BI/ML по умолчанию            |
| MED.HISTORY       | Хронические заболевания   | Шифрование, RLS, отдельный домен Medical Records     | TLS/mTLS                                | Скрывать от ресепшена и бухгалтерии                    | Только агрегаты или синтетические данные   |
| MED.RECORD        | Медкарты, заключения      | Object storage encryption, KMS, immutable audit      | TLS/mTLS                                | Preview без чувствительных фрагментов                  | Деперсонализация перед аналитикой          |
| MED.LAB_RESULT    | Результаты анализов       | Шифрование, RLS, object storage encryption           | mTLS + OAuth2 scopes                    | Только пациенту и лечащему врачу                       | Агрегаты для BI, удаление идентификаторов  |
| MED.SCHEDULE      | Записи к врачу            | Шифрование БД расписания                             | TLS                                     | Расписание врача без лишних контактов пациента         | Для аналитики хранить slot_id и service_id |
| LEGAL.CONTRACT    | Договоры, согласия        | Шифрование документов, контроль версий               | TLS                                     | Скрытие паспортных/адресных данных при просмотре       | Не использовать в ML без деперсонализации  |
| FIN.PAYMENT       | Сумма, способ оплаты, чек | Шифрование БД платежей                               | TLS/mTLS                                | Нет мед. диагноза в платежном контуре                  | Агрегация для отчетов                      |
| HR.INTERNAL       | Зарплата, кадры           | Отдельные права в 1С, шифрование backups             | TLS/VPN                                 | Скрытие зарплатных полей                               | Исключить из общих аналитических наборов   |
| ANALYTICS.DATASET | Витрины BI, ML-датасеты   | Шифрование data lake zones                           | TLS                                     | Удаление прямых идентификаторов                        | K-anonymity, aggregation, synthetic data   |

## 5. Механизм тегирования данных

### 5.1. Таксономия тегов

| Тег            | Описание                         | Примеры                        |
|----------------|----------------------------------|--------------------------------|
| PII.IDENTITY   | Идентификаторы личности          | ФИО, дата рождения             |
| PII.CONTACT    | Контакты                         | Телефон, email                 |
| PII.ADDRESS    | Адресные данные                  | Адрес регистрации              |
| PII.SOCIAL     | Социальные сведения              | Работа, учеба                  |
| MED.HISTORY    | Медицинский анамнез              | Хронические заболевания        |
| MED.RECORD     | Медицинская карта и заключения   | Осмотр, диагноз, рекомендации  |
| MED.LAB_RESULT | Лабораторные результаты          | Анализы, показатели            |
| MED.SCHEDULE   | Медицинское расписание           | Запись к врачу                 |
| LEGAL.CONTRACT | Договоры и согласия              | Договор, согласие на обработку |
| FIN.PAYMENT    | Платежные данные                 | Чек, сумма, статус оплаты      |
| HR.INTERNAL    | Внутренние кадровые данные       | Зарплата, кадровый учет        |
| OPS.INVENTORY  | Операционные данные склада       | ТМЦ, закупки                   |
| ANALYTICS.SAFE | Обезличенный аналитический набор | BI-витрина без PII             |

### 5.2. Правила присвоения тегов

1. На входе в систему каждое поле получает тег по схеме данных: API schema, DB schema, event schema.
2. Для файлов PDF/JPG используется DLP/OCR-классификатор: он определяет ФИО, дату рождения, телефон, медицинские термины
   и предлагает теги.
3. Для Excel-миграции используется профилирование данных: поиск колонок с ФИО, телефонами, email, датами рождения,
   адресами.
4. Тег наследуется при передаче данных в событие, отчет, документ, витрину или ML-датасет.
5. Если набор содержит несколько категорий, применяется максимальный уровень чувствительности.
6. Любое снятие тега требует согласования владельца данных и DPO/ответственного за персональные данные.

### 5.3. Инструменты тегирования

| Зона              | Инструмент или механизм                                                                |
|-------------------|----------------------------------------------------------------------------------------|
| API и сервисы     | OpenAPI schemas с расширениями `x-data-tags`, контрактные тесты на запрет лишних тегов |
| Базы данных       | Data Catalog, column tags, PostgreSQL RLS, политики доступа по тегам                   |
| Файлы и документы | DLP + OCR-классификация, метаданные object storage                                     |
| Data Lake         | Apache Atlas/OpenMetadata/DataHub, lineage для пайплайнов                              |
| CI/CD             | Автотесты на работу с тегированными данными, policy-as-code                            |
| Мониторинг        | SIEM-алерты по доступу к данным с тегами MED.* и PII.*                                 |

## 6. Меры защиты и целевые потоки данных

| Поток                | Что использовать                                                                                                    |
|----------------------|---------------------------------------------------------------------------------------------------------------------|
| Регистрация пациента | TLS, согласие, минимизация данных, Data Classification, теги PII/MED, Patient Profile DB, Object Storage, Audit Log |
| Запись к врачу       | OIDC/MFA, RBAC/ABAC, Appointment DB, patient_id вместо ФИО в расписании, аудит действий                             |
| Медицинские карты    | Medical Records Service, encrypted Object Storage, KMS, RLS, DLP/OCR, retention, ABAC лечащего врача                |
| Лаборатория          | API Gateway, mTLS, OAuth2 scopes, schema validation, patient_token, Lab Results DB, lineage                         |
| Оплаты               | Billing Service, Payment DB, минимизация данных в платежном контуре, ККМ/Payment Gateway, audit, DLP                |
| ТМЦ и 1С             | Integration Bus/API, контракты обмена, RBAC, audit, lineage между складом и бухгалтерией                            |
| Уведомления          | Notification Service, шаблоны без MED-данных, DLP, audit факта отправки                                             |
| BI/ML/AI             | Data Lake Raw/Clean, Data Catalog, Privacy Transform, обезличивание, ABAC, DLP, SIEM                                |

### Диаграммы потока данных To-Be

#### 1. Регистрация пациента

```mermaid
flowchart LR
    Patient[Пациент]
    Reception[Ресепшен]

    P1((1. Ввод минимального<br/>набора данных))
    P2((2. Классификация<br/>и тегирование))
    P3((3. Сохранение профиля<br/>и документов))

    C1[[TLS + согласие<br/>Data Minimization]]
    C2[[Data Classification<br/>PII.IDENTITY, PII.CONTACT,<br/>PII.ADDRESS, MED.HISTORY]]
    C3[[RBAC/ABAC + Audit Log]]

    D1[(D1. Patient Profile DB<br/>TDE, RLS, patient_id)]
    D2[(D2. Object Storage<br/>encrypted documents)]
    D3[(D3. Data Catalog / Lineage)]

    Patient -->|ФИО, дата рождения,<br/>контакты, только нужные поля| P1
    Reception -->|регистрация пациента| P1
    P1 --> C1 --> P2
    P2 --> C2 --> P3
    P3 -->|профиль пациента| D1
    P3 -->|анкеты, договоры, сканы| D2
    P2 -->|теги, владелец, цель,<br/>срок хранения| D3
    P3 --> C3

    classDef external fill:#eee4ff,stroke:#6b46c1,color:#111;
    classDef actor fill:#e6f0ff,stroke:#2b6cb0,color:#111;
    classDef process fill:#d7ebff,stroke:#2b6cb0,color:#111;
    classDef datastore fill:#d8f5d0,stroke:#2f855a,color:#111;
    classDef control fill:#fff3bf,stroke:#b7791f,color:#111;
    class Patient external;
    class Reception actor;
    class P1,P2,P3 process;
    class D1,D2,D3 datastore;
    class C1,C2,C3 control;
```

#### 2. Запись пациента к специалисту

```mermaid
flowchart LR
    Patient[Пациент]
    Reception[Ресепшен]
    Doctor[Медицинский специалист]

    P1((1. Запрос<br/>на запись))
    P2((2. Проверка прав<br/>и доступных слотов))
    P3((3. Создание записи<br/>на прием))

    C1[[OIDC/MFA<br/>для портала и сотрудников]]
    C2[[RBAC/ABAC:<br/>Receptionist, Doctor,<br/>филиал, свой прием]]
    C3[[Audit Log + SIEM]]

    D1[(D1. Appointment DB<br/>шифрование, patient_id)]
    D2[(D2. Patient Profile DB<br/>контакты по need-to-know)]

    Patient -->|запрос через портал| P1
    Reception -->|запись от имени пациента| P1
    P1 --> C1 --> P2
    P2 -->|минимальная проверка пациента| D2
    P2 --> C2 --> P3
    P3 -->|дата, время, врач,<br/>patient_id без лишних PII| D1
    Doctor -->|просмотр своего расписания| P2
    D1 -->|только свои приемы| Doctor
    P3 --> C3

    classDef external fill:#eee4ff,stroke:#6b46c1,color:#111;
    classDef actor fill:#e6f0ff,stroke:#2b6cb0,color:#111;
    classDef process fill:#d7ebff,stroke:#2b6cb0,color:#111;
    classDef datastore fill:#d8f5d0,stroke:#2f855a,color:#111;
    classDef control fill:#fff3bf,stroke:#b7791f,color:#111;
    class Patient external;
    class Reception,Doctor actor;
    class P1,P2,P3 process;
    class D1,D2 datastore;
    class C1,C2,C3 control;
```

#### 3. Медицинские карты, заключения и сканы

```mermaid
flowchart LR
    Patient[Пациент]
    Reception[Ресепшен]
    Doctor[Медицинский специалист]

    P1((1. Загрузка<br/>медицинских документов))
    P2((2. Классификация<br/>и маскирование))
    P3((3. Работа врача<br/>с медкартой))

    C1[[DLP/OCR<br/>поиск PII и MED]]
    C2[[ABAC:<br/>лечащий врач, филиал,<br/>цель обработки]]
    C3[[KMS + encryption<br/>Audit Log + retention]]

    D1[(D1. Medical Records DB<br/>RLS, encrypted fields)]
    D2[(D2. Object Storage<br/>encrypted PDF/JPG)]
    D3[(D3. Data Catalog<br/>MED.RECORD, MED.HISTORY,<br/>LEGAL.CONTRACT)]

    Patient -->|документы, согласия,<br/>медицинские сведения| P1
    Reception -->|загрузка сканов| P1
    P1 --> C1 --> P2
    P2 -->|теги и метаданные| D3
    P2 --> C3
    P2 -->|документы| D2
    P2 -->|структурированные медданные| D1
    Doctor -->|осмотр и заключение| P3
    P3 --> C2 --> D1
    P3 -->|добавление заключений| D2
    P3 --> C3

    classDef external fill:#eee4ff,stroke:#6b46c1,color:#111;
    classDef actor fill:#e6f0ff,stroke:#2b6cb0,color:#111;
    classDef process fill:#d7ebff,stroke:#2b6cb0,color:#111;
    classDef datastore fill:#d8f5d0,stroke:#2f855a,color:#111;
    classDef control fill:#fff3bf,stroke:#b7791f,color:#111;
    class Patient external;
    class Reception,Doctor actor;
    class P1,P2,P3 process;
    class D1,D2,D3 datastore;
    class C1,C2,C3 control;
```

#### 4. Лабораторные анализы

```mermaid
flowchart LR
    Lab[Медицинская лаборатория]
    Doctor[Медицинский специалист]

    P1((1. Назначение<br/>анализа))
    P2((2. Защищенный API<br/>обмен с лабораторией))
    P3((3. Сохранение<br/>результатов))

    C1[[ABAC:<br/>лечащий врач]]
    C2[[API Gateway:<br/>mTLS, OAuth2 scopes,<br/>schema validation]]
    C3[[Псевдонимизация:<br/>patient_token вместо ФИО]]
    C4[[Audit Log + SIEM]]

    D1[(D1. Lab Orders DB<br/>order_id, patient_id)]
    D2[(D2. Lab Results DB<br/>MED.LAB_RESULT, encrypted)]
    D3[(D3. Object Storage<br/>файлы результатов)]
    D4[(D4. Data Catalog / Lineage)]

    Doctor -->|назначение анализа| P1
    P1 --> C1 --> D1
    P1 --> C3 --> P2
    P2 --> C2 -->|order_id, patient_token,<br/>тип анализа| Lab
    Lab -->|результаты по order_id| P2
    P2 --> P3
    P3 -->|структурированные результаты| D2
    P3 -->|PDF/JPG результата| D3
    P3 -->|источник, получатель,<br/>цель обработки| D4
    P2 --> C4
    P3 --> C4

    classDef external fill:#eee4ff,stroke:#6b46c1,color:#111;
    classDef actor fill:#e6f0ff,stroke:#2b6cb0,color:#111;
    classDef process fill:#d7ebff,stroke:#2b6cb0,color:#111;
    classDef datastore fill:#d8f5d0,stroke:#2f855a,color:#111;
    classDef control fill:#fff3bf,stroke:#b7791f,color:#111;
    class Lab external;
    class Doctor actor;
    class P1,P2,P3 process;
    class D1,D2,D3,D4 datastore;
    class C1,C2,C3,C4 control;
```

#### 5. Прием оплаты и бухгалтерский учет

```mermaid
flowchart LR
    Patient[Пациент]
    Cashier[Кассир]
    Accountant[Бухгалтерия]
    Tax[Налоговые органы]

    P1((1. Прием<br/>оплаты))
    P2((2. Фискализация<br/>и платежный учет))
    P3((3. Передача<br/>в бухгалтерию))

    C1[[RBAC:<br/>Cashier, Accountant]]
    C2[[Data Minimization:<br/>без диагноза и MED<br/>в платежном контуре]]
    C3[[Audit Log + DLP]]

    D1[(D1. Payment DB<br/>encrypted)]
    D2[(D2. ККМ / Payment Gateway)]
    D3[(D3. 1С Бухгалтерия<br/>adapter/API)]

    Patient -->|оплата услуги| Cashier
    Cashier --> C1 --> P1
    P1 --> C2 --> P2
    P2 -->|фискальные данные| D2
    P2 -->|payment_id, сумма,<br/>appointment_id| D1
    P2 --> P3
    P3 -->|финансовое событие<br/>без медицинских деталей| D3
    Accountant --> C1 --> D3
    D3 -->|регламентированная отчетность| Tax
    P1 --> C3
    P2 --> C3
    P3 --> C3

    classDef external fill:#eee4ff,stroke:#6b46c1,color:#111;
    classDef actor fill:#e6f0ff,stroke:#2b6cb0,color:#111;
    classDef process fill:#d7ebff,stroke:#2b6cb0,color:#111;
    classDef datastore fill:#d8f5d0,stroke:#2f855a,color:#111;
    classDef control fill:#fff3bf,stroke:#b7791f,color:#111;
    class Patient,Tax external;
    class Cashier,Accountant actor;
    class P1,P2,P3 process;
    class D1,D2,D3 datastore;
    class C1,C2,C3 control;
```

#### 6. Учет ТМЦ и обмен между 1С

```mermaid
flowchart LR
    Warehouse[Склад]
    Accountant[Бухгалтерия]

    P1((1. Учет ТМЦ<br/>и закупок))
    P2((2. Контролируемая<br/>интеграция))
    P3((3. Бухгалтерская<br/>обработка))

    C1[[RBAC:<br/>WarehouseKeeper,<br/>Accountant]]
    C2[[API/Integration Bus:<br/>контракт обмена<br/>вместо непрозрачного OLE]]
    C3[[Audit Log + Lineage]]

    D1[(D1. Inventory / 1С Склад)]
    D2[(D2. Accounting / 1С Бухгалтерия)]
    D3[(D3. Data Catalog<br/>OPS.INVENTORY, FIN.ACCOUNTING)]

    Warehouse --> C1 --> P1
    P1 -->|ТМЦ, закупки,<br/>складские операции| D1
    D1 --> P2
    P2 --> C2 -->|события закупок<br/>и складского учета| D2
    Accountant --> C1 --> P3
    P3 -->|проводки, документы| D2
    P2 --> C3
    P3 --> C3
    P2 -->|lineage обмена| D3

    classDef actor fill:#e6f0ff,stroke:#2b6cb0,color:#111;
    classDef process fill:#d7ebff,stroke:#2b6cb0,color:#111;
    classDef datastore fill:#d8f5d0,stroke:#2f855a,color:#111;
    classDef control fill:#fff3bf,stroke:#b7791f,color:#111;
    class Warehouse,Accountant actor;
    class P1,P2,P3 process;
    class D1,D2,D3 datastore;
    class C1,C2,C3 control;
```

#### 7. Коммуникации и напоминания

```mermaid
flowchart LR
    Patient[Пациент]
    Reception[Ресепшен]
    Doctor[Медицинский специалист]

    P1((1. Формирование<br/>события напоминания))
    P2((2. Подготовка<br/>минимального сообщения))
    P3((3. Отправка<br/>уведомления))

    C1[[Data Minimization:<br/>без диагноза и результатов]]
    C2[[Шаблоны уведомлений<br/>+ DLP]]
    C3[[Audit Log:<br/>факт отправки]]

    D1[(D1. Appointment DB)]
    D2[(D2. Notification Service)]
    D3[(D3. Exchange/SMS/Push provider)]

    Reception -->|настройка или контроль напоминаний| P1
    D1 -->|дата, время,<br/>контактный канал| P1
    P1 --> C1 --> P2
    P2 --> C2 --> D2
    D2 --> P3
    P3 -->|напоминание о приеме| D3
    D3 -->|уведомление| Patient
    D3 -->|уведомление| Doctor
    P3 --> C3

    classDef external fill:#eee4ff,stroke:#6b46c1,color:#111;
    classDef actor fill:#e6f0ff,stroke:#2b6cb0,color:#111;
    classDef process fill:#d7ebff,stroke:#2b6cb0,color:#111;
    classDef datastore fill:#d8f5d0,stroke:#2f855a,color:#111;
    classDef control fill:#fff3bf,stroke:#b7791f,color:#111;
    class Patient external;
    class Reception,Doctor actor;
    class P1,P2,P3 process;
    class D1,D2,D3 datastore;
    class C1,C2,C3 control;
```

#### 8. Отчетность, BI, ML и AI

```mermaid
flowchart LR
    Analyst[Бизнес-аналитик]
    Management[Руководство]

    P1((1. Сбор данных<br/>через ETL/ELT))
    P2((2. Классификация<br/>и lineage))
    P3((3. Обезличивание<br/>и подготовка витрин))
    P4((4. BI / ML / AI<br/>использование))

    C1[[Data Catalog:<br/>теги, владелец,<br/>источник, цель]]
    C2[[Privacy Transform:<br/>tokenization,<br/>anonymization, aggregation]]
    C3[[ABAC + DLP<br/>для аналитиков]]
    C4[[Audit Log + SIEM]]

    D1[(D1. Operational Systems<br/>доменные сервисы)]
    D2[(D2. Data Lake Raw<br/>encrypted, tagged)]
    D3[(D3. Data Lake Clean<br/>ANALYTICS.SAFE)]
    D4[(D4. BI / ML Workspace)]

    D1 -->|контролируемая выгрузка| P1
    P1 --> D2
    P1 --> P2
    P2 --> C1 --> D2
    D2 --> P3
    P3 --> C2 --> D3
    Analyst --> C3 --> P4
    D3 -->|обезличенные витрины<br/>и датасеты| P4
    P4 --> D4
    P4 -->|P&L, ABC-анализ,<br/>модели и отчеты| Management
    P4 --> C4

    classDef external fill:#eee4ff,stroke:#6b46c1,color:#111;
    classDef actor fill:#e6f0ff,stroke:#2b6cb0,color:#111;
    classDef process fill:#d7ebff,stroke:#2b6cb0,color:#111;
    classDef datastore fill:#d8f5d0,stroke:#2f855a,color:#111;
    classDef control fill:#fff3bf,stroke:#b7791f,color:#111;
    class Management external;
    class Analyst actor;
    class P1,P2,P3,P4 process;
    class D1,D2,D3,D4 datastore;
    class C1,C2,C3,C4 control;
```

## Итог

As-Is показывает, что главный источник риска не только в отдельных файлах, а в отсутствии управляемой модели данных.
Улучшение должно начинаться с классификации, тегирования, доменного разделения данных и контроля доступа.
После этого можно безопаснее развивать портал, мобильное приложение, API лаборатории, BI, ML и AI.
