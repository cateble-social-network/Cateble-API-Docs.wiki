# Информация
## БЕТА
Не все апи могут работать правильно, я только их описал. Все вопросы к разработчикам данной соц. сети.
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
access_token - Токен пользователя,
user_id - ид пользователя ( Опционально, если не поставит соберёт со всей сетки)) ),
count - количество записей которые требуется отобразить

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

## wall.editComment [Редактирование комментария под постом] НЕ ДОСТУПНО В СВЯЗИ С ТЕМ ЧТО НЕЛЬЗЯ УЗНАТЬ ИД КОММЕНТАРИЯ
Запрос: `https://api.cateble.orangestudio.ml/method/wall.editComment.php`
POST параметры:
access_token - Токен пользователя,
comment_id - ид комментария,
message - текст

## wall.deleteComment [Удаление комментария под постом ] НЕ ДОСТУПНО В СВЯЗИ С ТЕМ ЧТО НЕЛЬЗЯ УЗНАТЬ ИД КОММЕНТАРИЯ
Запрос: `https://api.cateble.orangestudio.ml/method/wall.deleteComment.php`
GET параметры:
access_token - Токен пользователя,
comment_id - ид комментария

## wall.createComment [Создание комментария]
Запрос: `https://api.cateble.orangestudio.ml/method/wall.createComment.php`
GET параметры:
access_token - Токен пользователя,
message - сообщение,
wall_id - ид поста

# Users [Пользователь]
## users.online [Устанавливает статус: Онлайн]
Запрос: `https://api.cateble.orangestudio.ml/method/users.online.php`
GET параметры:
access_token - Токен пользователя

## users.offline [Устанавливает статус: оффлайн]
Запрос: `https://api.cateble.orangestudio.ml/method/users.offline.php`
GET параметры:
access_token - Токен пользователя

## users.setInfo [Поставить данные профиля]
Запрос: `https://api.cateble.orangestudio.ml/method/users.setInfo.php`
GET параметры:
access_token - Токен пользователя,
first_name,
last_name,
interest,
city,
age,
bdate,
status,
photo

## users.search [Поиск среди пользователей]
Запрос: `https://api.cateble.orangestudio.ml/method/users.search.php`
GET параметры:
access_token - Токен пользователя,
q - что ищем,
count - количество записей которые требуется отобразить