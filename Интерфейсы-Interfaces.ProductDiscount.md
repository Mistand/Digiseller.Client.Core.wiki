# IProductDiscount
Описание скидки по товару. Реализация данного интерфейса возвращается в [методе получения cкидки по товару](https://github.com/Mistand/Digiseller.Client.Core/wiki/%D0%A1%D0%BA%D0%B8%D0%B4%D0%BA%D0%B0-%D0%BF%D0%BE-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D1%83#%D0%A1%D0%BA%D0%B8%D0%B4%D0%BA%D0%B0-%D0%BF%D0%BE-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D1%83-getproductdiscountbyemail).

Имеет следующие свойства:
- `decimal` ProductPrice - стоимость товара в текущей валюте
- [`Currency`](https://github.com/Mistand/Digiseller.Client.Core/wiki/Enums#currency) Currency - валюта, в которой отображается стоимость
- `int` DiscountPercent - скидка по текущему товару (проценты)
- `decimal` Total - общая стоимость покупок, при которой доступна текущая скидка
- [`Currency`](https://github.com/Mistand/Digiseller.Client.Core/wiki/Enums#currency) TotalCurrency - валюта скидки. **Всегда USD 
 (документация Digiseller)**