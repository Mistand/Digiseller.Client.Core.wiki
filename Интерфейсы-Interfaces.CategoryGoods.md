# IProductRepository 
Реализация данного интерфейса возвращается в [методе получения товаров из категории](https://github.com/Mistand/Digiseller.Client.Core/wiki/%D0%A2%D0%BE%D0%B2%D0%B0%D1%80%D1%8B-%D0%B8%D0%B7-%D0%BA%D0%B0%D1%82%D0%B5%D0%B3%D0%BE%D1%80%D0%B8%D0%B8). Имеет следующие свойства:
- `IEnumerable` [`IProduct`](#iproduct) Goods - товары категории
- [`IPagination`](#ipagination) Pagination - пагинация
- [`ICategory`](#icategory) Category - категория
- `IEnumerable` [`ISubcategory`](#isubcategory) Subcategories - подкатегории
***
# IProduct
Описание товара из категории. Имеет следующие свойства:
- `int` Id - идентификатор товара в системе Digiseller
- `string` Name - наименование товара
- `string` Information - информация о товаре
- `decimal` Price - стоимость товара
- `decimal` BasePrice - базовая стоимость товара
- `string` BaseCurrency - базовая валюта товара
- `int` PartnerComission - партнёрская комиссия (проценты)
- [`ProductCollectionType`](https://github.com/Mistand/Digiseller.Client.Core/wiki/Enums#productcollectiontype) Collection - тип содержимого товара
- `bool` InStock - товар в наличии
- `int` CountInStock - количество товара в наличии. Обратите внимание, что данное свойство будет заполняться только при согласовании с технической поддержкой Digiseller
***
# ISubcategory
Описание подкатегории

Имеет следующие свойства:
- `int` Id - идентификатор категории в системе Digiseller
- `string` Name - наименование категории
- `int` GoodsCount - количество товаров в настоящей категории
***
# ICategory
Описание категории

Имеет следующие свойства:
- `int` Id - идентификатор категории в системе Digiseller
- `string` Name - наименование категории
- `int` GoodsCount - количество товаров в настоящей категории
- [`ICategory`](#icategory) ChildCategory - дочерняя категория
***
# IPagination
Пагинация, навигация, постраничный вывод

Имеет следующие свойства:
- `int` PageNumber - номер страницы
- `int` RowsCount - количество выводимых товаров на странице
- `int` PagesCount - общее количество страниц