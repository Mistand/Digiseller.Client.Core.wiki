# IProduct
Полное описание товара из системы Digiseller. Возвращается в [методе получения описания товара](https://github.com/Mistand/Digiseller.Client.Core/wiki/%D0%9E%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%B0#%D0%9E%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%B0-getfullproductinformation)

Имеет следующие свойства:
- `int` Id - идентификатор в системе Digiseller
- `string` Name - наименование товара
- `Url` - ссылка на предосмотр товара
- `Information` - описание товара
- `AdditionalInformation` - дополнительное описание товара
- `DateTime?` Release - дата добавления товара в систему Digiseller
- `int` AgencyFee - размер агентского вознаграждения (проценты)
- `bool?` InStock - товар в наличии
- `int?` CountInStock - количество товара в наличии. **Параметр доступен после обращения в службу технической поддержки Digiseller**
- [`IPriceList`](#ipricelist)
- `IEnumerable` [`IProductImage`](#iproductimage) Images - коллекция изображений товара
- `IEnumerable` [`IProductVideo`](#iproductvideo) Videos - коллекция видео товара
- [`ProductType`](https://github.com/Mistand/Digiseller.Client.Core/wiki/Enums#producttype) Type - тип товара
- [`IProductText`](#iproducttext) Text - если тип товара "Text" - здесь будет содержаться информация о содержимом
- [`IProductFile`](#iproductfile) File - если тип товара "File" - здесь будет содержаться информация о содержимом
- [`ICategory`](#icategory) Category - информация о категории. Путь от главной страницы до текущей
- `IEnumerable` [`IDiscount`](#idiscount) Discounts - информация о текущих скидках товара
- [`IStatistics`](#istatistics) Statistics - статистика товара
- [`IFullSeller`](#ifullseller) Seller - информация о продавце
***
# ICategory
Описание категории

Имеет следующие свойства:
- `int` Id - идентификатор категории в системе Digiseller
- `string` Name - наименование категории
- `int` GoodsCount - количество товаров в настоящей категории
- [`ICategory`](#icategory) ChildCategory - дочерняя категория
***
# IDiscount
Описание скидки

Имеет следующие свойства:
- `decimal` Summa - общая сумма покупок для получения настоящей скидки
- `int` Percent - размер скидки (проценты)
***
# IFullSeller
Описание продавца товара

Имеет следующие свойства:
- `int` Id - идентификатор продавца в системе Digiseller
- `string` Username - nickname продавца в системе Digiseller
***
# IPriceList
Прайс-лист товара

Имеет следующие свойства:
- decimal` Wmz - WebMoney WMZ (Dollars)
- decimal` Wmr - WebMoney WMR (Russian roubles)
- decimal` Wme - WebMoney WME (Euro)
- decimal` Wmu - WebMoney WMU (UAH)
- decimal` Wmx - WebMonet WMX (Bitcoin)
- decimal` Rcc - банковская карта (рубли)
- decimal` Zcc - банковская карта (доллары)
- decimal` Ecc - банковская карта (евро)
- decimal` Mts - мобильный телефон - МТС
- decimal` Bln - мобильный телефон - Beeline
- decimal` Mgf - мобильный телефон - Megafon
- decimal` Tl2 - мобильный телефон - Теле2
- decimal` Pcr - Yandex.Money
- decimal` Mrr - ?
- decimal` Qsr - QIWI Money
- decimal` Atm - ?
- decimal` Rub - стоимость оплаты через терминалы России
- decimal` Bnk - ?
***
# IProductFile
Описание файла товара

Имеет следующие свойства:
- `DateTime?` Date - дата добавления/обновления
- `int` Size - размер файла (байт)
- `string` Name - наименование файла
- `string` TrialUrl - ссылка на предварительный просмотр
***
# IProductText
Описание текста товара

Имеет следующие свойства:
- `DateTime?` Date - дата добавления/обновления
- `int` Size - количество символов информации
***
# IProductImage
Изображение товара

Имеет следующие свойства:
- [`IProductImageParameters`](#iproductimageparameters) Real - реальное изображение
- [`IProductImageParameters`](#iproductimageparameters) Preview - уменьшенное изображение (предосмотр)
***
# IProductImageParameters
Параметры изображения

Имеет следующие свойства:
- `int` Height - высота изображения (пикселей)
- `int` Width - ширина изображения (пикселей)
- `string` Url - адрес изображения (Url)
***
# IProductVideo
Описание видео товара

Имеет следующие свойства:
- [`VideoType`](https://github.com/Mistand/Digiseller.Client.Core/wiki/Enums#videotype) Type - тип видео
- `string` Id - идентификатор видео
- `string` UrlImagePreview - ссылка на изображение-предосмотр
***
# IStatistics
Статистика товара

Имеет следующие свойства:
- `int` Sales - количество продаж
- `int` Refunds - количество возвратов
- `int` GoodReviews - количество положительных отзывов
- `int` BadReviews - количество отрицательных отзывов

