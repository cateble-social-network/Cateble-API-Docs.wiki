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

## wall.getCategoryList [Категории для публикации поста]
Запрос: `https://api.cateble.orangestudio.ml/method/wall.getCategoryList.php`
Get параметры: Нету

## wall.get [Много информации о постах на вашей странице (Вроде)]
Запрос: `https://api.cateble.orangestudio.ml/method/wall.get.php`
Get параметры:
access_token - Токен пользователя

## wall.getComments [Получение комментариев с абсолютно любого поста]
Запрос: `https://api.cateble.orangestudio.ml/method/wall.getComments.php`
Get параметры:
access_token - Токен пользователя,
wall_id - ид поста

## wall.getById [Информация о абсолютно любом посте]
Запрос: `https://api.cateble.orangestudio.ml/method/wall.getById.php`
Get параметры:
access_token - Токен пользователя,
wall_id - ид поста

# Users [Пользователь]
## users.online [Устанавливает статус: Онлайн]
Запрос: `https://api.cateble.orangestudio.ml/method/users.online.php`
GET параметры:
access_token - Токен пользователя
