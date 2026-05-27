# UML Sequence диаграмма
Процесс заселения гостя в отель (Процесс Check-in)

[Файл .png](https://github.com/Costas-Uri/Konstantin-Urikh/blob/main/UML%20Sequence%20%D0%B4%D0%B8%D0%B0%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B0.png)

<img width="1000" height="1175" alt="UML Sequence диаграмма" src="https://github.com/user-attachments/assets/e8850eae-c638-434a-8f43-769d7a21c7fe" />


## Код для PlantUML (https://plantuml.com/ru/): 
````
@startuml
skinparam responseMessageBelowArrow true
skinparam activationWidth 10
skinparam sequenceMessageAlign center

actor Ресепшионист
actor Гость
participant "Web/Mobile Frontend" as Frontend
participant "API Gateway" as Gateway
participant "Booking Service" as BookingService
participant "Guest Service" as GuestService
participant "Payment Service" as PaymentService
participant "Document Service" as DocumentService
participant "Notification Service" as NotificationService
database "PostgreSQL (БД)" as DB
participant "File Storage" as FileStorage
participant "Яндекс.Путешествия" as Yandex
participant "Платёжный шлюз" as PaymentGateway
participant "Онлайн-касса (54-ФЗ)" as CashRegister

' Шаг 1: Открытие экрана
Ресепшионист -> Frontend : Открыть экран Check-in
activate Frontend
Frontend --> Ресепшионист : Отображён экран поиска (F1)
deactivate Frontend

' Шаг 2: Поиск или Walk-in
Ресепшионист -> Frontend : Ввести критерии / Выбрать Walk-in
activate Frontend
Frontend -> Gateway : Найти бронирование GET /bookings/search
activate Gateway
Gateway -> BookingService : Маршрутизация запроса
activate BookingService
BookingService -> DB : Поиск бронирования по критериям
activate DB
alt Бронирование найдено
  DB --> BookingService : Данные бронирования
  
  BookingService --> Gateway : Карточка бронирования
  
  Gateway --> Frontend : Карточка бронирования (F2)
  
else Бронирование не найдено (AC2.1)
  DB --> BookingService : Пустой результат
  deactivate DB
  BookingService --> Gateway : 404 "Бронирование не найдено"
  deactivate BookingService
  Gateway --> Frontend : 404 Предложение начать Walk-in
  deactivate Gateway
end
Frontend --> Ресепшионист : Результот поиска отображён
deactivate Frontend

' Шаг 3: Walk-in (выбор дат и номера)
opt Сценарий Walk-in
  Ресепшионист -> Frontend : Выбрать даты и категорию номера
  activate Frontend
  Frontend -> BookingService : Проверить доступность GET /rooms/availability
  activate BookingService
  BookingService -> DB : Запрос свободных номеров
  activate DB
  alt Нет свободных номеров (AC3.1)
    DB --> BookingService : Пустой список
    BookingService --> Frontend : 200 "Нет доступных номеров на выбранные даты"
    
    Frontend --> Ресепшионист : Сообщение "Нет номеров"
    
  else Есть свободные номера
    DB --> BookingService : Список номеров
    deactivate DB
    BookingService --> Frontend : Список доступных номеров (F3)
    BookingService -> DB : Оптимистичная блокировка POST /rooms/lock
    activate DB
    DB --> BookingService : Номер заблокирован
    deactivate DB
    BookingService -> Yandex : Обновить доступность POST /channel/availability
    activate Yandex
    Yandex --> BookingService : Подтверждение синхронизации
    deactivate Yandex
    deactivate BookingService
    Frontend --> Ресепшионист : Номера отображены, номер заблокирован
    deactivate Frontend
  end
end

' Шаг 4: Ввод и валидация данных гостя
Ресепшионист -> Frontend : Ввести ФИО, контакты, реквизиты + загрузить сканы
activate Frontend
Frontend -> Frontend : Frontend-валидация форматов и обязательных полей
activate Frontend
deactivate Frontend
Frontend -> GuestService : Сохранить черновик POST /guests/draft
activate GuestService
GuestService -> FileStorage : Загрузка скан-копий (проверка размера/MIME)
activate FileStorage
alt Файл не соответствует требованиям (AC4.2)
  FileStorage --> GuestService : 400 INVALID_FILE
  deactivate FileStorage
  GuestService --> Frontend : 400 "Допустимы JPG, PNG, PDF до 10 МБ"
else Формат/разверка файла OK
  deactivate FileStorage
  GuestService -> GuestService : Regex-валидация реквизитов
  activate GuestService
  deactivate GuestService
  GuestService -> DB : Сохранить черновик гостя и привязать к брони
  activate DB
  DB --> GuestService : OK
  deactivate DB
  GuestService --> Frontend : Данные сохранены, статус "Документы загружены"
end
deactivate GuestService
Frontend --> Ресепшионист : Статус валидации отображён
deactivate Frontend

' Шаг 5: Назначение номера и апсейл
Ресепшионист -> Frontend : Подтвердить номер / Принять апсейл
activate Frontend
Frontend -> BookingService : Закрепить номер POST /bookings/{id}/assign-room
activate BookingService
alt Попытка изменения тарифа без прав (AC5.1)
  BookingService -> BookingService : Проверка роли пользователя
  activate BookingService
  
  BookingService --> Frontend : 403 INSUFFICIENT_PRIVILEGES
  deactivate BookingService
  Frontend --> Ресепшионист : Запрос подтверждения у Старшего администратора
else Проверка и закрепление номера
  BookingService -> DB : Обновление брони номером/тарифом
  activate DB
  alt Номер стал недоступен (гонка данных AC5.2)
    DB --> BookingService : 409 CONFLICT
    
    BookingService --> Frontend : 409 Предложить альтернативные номера
  else Успешное обновление
    DB --> BookingService : OK
    deactivate DB
    BookingService --> Frontend : Номер закреплён, стоимость обновлена
  end
  deactivate BookingService
  Frontend --> Ресепшионист : Результат назначения отображён
end
deactivate Frontend

' Шаг 6: Спец. пожелания и доп. услуги
Ресепшионист -> Frontend : Добавить доп. услуги (завтрак, трансфер)
activate Frontend
Frontend -> BookingService : Добавить услуги POST /bookings/{id}/services
activate BookingService
BookingService -> DB : Обновить состав услуг, пересчитать итоговую сумму
activate DB
DB --> BookingService : OK
deactivate DB
BookingService --> Frontend : Услуги добавлены, сумма пересчитана
deactivate BookingService
Frontend --> Ресепшионист : Итоговая стоимость обновлена
deactivate Frontend

' Шаг 7: Финальный расчёт и оплата
Ресепшионист -> Frontend : Выбрать тип оплаты, подтвердить расчёт
activate Frontend
Frontend -> PaymentService : Инициировать оплату POST /payments/init
activate PaymentService
PaymentService -> PaymentGateway : Провести платёж / Внести депозит
activate PaymentGateway
alt Отказ платёжного шлюза (AC7.2)
  PaymentGateway --> PaymentService : 402 PAYMENT_DECLINED
  
  PaymentService --> Frontend : 402 "Предложить гостю другой способ оплаты"
  
else Платёж успешен
  PaymentGateway --> PaymentService : 200 OK
  deactivate PaymentGateway
  PaymentService -> CashRegister : Фискализировать чек POST /fiscalize
  activate CashRegister
  alt Ошибка связи с онлайн-кассой (AC7.1)
    CashRegister --> PaymentService : 5xx / Тайм-аут
    
    PaymentService -> DB : Сохранить чек в очередь fiscalization_queue
    activate DB
    DB --> PaymentService : OK
    deactivate DB
    PaymentService --> Frontend : 202 ACCEPTED_FOR_FISCALIZATION
  else Успешная фискализация
    CashRegister --> PaymentService : Чек отправлен в ОФД
    deactivate CashRegister
    PaymentService --> Frontend : Статус "Оплачено" или "Депозит внесён"
  end
  deactivate PaymentService
end
Frontend --> Ресепшионист : Статус оплаты отображён
deactivate Frontend

' Шаг 8: Подписание согласия на ПДн
Гость -> Frontend : Подписать согласие (биометрия/пароль)
activate Frontend
alt Гость отказывается подписывать (AC8.1)
  Frontend --> Гость : Блокировка кнопки "Завершить"
  Frontend --> Ресепшионист : Опция "Запросить менеджера"
  
else Согласие получено
  Frontend -> DocumentService : Сохранить согласие POST /consents/sign
  activate DocumentService
  DocumentService -> DB : Записать согласие с метаданными (время, IP, ID сотрудника)
  activate DB
  DB --> DocumentService : OK
  deactivate DB
  DocumentService --> Frontend : Статус "Согласие получено"
  deactivate DocumentService
  Frontend --> Гость : Подтверждение
  Frontend --> Ресепшионист : Согласие зафиксировано
  deactivate Frontend
end

' Шаг 9: Завершение Check-in
Frontend -> BookingService : Завершить Check-in POST /bookings/{id}/checkin
activate BookingService
BookingService -> DB : Транзакция: статус брони="Заселён", статус номера="Занят"
activate DB
alt Сбой при обновлении статуса (AC9.1)
  DB --> BookingService : 500 DB_UPDATE_FAILED
  
  BookingService -> BookingService : Откат транзакции
  activate BookingService
  
  BookingService --> Frontend : 500 "Требуется ручная проверка"
  deactivate BookingService
else Успешное обновление
  DB --> BookingService : OK
  deactivate DB
  BookingService -> NotificationService : Отправить подтверждение гостю (email/SMS)
  activate NotificationService
  alt Ошибка отправки уведомления (AC9.2)
    NotificationService --> NotificationService : Поставить в очередь повторной отправки
    activate NotificationService
    deactivate NotificationService
    NotificationService --> BookingService : Уведомление в очереди
  else Успешная отправка
    NotificationService --> BookingService : Уведомление отправлено
  end
  deactivate NotificationService
  BookingService -> Yandex : Синхронизировать статус POST /channel/sync-status
  activate Yandex
  Yandex --> BookingService : Подтверждение синхронизации
  deactivate Yandex
  BookingService --> Frontend : Экран успеха (F8)
  deactivate BookingService
end
Frontend --> Ресепшионист : Процесс Check-in завершён
deactivate Frontend

@enduml
````