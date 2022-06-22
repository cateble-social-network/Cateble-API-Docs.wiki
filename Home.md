# Информация
## Запросы идут по адрессу:
`api.cateble.orangestudio.ml/method/`
## access_token
Без токена "access_token" вы не сможете работать с апи.
# Wall [Посты]
## wall.like [Лайкает пост]
Запрос: `https://api.cateble.orangestudio.ml/method/wall.like.php`
GET параметры:
access_token - Токен пользователя,
wall_id - ид поста

## wall.create [Создает пост]
Запрос: `https://api.cateble.orangestudio.ml/method/wall.create.php`
POST параметры:
access_token - Токен пользователя,
post - текст записи,
category - категория поста,
photo-прикрепляемая фотография к посту

## wall.delete [Удаляет пост]
Запрос: `https://api.cateble.orangestudio.ml/method/wall.delete.php`
GET параметры:
access_token - Токен пользователя,
wall_id - ид поста

# Users [Пользователь]
## users.online [Устанавливает статус: Онлайн]
Запрос: `https://api.cateble.orangestudio.ml/method/users.online.php`
GET параметры:
access_token - Токен пользователя
