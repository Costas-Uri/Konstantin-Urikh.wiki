# ER-диаграмма для системы управления отелями

[Файл .png](https://github.com/Costas-Uri/Konstantin-Urikh/blob/main/%D0%91%D0%B0%D0%B7%D0%B0.png)

<img width="1454" height="1088" alt="База" src="https://github.com/user-attachments/assets/e2631cf3-1a65-463e-a763-58ff99d5a97d" />


Код для dbdiagram.io

````
//======================================================================
// ER-диаграмма для системы управления отелями Lauberge GA
// Проект: Lauberge GA - регистрация гостя (Check-in)
// База данных: PostgreSQL
// Автор: Константин Урих
//======================================================================

//======================================================================
// 1. Справочник отелей (hotel)
//======================================================================
Table hotel {
  id uuid [primary key, not null, unique, default: `gen_random_uuid()`, note: 'Уникальный идентификатор отеля']
  name varchar[256] [not null, note: 'Название отеля']
  address text [not null, note: 'Полный адрес отеля']
  phone varchar[32] [note: 'Контактный телефон отеля']
  email varchar[256] [note: 'Email отеля']
  is_active boolean [not null, default: true, note: 'Активен ли отель']
  created_at timestamp[0] [not null, default: `CURRENT_TIMESTAMP`, note: 'Дата создания записи']
}

//======================================================================
// 2. Гость (guest)
//======================================================================
Table guest {
  id uuid [primary key, not null, unique, default: `gen_random_uuid()`, note: 'Уникальный идентификатор гостя']
  last_name varchar[128] [not null, note: 'Фамилия гостя']
  first_name varchar[128] [not null, note: 'Имя гостя']
  middle_name varchar[128] [note: 'Отчество гостя (опционально)']
  phone varchar[32] [not null, note: 'Номер телефона гостя']
  email varchar[256] [not null, note: 'Email гостя']
  encrypted_passport_data text [note: 'Зашифрованные реквизиты основного документа (AES-256)']
  created_at timestamp[0] [not null, default: `CURRENT_TIMESTAMP`, note: 'Дата создания записи']
  updated_at timestamp[0] [not null, default: `CURRENT_TIMESTAMP`, note: 'Дата обновления записи']
}

//======================================================================
// 3. Документы гостя (guest_document)
//======================================================================
Table guest_document {
  id uuid [primary key, not null, unique, default: `gen_random_uuid()`, note: 'Уникальный идентификатор документа']
  guest_id uuid [not null, note: 'Внешний ключ к таблице guest']
  document_type varchar[32] [not null, note: 'Тип документа: PASSPORT_RF, FOREIGN_PASSPORT, VISA, MIGRATION_CARD']
  series varchar[16] [note: 'Серия документа (шифруется на уровне приложения)']
  number varchar[32] [note: 'Номер документа (шифруется на уровне приложения)']
  issued_by varchar[256] [note: 'Кем выдан документ (шифруется на уровне приложения)']
  issue_date date [note: 'Дата выдачи документа']
  expiry_date date [note: 'Дата окончания срока действия (для визы/загранпаспорта)']
  scan_file_path varchar[512] [not null, note: 'Путь к файлу скана в защищённом хранилище']
  scan_uploaded_at timestamp[0] [not null, default: `CURRENT_TIMESTAMP`, note: 'Время загрузки скана']
  scan_uploaded_by uuid [not null, note: 'ID сотрудника, загрузившего документ']
}

//======================================================================
// 4. Категория номера (room_category)
//======================================================================
Table room_category {
  id uuid [primary key, not null, unique, default: `gen_random_uuid()`, note: 'Уникальный идентификатор категории номера']
  name varchar[128] [not null, note: 'Название категории (например: Стандарт, Люкс)']
  description text [note: 'Описание категории']
  max_adults int [not null, note: 'Максимальное количество взрослых']
  max_children int [not null, note: 'Максимальное количество детей']
  base_price decimal[12,2] [not null, note: 'Базовая цена за ночь']
  is_active boolean [not null, default: true, note: 'Активна ли категория']
  created_at timestamp[0] [not null, default: `CURRENT_TIMESTAMP`, note: 'Дата создания записи']
}

//======================================================================
// 5. Номер (room)
//======================================================================
Table room {
  id uuid [primary key, not null, unique, default: `gen_random_uuid()`, note: 'Уникальный идентификатор номера']
  hotel_id uuid [not null, note: 'Внешний ключ к таблице hotel']
  room_number varchar[16] [not null, note: 'Номер комнаты']
  category_id uuid [not null, note: 'Внешний ключ к таблице room_category']
  status varchar[32] [not null, default: 'AVAILABLE', note: 'Статус номера: AVAILABLE, OCCUPIED, RESERVED, CLEANING, OUT_OF_SERVICE']
  current_booking_id uuid [note: 'ID активного бронирования (nullable)']
  floor int [note: 'Этаж расположения номера']
  created_at timestamp[0] [not null, default: `CURRENT_TIMESTAMP`, note: 'Дата создания записи']
}

//======================================================================
// 6. Бронирование (booking)
//======================================================================
Table booking {
  id uuid [primary key, not null, unique, default: `gen_random_uuid()`, note: 'Уникальный идентификатор бронирования']
  guest_id uuid [not null, note: 'Внешний ключ к таблице guest']
  room_id uuid [ref: > room.id, note: 'Назначенный номер (после шага 5)']
  hotel_id uuid [not null, note: 'Внешний ключ к таблице hotel']
  source_type varchar[32] [not null, note: 'Источник бронирования: WEBSITE_LAUBERGE, YANDEX_TRAVEL, PHONE, WALK_IN']
  check_in_date date [not null, note: 'Дата заезда']
  check_out_date date [not null, note: 'Дата выезда']
  adults_count int [not null, note: 'Количество взрослых гостей']
  children_count int [not null, default: 0, note: 'Количество детей']
  status varchar[32] [not null, default: 'DRAFT', note: 'Статус бронирования: DRAFT, CONFIRMED, PENDING_PAYMENT, PAID, CHECKED_IN, CHECKED_OUT, CANCELLED, NO_SHOW']
  total_amount decimal[12,2] [default: 0.00, note: 'Итоговая сумма после допуслуг и апсейлов']
  deposit_amount decimal[12,2] [default: 0.00, note: 'Внесённый депозит']
  created_by uuid [not null, note: 'ID сотрудника, создавшего бронь']
  checked_in_at timestamp[0] [note: 'Фактическое время завершения Check-in (шаг 9)']
  created_at timestamp[0] [not null, default: `CURRENT_TIMESTAMP`, note: 'Дата создания записи']
  updated_at timestamp[0] [not null, default: `CURRENT_TIMESTAMP`, note: 'Дата обновления записи']
}

//======================================================================
// 7. Каталог дополнительных услуг (additional_service)
//======================================================================
Table additional_service {
  id uuid [primary key, not null, unique, default: `gen_random_uuid()`, note: 'Уникальный идентификатор услуги']
  name varchar[256] [not null, note: 'Название услуги (например: Завтрак, Трансфер, SPA)']
  description text [note: 'Описание услуги']
  default_price decimal[12,2] [not null, note: 'Цена услуги по умолчанию']
  is_active boolean [not null, default: true, note: 'Активна ли услуга']
  created_at timestamp[0] [not null, default: `CURRENT_TIMESTAMP`, note: 'Дата создания записи']
}

//======================================================================
// 8. Услуги в бронировании (booking_service)
//======================================================================
Table booking_service {
  id uuid [primary key, not null, unique, default: `gen_random_uuid()`, note: 'Уникальный идентификатор записи услуги в бронировании']
  booking_id uuid [not null, note: 'Внешний ключ к таблице booking']
  service_id uuid [not null, note: 'Внешний ключ к таблице additional_service']
  quantity int [not null, default: 1, note: 'Количество единиц услуги']
  price_per_unit decimal[12,2] [not null, note: 'Цена за единицу на момент продажи']
  total_price decimal[12,2] [not null, note: 'Итоговая стоимость = quantity * price_per_unit']
  status varchar[32] [not null, default: 'requested', note: 'Статус: requested, confirmed, completed, cancelled']
  added_at timestamp[0] [not null, default: `CURRENT_TIMESTAMP`, note: 'Время добавления услуги']
}

//======================================================================
// 9. Платеж (payment)
//======================================================================
Table payment {
  id uuid [primary key, not null, unique, default: `gen_random_uuid()`, note: 'Уникальный идентификатор платежа']
  booking_id uuid [not null, note: 'Внешний ключ к таблице booking']
  amount decimal[12,2] [not null, note: 'Сумма платежа']
  currency varchar[8] [not null, default: 'RUB', note: 'Валюта платежа (ISO 4217)']
  payment_type varchar[16] [not null, note: 'Тип оплаты: CASH, CARD, ONLINE']
  status varchar[32] [not null, default: 'PENDING', note: 'Статус платежа: PENDING, SUCCESS, FAILED, REFUND_PENDING, REFUNDED']
  is_deposit boolean [not null, default: false, note: 'Признак депозита']
  payment_gateway_transaction_id varchar[256] [note: 'ID транзакции от платёжного шлюза']
  fiscal_receipt_number varchar[64] [note: 'Номер фискального чека (54-ФЗ)']
  created_at timestamp[0] [not null, default: `CURRENT_TIMESTAMP`, note: 'Время платежа']
  processed_by uuid [note: 'ID сотрудника, принявшего оплату']
}

//======================================================================
// 10. Сотрудник (employee)
//======================================================================
Table employee {
  id uuid [primary key, not null, unique, default: `gen_random_uuid()`, note: 'Уникальный идентификатор сотрудника']
  full_name varchar[256] [not null, note: 'Полное имя сотрудника']
  login varchar[128] [not null, unique, note: 'Логин для входа в систему']
  hashed_password varchar[256] [not null, note: 'Хеш пароля (bcrypt)']
  email varchar[256] [not null, unique, note: 'Email сотрудника']
  role varchar[32] [not null, note: 'Роль: RECEPTIONIST, SENIOR_ADMIN, HOTEL_MANAGER, NETWORK_ADMIN']
  hotel_id uuid [note: 'Привязка к отелю (nullable для сетевых администраторов)']
  is_active boolean [not null, default: true, note: 'Активен ли сотрудник']
  created_at timestamp[0] [not null, default: `CURRENT_TIMESTAMP`, note: 'Дата создания записи']
}

//======================================================================
// 11. Журнал аудита (audit_log)
//======================================================================
Table audit_log {
  id uuid [primary key, not null, unique, default: `gen_random_uuid()`, note: 'Уникальный идентификатор записи аудита']
  entity_type varchar[64] [not null, note: 'Тип сущности: Booking, Room, Payment и т.д.']
  entity_id uuid [not null, note: 'ID изменённой записи']
  action varchar[64] [not null, note: 'Выполненное действие: UPDATE_STATUS, ASSIGN_ROOM, CHECK_IN, PAYMENT_UPDATE']
  old_value jsonb [note: 'Старое состояние в формате JSON']
  new_value jsonb [note: 'Новое состояние в format JSON']
  performed_by_employee_id uuid [not null, note: 'ID сотрудника, выполнившего действие']
  performed_at timestamp[0] [not null, default: `CURRENT_TIMESTAMP`, note: 'Время выполнения действия']
}

//======================================================================
// Связи (Relationships) с указанием кратности
//======================================================================

// Отель -> Номера (один ко многим)
Ref: hotel.id < room.hotel_id

// Отель -> Сотрудники (один ко многим)
Ref: hotel.id < employee.hotel_id

// Отель -> Бронирования (один ко многим)
Ref: hotel.id < booking.hotel_id

// Гость -> Документы гостя (один ко многим)
Ref: guest.id < guest_document.guest_id

// Гость -> Бронирования (один ко многим)
Ref: guest.id < booking.guest_id

// Категория номера -> Номера (один ко многим)
Ref: room_category.id < room.category_id

// Бронирование -> Платежи (один ко многим)
Ref: booking.id < payment.booking_id

// Бронирование -> Услуги в бронировании (один ко многим)
Ref: booking.id < booking_service.booking_id

// Бронирование -> Журнал аудита (один ко многим)
Ref: booking.id < audit_log.entity_id

// Дополнительная услуга -> Услуги в бронировании (один ко многим)
Ref: additional_service.id < booking_service.service_id

// Сотрудник -> Бронирования (один ко многим, как создатель)
Ref: employee.id < booking.created_by

// Сотрудник -> Платежи (один ко многим, как обработавший)
Ref: employee.id < payment.processed_by

// Сотрудник -> Документы гостя (один ко многим, как загрузивший)
Ref: employee.id < guest_document.scan_uploaded_by

// Сотрудник -> Журнал аудита (один ко многим)
Ref: employee.id < audit_log.performed_by_employee_id

// Номер -> Бронирование (один к одному через current_booking_id)
Ref: booking.id - room.current_booking_id
````
# SQL-скрипт на создание таблиц в БД SQLite 
````
-- =====================================================================
-- SQLite схема базы данных для системы управления отелями Lauberge GA
-- Основано на DBML-диаграмме и требованиях Use Case "Регистрация гостя"
-- Адаптировано для SQLite (без UUID-генерации по умолчанию, без JSONB)
-- =====================================================================

-- Включаем поддержку внешних ключей (соединение должно быть с этим PRAGMA)
PRAGMA foreign_keys = ON;

-- =====================================================================
-- 1. Отели (hotel)
-- =====================================================================
CREATE TABLE hotel (
    id TEXT PRIMARY KEY NOT NULL,  -- UUID в виде текста
    name TEXT NOT NULL,
    address TEXT NOT NULL,
    phone TEXT,
    email TEXT,
    is_active INTEGER NOT NULL DEFAULT 1,  -- 1 = active, 0 = inactive
    created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP  -- ISO-строка
);

-- =====================================================================
-- 2. Категории номеров (room_category)
-- =====================================================================
CREATE TABLE room_category (
    id TEXT PRIMARY KEY NOT NULL,
    name TEXT NOT NULL,
    description TEXT,
    max_adults INTEGER NOT NULL,
    max_children INTEGER NOT NULL,
    base_price NUMERIC(12,2) NOT NULL,
    is_active INTEGER NOT NULL DEFAULT 1,
    created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- =====================================================================
-- 3. Дополнительные услуги (additional_service)
-- =====================================================================
CREATE TABLE additional_service (
    id TEXT PRIMARY KEY NOT NULL,
    name TEXT NOT NULL,
    description TEXT,
    default_price NUMERIC(12,2) NOT NULL,
    is_active INTEGER NOT NULL DEFAULT 1,
    created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- =====================================================================
-- 4. Сотрудники (employee)
-- =====================================================================
CREATE TABLE employee (
    id TEXT PRIMARY KEY NOT NULL,
    full_name TEXT NOT NULL,
    login TEXT NOT NULL UNIQUE,
    hashed_password TEXT NOT NULL,
    email TEXT NOT NULL UNIQUE,
    role TEXT NOT NULL,           -- RECEPTIONIST, SENIOR_ADMIN, HOTEL_MANAGER, NETWORK_ADMIN
    hotel_id TEXT REFERENCES hotel(id) ON DELETE SET NULL,
    is_active INTEGER NOT NULL DEFAULT 1,
    created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- =====================================================================
-- 5. Гости (guest)
-- =====================================================================
CREATE TABLE guest (
    id TEXT PRIMARY KEY NOT NULL,
    last_name TEXT NOT NULL,
    first_name TEXT NOT NULL,
    middle_name TEXT,
    phone TEXT NOT NULL,
    email TEXT NOT NULL,
    encrypted_passport_data TEXT,    -- шифрованные данные паспорта, может быть NULL если не заполнены
    created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- =====================================================================
-- 6. Номера (room)
-- Примечание: Поле current_booking_id не связано внешним ключом, чтобы избежать циклической зависимости.
-- Связь с booking обеспечивается логически через booking.room_id.
-- =====================================================================
CREATE TABLE room (
    id TEXT PRIMARY KEY NOT NULL,
    hotel_id TEXT NOT NULL REFERENCES hotel(id) ON DELETE CASCADE,
    room_number TEXT NOT NULL,
    category_id TEXT NOT NULL REFERENCES room_category(id),
    status TEXT NOT NULL DEFAULT 'AVAILABLE',   -- AVAILABLE, OCCUPIED, RESERVED, CLEANING, OUT_OF_SERVICE
    current_booking_id TEXT,                   -- ссылка на booking.id, без FK (решается логикой приложения)
    floor INTEGER,
    created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- =====================================================================
-- 7. Документы гостя (guest_document)
-- =====================================================================
CREATE TABLE guest_document (
    id TEXT PRIMARY KEY NOT NULL,
    guest_id TEXT NOT NULL REFERENCES guest(id) ON DELETE CASCADE,
    document_type TEXT NOT NULL,   -- PASSPORT_RF, FOREIGN_PASSPORT, VISA, MIGRATION_CARD
    series TEXT,
    number TEXT,
    issued_by TEXT,
    issue_date TEXT,               -- DATE (YYYY-MM-DD)
    expiry_date TEXT,
    scan_file_path TEXT NOT NULL,
    scan_uploaded_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
    scan_uploaded_by TEXT NOT NULL REFERENCES employee(id)
);

-- =====================================================================
-- 8. Бронирования (booking)
-- room_id может быть NULL, если номер ещё не назначен.
-- =====================================================================
CREATE TABLE booking (
    id TEXT PRIMARY KEY NOT NULL,
    guest_id TEXT NOT NULL REFERENCES guest(id),
    room_id TEXT REFERENCES room(id) ON DELETE SET NULL,
    hotel_id TEXT NOT NULL REFERENCES hotel(id),
    source_type TEXT NOT NULL,   -- WEBSITE_LAUBERGE, YANDEX_TRAVEL, PHONE, WALK_IN
    check_in_date TEXT NOT NULL, -- DATE
    check_out_date TEXT NOT NULL,
    adults_count INTEGER NOT NULL,
    children_count INTEGER NOT NULL DEFAULT 0,
    status TEXT NOT NULL DEFAULT 'DRAFT',  -- DRAFT, CONFIRMED, PENDING_PAYMENT, PAID, CHECKED_IN, CHECKED_OUT, CANCELLED, NO_SHOW
    total_amount NUMERIC(12,2) DEFAULT 0.00,
    deposit_amount NUMERIC(12,2) DEFAULT 0.00,
    created_by TEXT NOT NULL REFERENCES employee(id),
    checked_in_at TEXT,                   -- TIMESTAMP (NULL до завершения)
    created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- =====================================================================
-- 9. Платежи (payment)
-- =====================================================================
CREATE TABLE payment (
    id TEXT PRIMARY KEY NOT NULL,
    booking_id TEXT NOT NULL REFERENCES booking(id) ON DELETE CASCADE,
    amount NUMERIC(12,2) NOT NULL,
    currency TEXT NOT NULL DEFAULT 'RUB',
    payment_type TEXT NOT NULL,   -- CASH, CARD, ONLINE
    status TEXT NOT NULL DEFAULT 'PENDING',  -- PENDING, SUCCESS, FAILED, REFUND_PENDING, REFUNDED
    is_deposit INTEGER NOT NULL DEFAULT 0,   -- 0 = не депозит, 1 = депозит
    payment_gateway_transaction_id TEXT,
    fiscal_receipt_number TEXT,
    created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
    processed_by TEXT REFERENCES employee(id) ON DELETE SET NULL
);

-- =====================================================================
-- 10. Услуги, привязанные к бронированию (booking_service)
-- =====================================================================
CREATE TABLE booking_service (
    id TEXT PRIMARY KEY NOT NULL,
    booking_id TEXT NOT NULL REFERENCES booking(id) ON DELETE CASCADE,
    service_id TEXT NOT NULL REFERENCES additional_service(id),
    quantity INTEGER NOT NULL DEFAULT 1,
    price_per_unit NUMERIC(12,2) NOT NULL,
    total_price NUMERIC(12,2) NOT NULL,
    status TEXT NOT NULL DEFAULT 'requested',  -- requested, confirmed, completed, cancelled
    added_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- =====================================================================
-- 11. Журнал аудита (audit_log)
-- =====================================================================
CREATE TABLE audit_log (
    id TEXT PRIMARY KEY NOT NULL,
    entity_type TEXT NOT NULL,   -- Booking, Room, Payment и т.д.
    entity_id TEXT NOT NULL,     -- UUID изменённой записи
    action TEXT NOT NULL,        -- UPDATE_STATUS, ASSIGN_ROOM, CHECK_IN, PAYMENT_UPDATE
    old_value TEXT,              -- JSON (хранится как текст)
    new_value TEXT,              -- JSON
    performed_by_employee_id TEXT NOT NULL REFERENCES employee(id),
    performed_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- =====================================================================
-- Индексы для оптимизации запросов (аналог B-tree в PostgreSQL)
-- =====================================================================

-- Индексы для hotel
CREATE INDEX idx_hotel_phone ON hotel(phone);
CREATE INDEX idx_hotel_email ON hotel(email);

-- Индексы для guest
CREATE INDEX idx_guest_phone ON guest(phone);
CREATE INDEX idx_guest_email ON guest(email);
CREATE INDEX idx_guest_last_name ON guest(last_name);

-- Индексы для guest_document
CREATE INDEX idx_guest_document_guest_id ON guest_document(guest_id);
CREATE INDEX idx_guest_document_type ON guest_document(document_type);
CREATE INDEX idx_guest_document_expiry ON guest_document(expiry_date);

-- Индексы для room_category
CREATE INDEX idx_room_category_active ON room_category(is_active);

-- Индексы для room
CREATE INDEX idx_room_hotel_id ON room(hotel_id);
CREATE INDEX idx_room_category_id ON room(category_id);
CREATE INDEX idx_room_status ON room(status);
CREATE INDEX idx_room_current_booking ON room(current_booking_id);

-- Индексы для booking
CREATE INDEX idx_booking_guest_id ON booking(guest_id);
CREATE INDEX idx_booking_hotel_id ON booking(hotel_id);
CREATE INDEX idx_booking_room_id ON booking(room_id);
CREATE INDEX idx_booking_dates ON booking(check_in_date, check_out_date);
CREATE INDEX idx_booking_status ON booking(status);
CREATE INDEX idx_booking_source ON booking(source_type);
CREATE INDEX idx_booking_created_by ON booking(created_by);
CREATE INDEX idx_booking_checked_in_at ON booking(checked_in_at);

-- Индексы для payment
CREATE INDEX idx_payment_booking_id ON payment(booking_id);
CREATE INDEX idx_payment_status ON payment(status);
CREATE INDEX idx_payment_type ON payment(payment_type);
CREATE INDEX idx_payment_created_at ON payment(created_at);

-- Индексы для booking_service
CREATE INDEX idx_booking_service_booking_id ON booking_service(booking_id);
CREATE INDEX idx_booking_service_service_id ON booking_service(service_id);
CREATE INDEX idx_booking_service_status ON booking_service(status);

-- Индексы для employee
CREATE INDEX idx_employee_role ON employee(role);
CREATE INDEX idx_employee_hotel_id ON employee(hotel_id);
CREATE INDEX idx_employee_active ON employee(is_active);

-- Индексы для audit_log
CREATE INDEX idx_audit_log_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_log_performed_by ON audit_log(performed_by_employee_id);
CREATE INDEX idx_audit_log_performed_at ON audit_log(performed_at);

-- =====================================================================
-- Триггер для автоматического обновления updated_at в guest и booking
-- (имитация поведения PostgreSQL)
-- =====================================================================

-- Для таблицы guest
CREATE TRIGGER update_guest_updated_at
AFTER UPDATE ON guest
BEGIN
    UPDATE guest SET updated_at = CURRENT_TIMESTAMP WHERE id = NEW.id;
END;

-- Для таблицы booking
CREATE TRIGGER update_booking_updated_at
AFTER UPDATE ON booking
BEGIN
    UPDATE booking SET updated_at = CURRENT_TIMESTAMP WHERE id = NEW.id;
END;

-- =====================================================================
-- Примечание: 
-- 1. UUID должны генерироваться приложением перед вставкой (в SQLite нет встроенной функции gen_random_uuid()).
-- 2. Для полей типа DATE и TIMESTAMP ожидается строковый формат ISO8601 ('YYYY-MM-DD' или 'YYYY-MM-DD HH:MM:SS').
-- 3. Внешний ключ для room.current_booking_id не создан из-за циклической зависимости; целостность контролируется приложением.
-- 4. Для перечислений (ENUM) используются CHECK-ограничения при необходимости, но они опущены для краткости.
-- =====================================================================
````

# SQL-скрипт на вставку тестовых данных в таблицы БД
````
-- =====================================================================
-- Наполнение тестовыми данными (SQLite)
-- Система управления отелями Lauberge GA
-- =====================================================================

PRAGMA foreign_keys = OFF; -- Отключаем проверку FK для простоты (включаем обратно в конце)
BEGIN TRANSACTION;

-- =====================================================================
-- 1. Отели (hotel) – 3 отеля
-- =====================================================================
INSERT INTO hotel (id, name, address, phone, email, is_active, created_at) VALUES
('11111111-1111-1111-1111-111111111111', 'Lauberge Grand Moscow', 'Москва, ул. Тверская, 10', '+7 (495) 123-45-67', 'moscow@lauberge.ru', 1, '2024-01-01 10:00:00'),
('22222222-2222-2222-2222-222222222222', 'Lauberge Palace St. Petersburg', 'Санкт-Петербург, Невский пр., 25', '+7 (812) 765-43-21', 'spb@lauberge.ru', 1, '2024-01-01 10:00:00'),
('33333333-3333-3333-3333-333333333333', 'Lauberge Resort Kazan', 'Казань, ул. Баумана, 5', '+7 (843) 234-56-78', 'kazan@lauberge.ru', 1, '2024-01-01 10:00:00');

-- =====================================================================
-- 2. Категории номеров (room_category) – 5 категорий
-- =====================================================================
INSERT INTO room_category (id, name, description, max_adults, max_children, base_price, is_active, created_at) VALUES
('c1111111-1111-1111-1111-111111111111', 'Стандарт', 'Однокомнатный номер с удобствами', 2, 1, 5000.00, 1, '2024-01-01 10:00:00'),
('c2222222-2222-2222-2222-222222222222', 'Комфорт', 'Улучшенный номер с видом на город', 2, 2, 7500.00, 1, '2024-01-01 10:00:00'),
('c3333333-3333-3333-3333-333333333333', 'Люкс', 'Двухкомнатный люкс с гостиной', 3, 2, 12000.00, 1, '2024-01-01 10:00:00'),
('c4444444-4444-4444-4444-444444444444', 'Семейный', 'Две смежные комнаты', 4, 3, 10000.00, 1, '2024-01-01 10:00:00'),
('c5555555-5555-5555-5555-555555555555', 'Президентский', 'Апартаменты высшего класса', 4, 2, 25000.00, 1, '2024-01-01 10:00:00');

-- =====================================================================
-- 3. Дополнительные услуги (additional_service) – 8 услуг
-- =====================================================================
INSERT INTO additional_service (id, name, description, default_price, is_active, created_at) VALUES
('s1111111-1111-1111-1111-111111111111', 'Завтрак "шведский стол"', 'Завтрак в ресторане отеля', 1200.00, 1, '2024-01-01 10:00:00'),
('s2222222-2222-2222-2222-222222222222', 'Трансфер из аэропорта', 'Комфортабельный автомобиль', 2500.00, 1, '2024-01-01 10:00:00'),
('s3333333-3333-3333-3333-333333333333', 'SPA-процедуры (1 час)', 'Посещение спа-комплекса', 3000.00, 1, '2024-01-01 10:00:00'),
('s4444444-4444-4444-4444-444444444444', 'Парковка (сутки)', 'Охраняемая парковка', 800.00, 1, '2024-01-01 10:00:00'),
('s5555555-5555-5555-5555-555555555555', 'Дополнительное место', 'Раскладушка или детская кроватка', 1500.00, 1, '2024-01-01 10:00:00'),
('s6666666-6666-6666-6666-666666666666', 'Ранний заезд (до 12:00)', 'Заезд с 8:00', 2000.00, 1, '2024-01-01 10:00:00'),
('s7777777-7777-7777-7777-777777777777', 'Поздний выезд (до 18:00)', 'Выезд после 12:00', 2000.00, 1, '2024-01-01 10:00:00'),
('s8888888-8888-8888-8888-888888888888', 'Велнес-пакет', 'Баня + массаж', 5000.00, 1, '2024-01-01 10:00:00');

-- =====================================================================
-- 4. Сотрудники (employee) – 10 сотрудников
-- =====================================================================
INSERT INTO employee (id, full_name, login, hashed_password, email, role, hotel_id, is_active, created_at) VALUES
('e1111111-1111-1111-1111-111111111111', 'Анна Смирнова', 'anna.s', '$2y$10$abc123...', 'anna.s@lauberge.ru', 'RECEPTIONIST', '11111111-1111-1111-1111-111111111111', 1, '2024-01-01 10:00:00'),
('e2222222-2222-2222-2222-222222222222', 'Иван Петров', 'ivan.p', '$2y$10$def456...', 'ivan.p@lauberge.ru', 'RECEPTIONIST', '11111111-1111-1111-1111-111111111111', 1, '2024-01-01 10:00:00'),
('e3333333-3333-3333-3333-333333333333', 'Мария Иванова', 'maria.i', '$2y$10$ghi789...', 'maria.i@lauberge.ru', 'SENIOR_ADMIN', '11111111-1111-1111-1111-111111111111', 1, '2024-01-01 10:00:00'),
('e4444444-4444-4444-4444-444444444444', 'Дмитрий Соколов', 'dmitry.s', '$2y$10$jkl012...', 'dmitry.s@lauberge.ru', 'RECEPTIONIST', '22222222-2222-2222-2222-222222222222', 1, '2024-01-01 10:00:00'),
('e5555555-5555-5555-5555-555555555555', 'Елена Лебедева', 'elena.l', '$2y$10$mno345...', 'elena.l@lauberge.ru', 'HOTEL_MANAGER', '22222222-2222-2222-2222-222222222222', 1, '2024-01-01 10:00:00'),
('e6666666-6666-6666-6666-666666666666', 'Алексей Морозов', 'alexey.m', '$2y$10$pqr678...', 'alexey.m@lauberge.ru', 'RECEPTIONIST', '33333333-3333-3333-3333-333333333333', 1, '2024-01-01 10:00:00'),
('e7777777-7777-7777-7777-777777777777', 'Ольга Новикова', 'olga.n', '$2y$10$stu901...', 'olga.n@lauberge.ru', 'SENIOR_ADMIN', '33333333-3333-3333-3333-333333333333', 1, '2024-01-01 10:00:00'),
('e8888888-8888-8888-8888-888888888888', 'Сергей Васильев', 'sergey.v', '$2y$10$vwx234...', 'sergey.v@lauberge.ru', 'HOTEL_MANAGER', NULL, 1, '2024-01-01 10:00:00'),
('e9999999-9999-9999-9999-999999999999', 'Татьяна Кузнецова', 'tatiana.k', '$2y$10$yza567...', 'tatiana.k@lauberge.ru', 'NETWORK_ADMIN', NULL, 1, '2024-01-01 10:00:00'),
('eaaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa', 'Константин Павлов', 'konstantin.p', '$2y$10$bcd890...', 'konstantin.p@lauberge.ru', 'RECEPTIONIST', '11111111-1111-1111-1111-111111111111', 1, '2024-01-01 10:00:00');

-- =====================================================================
-- 5. Гости (guest) – 15 гостей
-- =====================================================================
INSERT INTO guest (id, last_name, first_name, middle_name, phone, email, encrypted_passport_data, created_at, updated_at) VALUES
('g1111111-1111-1111-1111-111111111111', 'Сидоров', 'Петр', 'Иванович', '+7 (916) 111-22-33', 'petr.sidorov@mail.ru', 'enc:***1***', '2024-02-01 10:00:00', '2024-02-01 10:00:00'),
('g2222222-2222-2222-2222-222222222222', 'Козлова', 'Елена', 'Александровна', '+7 (903) 222-33-44', 'elena.koz@yandex.ru', 'enc:***2***', '2024-02-02 10:00:00', '2024-02-02 10:00:00'),
('g3333333-3333-3333-3333-333333333333', 'Волков', 'Андрей', NULL, '+7 (925) 333-44-55', 'volkov_andrey@gmail.com', 'enc:***3***', '2024-02-03 10:00:00', '2024-02-03 10:00:00'),
('g4444444-4444-4444-4444-444444444444', 'Медведева', 'Светлана', 'Викторовна', '+7 (910) 444-55-66', 'svetlana.m@bk.ru', 'enc:***4***', '2024-02-04 10:00:00', '2024-02-04 10:00:00'),
('g5555555-5555-5555-5555-555555555555', 'Тимофеев', 'Максим', 'Денисович', '+7 (967) 555-66-77', 'timofeev.m@hotmail.com', 'enc:***5***', '2024-02-05 10:00:00', '2024-02-05 10:00:00'),
('g6666666-6666-6666-6666-666666666666', 'Григорьева', 'Анна', 'Сергеевна', '+7 (915) 666-77-88', 'anna_grig@list.ru', 'enc:***6***', '2024-02-06 10:00:00', '2024-02-06 10:00:00'),
('g7777777-7777-7777-7777-777777777777', 'Никитин', 'Алексей', 'Павлович', '+7 (909) 777-88-99', 'alex.nikitin@yandex.ru', 'enc:***7***', '2024-02-07 10:00:00', '2024-02-07 10:00:00'),
('g8888888-8888-8888-8888-888888888888', 'Соловьева', 'Марина', 'Игоревна', '+7 (926) 888-99-00', 'marina.s@bk.ru', 'enc:***8***', '2024-02-08 10:00:00', '2024-02-08 10:00:00'),
('g9999999-9999-9999-9999-999999999999', 'Беляев', 'Сергей', 'Николаевич', '+7 (912) 999-00-11', 's.belyaev@gmail.com', 'enc:***9***', '2024-02-09 10:00:00', '2024-02-09 10:00:00'),
('gbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb', 'Тихонова', 'Ольга', 'Владимировна', '+7 (922) 123-45-67', 'olga_t@inbox.ru', 'enc:***10***', '2024-02-10 10:00:00', '2024-02-10 10:00:00'),
('gccccccc-cccc-cccc-cccc-cccccccccccc', 'Кузнецов', 'Владимир', 'Александрович', '+7 (933) 234-56-78', 'kuznetsov_v@mail.ru', 'enc:***11***', '2024-02-11 10:00:00', '2024-02-11 10:00:00'),
('gddddddd-dddd-dddd-dddd-dddddddddddd', 'Федорова', 'Ирина', 'Петровна', '+7 (944) 345-67-89', 'irina.f@yandex.ru', 'enc:***12***', '2024-02-12 10:00:00', '2024-02-12 10:00:00'),
('geeeeeee-eeee-eeee-eeee-eeeeeeeeeeee', 'Егоров', 'Илья', 'Сергеевич', '+7 (955) 456-78-90', 'egorov_i@list.ru', 'enc:***13***', '2024-02-13 10:00:00', '2024-02-13 10:00:00'),
('gfffffff-ffff-ffff-ffff-ffffffffffff', 'Николаев', 'Денис', 'Романович', '+7 (966) 567-89-01', 'denis.n@bk.ru', 'enc:***14***', '2024-02-14 10:00:00', '2024-02-14 10:00:00'),
('g10101010-1010-1010-1010-101010101010', 'Павлова', 'Екатерина', 'Андреевна', '+7 (977) 678-90-12', 'katya.p@mail.ru', 'enc:***15***', '2024-02-15 10:00:00', '2024-02-15 10:00:00');

-- =====================================================================
-- 6. Номера (room) – 15 номеров (по 5 на отель)
-- =====================================================================
INSERT INTO room (id, hotel_id, room_number, category_id, status, current_booking_id, floor, created_at) VALUES
-- Отель Москва
('r1111111-1111-1111-1111-111111111111', '11111111-1111-1111-1111-111111111111', '101', 'c1111111-1111-1111-1111-111111111111', 'AVAILABLE', NULL, 1, '2024-01-01 10:00:00'),
('r1111112-1111-1111-1111-111111111112', '11111111-1111-1111-1111-111111111111', '102', 'c1111111-1111-1111-1111-111111111111', 'OCCUPIED', NULL, 1, '2024-01-01 10:00:00'),
('r1111113-1111-1111-1111-111111111113', '11111111-1111-1111-1111-111111111111', '201', 'c2222222-2222-2222-2222-222222222222', 'RESERVED', NULL, 2, '2024-01-01 10:00:00'),
('r1111114-1111-1111-1111-111111111114', '11111111-1111-1111-1111-111111111111', '202', 'c3333333-3333-3333-3333-333333333333', 'AVAILABLE', NULL, 2, '2024-01-01 10:00:00'),
('r1111115-1111-1111-1111-111111111115', '11111111-1111-1111-1111-111111111111', '301', 'c5555555-5555-5555-5555-555555555555', 'AVAILABLE', NULL, 3, '2024-01-01 10:00:00'),
-- Отель СПб
('r2222221-2222-2222-2222-222222222221', '22222222-2222-2222-2222-222222222222', '110', 'c1111111-1111-1111-1111-111111111111', 'AVAILABLE', NULL, 1, '2024-01-01 10:00:00'),
('r2222222-2222-2222-2222-222222222222', '22222222-2222-2222-2222-222222222222', '111', 'c1111111-1111-1111-1111-111111111111', 'OCCUPIED', NULL, 1, '2024-01-01 10:00:00'),
('r2222223-2222-2222-2222-222222222223', '22222222-2222-2222-2222-222222222222', '210', 'c4444444-4444-4444-4444-444444444444', 'RESERVED', NULL, 2, '2024-01-01 10:00:00'),
('r2222224-2222-2222-2222-222222222224', '22222222-2222-2222-2222-222222222222', '211', 'c3333333-3333-3333-3333-333333333333', 'AVAILABLE', NULL, 2, '2024-01-01 10:00:00'),
('r2222225-2222-2222-2222-222222222225', '22222222-2222-2222-2222-222222222222', '310', 'c5555555-5555-5555-5555-555555555555', 'CLEANING', NULL, 3, '2024-01-01 10:00:00'),
-- Отель Казань
('r3333331-3333-3333-3333-333333333331', '33333333-3333-3333-3333-333333333333', '15', 'c1111111-1111-1111-1111-111111111111', 'AVAILABLE', NULL, 1, '2024-01-01 10:00:00'),
('r3333332-3333-3333-3333-333333333332', '33333333-3333-3333-3333-333333333333', '16', 'c2222222-2222-2222-2222-222222222222', 'OCCUPIED', NULL, 1, '2024-01-01 10:00:00'),
('r3333333-3333-3333-3333-333333333333', '33333333-3333-3333-3333-333333333333', '25', 'c4444444-4444-4444-4444-444444444444', 'AVAILABLE', NULL, 2, '2024-01-01 10:00:00'),
('r3333334-3333-3333-3333-333333333334', '33333333-3333-3333-3333-333333333333', '26', 'c3333333-3333-3333-3333-333333333333', 'RESERVED', NULL, 2, '2024-01-01 10:00:00'),
('r3333335-3333-3333-3333-333333333335', '33333333-3333-3333-3333-333333333333', '35', 'c5555555-5555-5555-5555-555555555555', 'AVAILABLE', NULL, 3, '2024-01-01 10:00:00');

-- =====================================================================
-- 7. Документы гостей (guest_document) – по одному паспорту на каждого гостя (15 записей)
-- =====================================================================
INSERT INTO guest_document (id, guest_id, document_type, series, number, issued_by, issue_date, expiry_date, scan_file_path, scan_uploaded_at, scan_uploaded_by) VALUES
('d1111111-1111-1111-1111-111111111111', 'g1111111-1111-1111-1111-111111111111', 'PASSPORT_RF', '4512', '123456', 'ОВД "Тверской" г. Москвы', '2015-06-15', NULL, '/scans/passport_1.pdf', '2024-02-01 10:30:00', 'e1111111-1111-1111-1111-111111111111'),
('d2222222-2222-2222-2222-222222222222', 'g2222222-2222-2222-2222-222222222222', 'PASSPORT_RF', '4613', '789012', 'МВД по Республике Татарстан', '2016-03-20', NULL, '/scans/passport_2.pdf', '2024-02-02 11:00:00', 'e2222222-2222-2222-2222-222222222222'),
('d3333333-3333-3333-3333-333333333333', 'g3333333-3333-3333-3333-333333333333', 'PASSPORT_RF', '4714', '345678', 'ОМВД России по району Хамовники', '2017-08-10', NULL, '/scans/passport_3.pdf', '2024-02-03 09:15:00', 'e4444444-4444-4444-4444-444444444444'),
('d4444444-4444-4444-4444-444444444444', 'g4444444-4444-4444-4444-444444444444', 'FOREIGN_PASSPORT', '50', 'AB1234567', 'УФМС России по г. Москве', '2018-01-25', '2028-01-24', '/scans/foreign_4.pdf', '2024-02-04 14:20:00', 'e1111111-1111-1111-1111-111111111111'),
('d5555555-5555-5555-5555-555555555555', 'g5555555-5555-5555-5555-555555555555', 'PASSPORT_RF', '4815', '567890', 'ОВД "Приморский" г. СПб', '2019-05-05', NULL, '/scans/passport_5.pdf', '2024-02-05 16:45:00', 'e4444444-4444-4444-4444-444444444444'),
('d6666666-6666-6666-6666-666666666666', 'g6666666-6666-6666-6666-666666666666', 'PASSPORT_RF', '4916', '901234', 'МВД по Республике Башкортостан', '2020-07-19', NULL, '/scans/passport_6.pdf', '2024-02-06 12:10:00', 'e6666666-6666-6666-6666-666666666666'),
('d7777777-7777-7777-7777-777777777777', 'g7777777-7777-7777-7777-777777777777', 'PASSPORT_RF', '5017', '123789', 'ОМВД России по району Якиманка', '2021-09-11', NULL, '/scans/passport_7.pdf', '2024-02-07 10:00:00', 'e6666666-6666-6666-6666-666666666666'),
('d8888888-8888-8888-8888-888888888888', 'g8888888-8888-8888-8888-888888888888', 'VISA', 'C', 'V1234567', 'Посольство РФ в Германии', '2022-02-18', '2025-02-17', '/scans/visa_8.pdf', '2024-02-08 13:30:00', 'e1111111-1111-1111-1111-111111111111'),
('d9999999-9999-9999-9999-999999999999', 'g9999999-9999-9999-9999-999999999999', 'PASSPORT_RF', '5118', '456012', 'УФМС по Краснодарскому краю', '2023-04-02', NULL, '/scans/passport_9.pdf', '2024-02-09 15:20:00', 'e2222222-2222-2222-2222-222222222222'),
('dbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb', 'gbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb', 'FOREIGN_PASSPORT', '51', 'CD9876543', 'ГУ МВД России по г. Москве', '2024-01-10', '2034-01-09', '/scans/foreign_10.pdf', '2024-02-10 09:45:00', 'eaaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa'),
('dccccccc-cccc-cccc-cccc-cccccccccccc', 'gccccccc-cccc-cccc-cccc-cccccccccccc', 'PASSPORT_RF', '5219', '789123', 'ОВД "Центральный" г. Воронеж', '2014-11-20', NULL, '/scans/passport_11.pdf', '2024-02-11 11:00:00', 'e1111111-1111-1111-1111-111111111111'),
('dddddddd-dddd-dddd-dddd-dddddddddddd', 'gddddddd-dddd-dddd-dddd-dddddddddddd', 'PASSPORT_RF', '5320', '456789', 'МВД по Нижегородской области', '2015-12-30', NULL, '/scans/passport_12.pdf', '2024-02-12 14:10:00', 'e4444444-4444-4444-4444-444444444444'),
('deeeeeee-eeee-eeee-eeee-eeeeeeeeeeee', 'geeeeeee-eeee-eeee-eeee-eeeeeeeeeeee', 'MIGRATION_CARD', NULL, 'MC987654', 'УВМ УМВД России по г. СПб', '2024-01-15', '2024-12-31', '/scans/migration_13.pdf', '2024-02-13 16:30:00', 'e4444444-4444-4444-4444-444444444444'),
('dfffffff-ffff-ffff-ffff-ffffffffffff', 'gfffffff-ffff-ffff-ffff-ffffffffffff', 'PASSPORT_RF', '5421', '123098', 'ОВД "Северный" г. Ростов-на-Дону', '2016-05-22', NULL, '/scans/passport_14.pdf', '2024-02-14 10:15:00', 'e6666666-6666-6666-6666-666666666666'),
('d10101010-1010-1010-1010-101010101010', 'g10101010-1010-1010-1010-101010101010', 'PASSPORT_RF', '5522', '654321', 'УМВД России по Свердловской области', '2017-07-13', NULL, '/scans/passport_15.pdf', '2024-02-15 12:00:00', 'eaaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa');

-- =====================================================================
-- 8. Бронирования (booking) – 12 бронирований (разные статусы, даты)
-- =====================================================================
INSERT INTO booking (id, guest_id, room_id, hotel_id, source_type, check_in_date, check_out_date, adults_count, children_count, status, total_amount, deposit_amount, created_by, checked_in_at, created_at, updated_at) VALUES
-- CHECKED_IN (активные заселения)
('b1111111-1111-1111-1111-111111111111', 'g1111111-1111-1111-1111-111111111111', 'r1111112-1111-1111-1111-111111111112', '11111111-1111-1111-1111-111111111111', 'WEBSITE_LAUBERGE', '2025-05-10', '2025-05-15', 1, 0, 'CHECKED_IN', 27500.00, 5000.00, 'e1111111-1111-1111-1111-111111111111', '2025-05-10 14:00:00', '2025-05-01 10:00:00', '2025-05-10 14:00:00'),
('b2222222-2222-2222-2222-222222222222', 'g2222222-2222-2222-2222-222222222222', 'r2222222-2222-2222-2222-222222222222', '22222222-2222-2222-2222-222222222222', 'YANDEX_TRAVEL', '2025-05-12', '2025-05-18', 2, 1, 'CHECKED_IN', 52000.00, 10000.00, 'e4444444-4444-4444-4444-444444444444', '2025-05-12 13:45:00', '2025-05-01 15:30:00', '2025-05-12 13:45:00'),
('b3333333-3333-3333-3333-333333333333', 'g3333333-3333-3333-3333-333333333333', 'r3333332-3333-3333-3333-333333333332', '33333333-3333-3333-3333-333333333333', 'PHONE', '2025-05-14', '2025-05-20', 2, 0, 'CHECKED_IN', 42000.00, 7000.00, 'e6666666-6666-6666-6666-666666666666', '2025-05-14 12:20:00', '2025-05-02 09:00:00', '2025-05-14 12:20:00'),
-- PAID (оплачено, заселение в будущем)
('b4444444-4444-4444-4444-444444444444', 'g4444444-4444-4444-4444-444444444444', 'r1111113-1111-1111-1111-111111111113', '11111111-1111-1111-1111-111111111111', 'WEBSITE_LAUBERGE', '2025-06-01', '2025-06-05', 2, 0, 'PAID', 35000.00, 15000.00, 'e2222222-2222-2222-2222-222222222222', NULL, '2025-05-15 11:00:00', '2025-05-15 11:00:00'),
('b5555555-5555-5555-5555-555555555555', 'g5555555-5555-5555-5555-555555555555', 'r2222223-2222-2222-2222-222222222223', '22222222-2222-2222-2222-222222222222', 'YANDEX_TRAVEL', '2025-06-10', '2025-06-12', 3, 1, 'PAID', 22000.00, 5000.00, 'e4444444-4444-4444-4444-444444444444', NULL, '2025-05-20 14:00:00', '2025-05-20 14:00:00'),
('b6666666-6666-6666-6666-666666666666', 'g6666666-6666-6666-6666-666666666666', 'r3333334-3333-3333-3333-333333333334', '33333333-3333-3333-3333-333333333333', 'PHONE', '2025-06-20', '2025-06-25', 2, 2, 'PAID', 65000.00, 20000.00, 'e6666666-6666-6666-6666-666666666666', NULL, '2025-05-25 12:00:00', '2025-05-25 12:00:00'),
-- CONFIRMED (подтверждено, не оплачено)
('b7777777-7777-7777-7777-777777777777', 'g7777777-7777-7777-7777-777777777777', 'r1111114-1111-1111-1111-111111111114', '11111111-1111-1111-1111-111111111111', 'WEBSITE_LAUBERGE', '2025-07-01', '2025-07-03', 1, 0, 'CONFIRMED', 10000.00, 0.00, 'e1111111-1111-1111-1111-111111111111', NULL, '2025-06-01 09:00:00', '2025-06-01 09:00:00'),
('b8888888-8888-8888-8888-888888888888', 'g8888888-8888-8888-8888-888888888888', 'r2222224-2222-2222-2222-222222222224', '22222222-2222-2222-2222-222222222222', 'YANDEX_TRAVEL', '2025-07-10', '2025-07-14', 2, 0, 'CONFIRMED', 30000.00, 0.00, 'e4444444-4444-4444-4444-444444444444', NULL, '2025-06-05 10:30:00', '2025-06-05 10:30:00'),
-- DRAFT (черновик)
('b9999999-9999-9999-9999-999999999999', 'g9999999-9999-9999-9999-999999999999', NULL, '33333333-3333-3333-3333-333333333333', 'WALK_IN', '2025-08-01', '2025-08-05', 2, 1, 'DRAFT', 0.00, 0.00, 'e6666666-6666-6666-6666-666666666666', NULL, '2025-06-10 15:00:00', '2025-06-10 15:00:00'),
-- CANCELLED
('baaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa', 'gbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb', 'r1111111-1111-1111-1111-111111111111', '11111111-1111-1111-1111-111111111111', 'PHONE', '2025-04-01', '2025-04-03', 2, 0, 'CANCELLED', 8000.00, 0.00, 'e1111111-1111-1111-1111-111111111111', NULL, '2025-03-20 08:00:00', '2025-03-20 08:00:00'),
('bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb', 'gccccccc-cccc-cccc-cccc-cccccccccccc', 'r2222221-2222-2222-2222-222222222221', '22222222-2222-2222-2222-222222222222', 'YANDEX_TRAVEL', '2025-04-15', '2025-04-18', 3, 0, 'CANCELLED', 18000.00, 5000.00, 'e4444444-4444-4444-4444-444444444444', NULL, '2025-04-01 09:00:00', '2025-04-01 09:00:00'),
-- NO_SHOW
('bccccccc-cccc-cccc-cccc-cccccccccccc', 'gddddddd-dddd-dddd-dddd-dddddddddddd', 'r3333331-3333-3333-3333-333333333331', '33333333-3333-3333-3333-333333333333', 'WEBSITE_LAUBERGE', '2025-03-20', '2025-03-22', 1, 0, 'NO_SHOW', 4000.00, 4000.00, 'e6666666-6666-6666-6666-666666666666', NULL, '2025-02-28 10:00:00', '2025-02-28 10:00:00');

-- =====================================================================
-- 8b. Обновим current_booking_id в комнатах, где есть CHECKED_IN или PAID (но только для активных)
-- Упрощённо: для CHECKED_IN и PAID, которые ещё не выехали (check_out_date >= текущая дата)
-- Здесь для теста обновим несколько номеров
-- =====================================================================
UPDATE room SET current_booking_id = 'b1111111-1111-1111-1111-111111111111' WHERE id = 'r1111112-1111-1111-1111-111111111112';
UPDATE room SET current_booking_id = 'b2222222-2222-2222-2222-222222222222' WHERE id = 'r2222222-2222-2222-2222-222222222222';
UPDATE room SET current_booking_id = 'b3333333-3333-3333-3333-333333333333' WHERE id = 'r3333332-3333-3333-3333-333333333332';
UPDATE room SET current_booking_id = 'b4444444-4444-4444-4444-444444444444' WHERE id = 'r1111113-1111-1111-1111-111111111113';
UPDATE room SET current_booking_id = 'b5555555-5555-5555-5555-555555555555' WHERE id = 'r2222223-2222-2222-2222-222222222223';
UPDATE room SET current_booking_id = 'b6666666-6666-6666-6666-666666666666' WHERE id = 'r3333334-3333-3333-3333-333333333334';
-- Остальные оставляем NULL

-- =====================================================================
-- 9. Платежи (payment) – по одному-два на бронирование (10 записей)
-- =====================================================================
INSERT INTO payment (id, booking_id, amount, currency, payment_type, status, is_deposit, payment_gateway_transaction_id, fiscal_receipt_number, created_at, processed_by) VALUES
('p1111111-1111-1111-1111-111111111111', 'b1111111-1111-1111-1111-111111111111', 5000.00, 'RUB', 'CARD', 'SUCCESS', 1, 'txn_001', 'FR123456', '2025-05-01 10:00:00', 'e1111111-1111-1111-1111-111111111111'),
('p1111112-1111-1111-1111-111111111112', 'b1111111-1111-1111-1111-111111111111', 22500.00, 'RUB', 'ONLINE', 'SUCCESS', 0, 'txn_002', 'FR123457', '2025-05-10 14:00:00', 'e1111111-1111-1111-1111-111111111111'),
('p2222222-2222-2222-2222-222222222222', 'b2222222-2222-2222-2222-222222222222', 10000.00, 'RUB', 'CASH', 'SUCCESS', 1, NULL, 'FR123458', '2025-05-01 15:30:00', 'e4444444-4444-4444-4444-444444444444'),
('p2222223-2222-2222-2222-222222222223', 'b2222222-2222-2222-2222-222222222222', 42000.00, 'RUB', 'CARD', 'SUCCESS', 0, 'txn_003', 'FR123459', '2025-05-12 13:45:00', 'e4444444-4444-4444-4444-444444444444'),
('p3333333-3333-3333-3333-333333333333', 'b3333333-3333-3333-3333-333333333333', 7000.00, 'RUB', 'CARD', 'SUCCESS', 1, 'txn_004', 'FR123460', '2025-05-02 09:00:00', 'e6666666-6666-6666-6666-666666666666'),
('p3333334-3333-3333-3333-333333333334', 'b3333333-3333-3333-3333-333333333333', 35000.00, 'RUB', 'ONLINE', 'SUCCESS', 0, 'txn_005', 'FR123461', '2025-05-14 12:20:00', 'e6666666-6666-6666-6666-666666666666'),
('p4444444-4444-4444-4444-444444444444', 'b4444444-4444-4444-4444-444444444444', 15000.00, 'RUB', 'CARD', 'SUCCESS', 1, 'txn_006', 'FR123462', '2025-05-15 11:00:00', 'e2222222-2222-2222-2222-222222222222'),
('p5555555-5555-5555-5555-555555555555', 'b5555555-5555-5555-5555-555555555555', 5000.00, 'RUB', 'ONLINE', 'SUCCESS', 1, 'txn_007', 'FR123463', '2025-05-20 14:00:00', 'e4444444-4444-4444-4444-444444444444'),
('p6666666-6666-6666-6666-666666666666', 'b6666666-6666-6666-6666-666666666666', 20000.00, 'RUB', 'CARD', 'SUCCESS', 1, 'txn_008', 'FR123464', '2025-05-25 12:00:00', 'e6666666-6666-6666-6666-666666666666'),
('pbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb', 'bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb', 5000.00, 'RUB', 'CARD', 'REFUNDED', 1, 'txn_009', 'FR123465', '2025-04-01 09:00:00', 'e4444444-4444-4444-4444-444444444444');

-- =====================================================================
-- 10. Услуги бронирования (booking_service) – по 1-3 услуги на некоторые бронирования
-- =====================================================================
INSERT INTO booking_service (id, booking_id, service_id, quantity, price_per_unit, total_price, status, added_at) VALUES
('bs111111-1111-1111-1111-111111111111', 'b1111111-1111-1111-1111-111111111111', 's1111111-1111-1111-1111-111111111111', 5, 1200.00, 6000.00, 'confirmed', '2025-05-01 10:00:00'),
('bs111112-1111-1111-1111-111111111112', 'b1111111-1111-1111-1111-111111111111', 's4444444-4444-4444-4444-444444444444', 5, 800.00, 4000.00, 'confirmed', '2025-05-01 10:00:00'),
('bs222221-2222-2222-2222-222222222221', 'b2222222-2222-2222-2222-222222222222', 's1111111-1111-1111-1111-111111111111', 6, 1200.00, 7200.00, 'confirmed', '2025-05-01 15:30:00'),
('bs222222-2222-2222-2222-222222222222', 'b2222222-2222-2222-2222-222222222222', 's3333333-3333-3333-3333-333333333333', 2, 3000.00, 6000.00, 'confirmed', '2025-05-01 15:30:00'),
('bs333331-3333-3333-3333-333333333331', 'b3333333-3333-3333-3333-333333333333', 's5555555-5555-5555-5555-555555555555', 1, 1500.00, 1500.00, 'confirmed', '2025-05-02 09:00:00'),
('bs444441-4444-4444-4444-444444444441', 'b4444444-4444-4444-4444-444444444444', 's1111111-1111-1111-1111-111111111111', 4, 1200.00, 4800.00, 'confirmed', '2025-05-15 11:00:00'),
('bs444442-4444-4444-4444-444444444442', 'b4444444-4444-4444-4444-444444444444', 's6666666-6666-6666-6666-666666666666', 1, 2000.00, 2000.00, 'confirmed', '2025-05-15 11:00:00'),
('bs555551-5555-5555-5555-555555555551', 'b5555555-5555-5555-5555-555555555555', 's2222222-2222-2222-2222-222222222222', 1, 2500.00, 2500.00, 'confirmed', '2025-05-20 14:00:00'),
('bs666661-6666-6666-6666-666666666661', 'b6666666-6666-6666-6666-666666666666', 's8888888-8888-8888-8888-888888888888', 2, 5000.00, 10000.00, 'confirmed', '2025-05-25 12:00:00'),
('bs777771-7777-7777-7777-777777777771', 'b7777777-7777-7777-7777-777777777777', 's1111111-1111-1111-1111-111111111111', 3, 1200.00, 3600.00, 'requested', '2025-06-01 09:00:00');

-- =====================================================================
-- 11. Журнал аудита (audit_log) – 15 записей для различных действий
-- =====================================================================
INSERT INTO audit_log (id, entity_type, entity_id, action, old_value, new_value, performed_by_employee_id, performed_at) VALUES
('a1111111-1111-1111-1111-111111111111', 'Booking', 'b1111111-1111-1111-1111-111111111111', 'UPDATE_STATUS', '{"status":"PAID"}', '{"status":"CHECKED_IN"}', 'e1111111-1111-1111-1111-111111111111', '2025-05-10 14:00:00'),
('a1111112-1111-1111-1111-111111111112', 'Room', 'r1111112-1111-1111-1111-111111111112', 'UPDATE_STATUS', '{"status":"RESERVED"}', '{"status":"OCCUPIED"}', 'e1111111-1111-1111-1111-111111111111', '2025-05-10 14:00:00'),
('a2222222-2222-2222-2222-222222222222', 'Booking', 'b2222222-2222-2222-2222-222222222222', 'ASSIGN_ROOM', '{"room_id":null}', '{"room_id":"r2222222-2222-2222-2222-222222222222"}', 'e4444444-4444-4444-4444-444444444444', '2025-05-12 13:30:00'),
('a2222223-2222-2222-2222-222222222223', 'Booking', 'b2222222-2222-2222-2222-222222222222', 'CHECK_IN', '{"status":"PAID"}', '{"status":"CHECKED_IN", "checked_in_at":"2025-05-12 13:45:00"}', 'e4444444-4444-4444-4444-444444444444', '2025-05-12 13:45:00'),
('a3333333-3333-3333-3333-333333333333', 'Payment', 'p3333333-3333-3333-3333-333333333333', 'PAYMENT_UPDATE', '{"status":"PENDING"}', '{"status":"SUCCESS"}', 'e6666666-6666-6666-6666-666666666666', '2025-05-02 09:05:00'),
('a4444444-4444-4444-4444-444444444444', 'Booking', 'b4444444-4444-4444-4444-444444444444', 'UPDATE_STATUS', '{"status":"CONFIRMED"}', '{"status":"PAID"}', 'e2222222-2222-2222-2222-222222222222', '2025-05-15 11:00:00'),
('a5555555-5555-5555-5555-555555555555', 'Booking', 'b5555555-5555-5555-5555-555555555555', 'UPDATE_STATUS', '{"status":"DRAFT"}', '{"status":"PAID"}', 'e4444444-4444-4444-4444-444444444444', '2025-05-20 14:00:00'),
('a6666666-6666-6666-6666-666666666666', 'Room', 'r3333332-3333-3333-3333-333333333332', 'UPDATE_STATUS', '{"status":"AVAILABLE"}', '{"status":"OCCUPIED"}', 'e6666666-6666-6666-6666-666666666666', '2025-05-14 12:20:00'),
('a7777777-7777-7777-7777-777777777777', 'Booking', 'b7777777-7777-7777-7777-777777777777', 'UPDATE_STATUS', '{"status":"DRAFT"}', '{"status":"CONFIRMED"}', 'e1111111-1111-1111-1111-111111111111', '2025-06-01 09:00:00'),
('a8888888-8888-8888-8888-888888888888', 'Payment', 'pbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb', 'PAYMENT_UPDATE', '{"status":"SUCCESS"}', '{"status":"REFUNDED"}', 'e4444444-4444-4444-4444-444444444444', '2025-04-05 10:00:00'),
('a9999999-9999-9999-9999-999999999999', 'Booking', 'baaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa', 'UPDATE_STATUS', '{"status":"CONFIRMED"}', '{"status":"CANCELLED"}', 'e1111111-1111-1111-1111-111111111111', '2025-03-25 12:00:00'),
('aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa', 'Room', 'r2222225-2222-2222-2222-222222222225', 'UPDATE_STATUS', '{"status":"OCCUPIED"}', '{"status":"CLEANING"}', 'e4444444-4444-4444-4444-444444444444', '2025-05-20 11:00:00'),
('abbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb', 'Booking', 'bccccccc-cccc-cccc-cccc-cccccccccccc', 'UPDATE_STATUS', '{"status":"CONFIRMED"}', '{"status":"NO_SHOW"}', 'e6666666-6666-6666-6666-666666666666', '2025-03-23 08:00:00'),
('accccccc-cccc-cccc-cccc-cccccccccccc', 'Payment', 'p6666666-6666-6666-6666-666666666666', 'PAYMENT_UPDATE', '{"status":"PENDING"}', '{"status":"SUCCESS"}', 'e6666666-6666-6666-6666-666666666666', '2025-05-25 12:05:00'),
('addddddd-dddd-dddd-dddd-dddddddddddd', 'Booking', 'b6666666-6666-6666-6666-666666666666', 'ASSIGN_ROOM', '{"room_id":null}', '{"room_id":"r3333334-3333-3333-3333-333333333334"}', 'e6666666-6666-6666-6666-666666666666', '2025-05-25 12:00:00');

COMMIT;
PRAGMA foreign_keys = ON;
````
# SQLite база с тестовыми данными в DBeaver 

Данные связаны (FK работают)

<img width="812" height="440" alt="image" src="https://github.com/user-attachments/assets/71e8d80c-03a4-4606-a63e-d84f1075436d" />

