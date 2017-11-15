# ISellerProducts
Реализация данного интерфейса возвращается в [методе получения товаров продавца](https://github.com/Mistand/Digiseller.Client.Core/wiki/%D0%A2%D0%BE%D0%B2%D0%B0%D1%80%D1%8B-%D0%BF%D1%80%D0%BE%D0%B4%D0%B0%D0%B2%D1%86%D0%B0). Имеет следующие свойства:
- `int` SellerId - идентификатор продавца в системе Digiseller
- `string` SellerName - Nickname продавца в системе Digiseller
- `int` CountOfGoods - количество товаров в системе Digiseller
- `IEnumerable` [`IProduct`](#iproduct) Products - коллекция товаров продавца
- `int` PageNumber - номер страницы
- `int` RowsCount - количество выводимых товаров на странице
- `int` PagesCount - общее количество страниц
- [`OrderColumn?`](https://github.com/Mistand/Digiseller.Client.Core/wiki/Enums#ordercolumn) Column - сортировка по столбцу
- [`OrderDir?`](https://github.com/Mistand/Digiseller.Client.Core/wiki/Enums#orderdir) OrderDir - тип сортировки
***
# IProduct
Описание товара

Имеет следующие свойства:
- `int` Id - идентификатор товара в системе Digiseller
- `string` Name - наименование товара
- `string` Information - информация о товаре
- `string` AdditionalInformation - дополнительная информация о товаре
- `decimal` Price - стоимость товара
- [`Currency?`](https://github.com/Mistand/Digiseller.Client.Core/wiki/Enums#currency) Currency - валюта стоимости товара
- `int` SellCount - количество продаж
- `int` ReturnCount - количество возвратов
- `int` GoodResponsesCount - количество положительных отзывов
- `int` BadResponsesCount - количество отрицательных отзывов