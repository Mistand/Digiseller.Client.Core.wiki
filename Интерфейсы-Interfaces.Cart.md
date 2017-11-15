# ICartAdd
Реализация данного интерфейса возвращается в [методе добавление товара в корзину](https://github.com/Mistand/Digiseller.Client.Core/wiki/%D0%94%D0%BE%D0%B1%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%B0-%D0%B2-%D0%BA%D0%BE%D1%80%D0%B7%D0%B8%D0%BD%D1%83#%D0%94%D0%BE%D0%B1%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%B0-%D0%B2-%D0%BA%D0%BE%D1%80%D0%B7%D0%B8%D0%BD%D1%83-addtocart). Имеет следующие свойства:
- `int` ProductsCount - количество товаров в корзине
- `string` CartUid - идентификатор корзины
- [`Currency`](https://github.com/Mistand/Digiseller.Client.Core/wiki/Enums#currency) Currency - валюта корзины
- `IEnumerable` [`ICartProduct`](#icartproduct) Products - товары в корзине

***
# ICartUpdate
Реализация данного интерфейса возвращается в [методе получения списка товаров корзины + обновление числа единиц товара в корзине](https://github.com/Mistand/Digiseller.Client.Core/wiki/%D0%9F%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D1%81%D0%BF%D0%B8%D1%81%D0%BA%D0%B0-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%BE%D0%B2-%D0%BA%D0%BE%D1%80%D0%B7%D0%B8%D0%BD%D1%8B---%D0%BE%D0%B1%D0%BD%D0%BE%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D1%87%D0%B8%D1%81%D0%BB%D0%B0-%D0%B5%D0%B4%D0%B8%D0%BD%D0%B8%D1%86-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%B0-%D0%B2-%D0%BA%D0%BE%D1%80%D0%B7%D0%B8%D0%BD%D0%B5#%D0%9F%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D1%81%D0%BF%D0%B8%D1%81%D0%BA%D0%B0-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%BE%D0%B2-%D0%BA%D0%BE%D1%80%D0%B7%D0%B8%D0%BD%D1%8B--%D0%BE%D0%B1%D0%BD%D0%BE%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D1%87%D0%B8%D1%81%D0%BB%D0%B0-%D0%B5%D0%B4%D0%B8%D0%BD%D0%B8%D1%86-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%B0-%D0%B2-%D0%BA%D0%BE%D1%80%D0%B7%D0%B8%D0%BD%D0%B5-updatecart). Имеет следующие свойства:
- `decimal?` CartPrice - общая стоимость корзины
- [`Currency`](https://github.com/Mistand/Digiseller.Client.Core/wiki/Enums#currency) Currency - валюта корзины
- `IEnumerable` [`ICartProduct`](#icartproduct) Products - товары в корзине

***
# ICartProduct
Описание товара в корзине. Имеет следующие свойства:
- `int` Id - идентификатор товара
- `int` ItemId - идентификатор товара в корзине
- `string` Name - наименование товара
- `bool` Aviable - ?
- `decimal` Price - стоимость товара
- [`Currency`](https://github.com/Mistand/Digiseller.Client.Core/wiki/Enums#currency) Currency - валюта цены
- `int` CountItem - количество настоящего товара в корзине
- `int` CountLock - системный параметр. _Будет удалён в будущем_