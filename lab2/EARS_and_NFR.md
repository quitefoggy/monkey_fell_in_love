# EARS

User story: unknown user wants to purchase ticket

WHILE keeping the information about chosen ticket, WHEN user decides to book the ticket, the system SHALL forward user to login page


User story: authenticated user want to see their purchased tickets

WHILE enternally logging who and to which portion got access to database, WHEN user clicks on specified menu, the system SHALL return list of purchased tickets


User story: known worker decides to post some news

WHILE checking for available place in database, WHEN worker filled in the news and presses post button, the system SHALL ask confirmation and add the post to databse on confirm


# NFR

- термінал/фронтенд системи для кінцевого користувача має бути доступна як на комп'ютері так і на смартфоні, через веб-інтерфейс, який підтримує версії браузерів не старші за 8 років (на момент 2026 року, це підтримка версії браузерів з 2018 і новіше)
- кінцевий фронтенд не може використовувати більше ніж 128мб оперативної пам'яті, для обох платформ
- ідентифікаційні дані користувача не зберігаються у відкритому форматі, зберігаються лише хеши комбінації (умовної) електронної пошти та паролю
- решта інформації про користувача не кодується, і за бажанням користувача може бути вільнодоступною
- фронтенд має чітко відокремлювати текст для систем читання з екрану які вбудовані у ОС комп'ютера/телефона (як от VoiceOver для девайсів Apple, TalkBack для девайсів Android, Narrator для Windows, та Orca для Linux)