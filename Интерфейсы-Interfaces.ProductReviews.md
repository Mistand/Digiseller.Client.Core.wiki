# IProductReviews
Отзывы о товаре. Реализация настоящего интерфейса возвращается в [методе получения отзывов о товаре](https://github.com/Mistand/Digiseller.Client.Core/wiki/%D0%9E%D1%82%D0%B7%D1%8B%D0%B2%D1%8B-%D0%BE-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%B5#%D0%9E%D1%82%D0%B7%D1%8B%D0%B2%D1%8B-%D0%BE-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%B5-getproductreviews). Имеет следующие свойства:
- `IEnumerable` [`IReview`](#ireview) Reviews - отзывы о товаре
- [`IPagination`](#ipagination) Pagination - пагинация

***
# IReview
Отзыв о товаре. Имеет следующие свойства:
- [`ReviewType?`](https://github.com/Mistand/Digiseller.Client.Core/wiki/Enums#reviewtype) Type - тип отзыва (Good или Bad)
- `DateTime?` Date - дата и время отзыва
- `string` Information - содержание отзыва
- `string` Comment - комментарий продавца на настоящий отзыв
***
# IPagination
Пагинация, навигация, постраничный вывод

Имеет следующие свойства:
- `int` PageNumber - номер страницы
- `int` RowsCount - количество выводимых товаров на странице
- `int` PagesCount - общее количество страниц