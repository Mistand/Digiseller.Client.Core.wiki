# ISale
Реализация данного интерфейса возвращается в [методе получения списка последних продаж](https://github.com/Mistand/Digiseller.Client.Core/wiki/%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%BF%D0%BE%D1%81%D0%BB%D0%B5%D0%B4%D0%BD%D0%B8%D1%85-%D0%BF%D1%80%D0%BE%D0%B4%D0%B0%D0%B6#%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%BF%D0%BE%D1%81%D0%BB%D0%B5%D0%B4%D0%BD%D0%B8%D1%85-%D0%BF%D1%80%D0%BE%D0%B4%D0%B0%D0%B6-gettwentylastsales). Имеет следующие свойства:
- `DateTime?` Date - дата и время продажи
- [`IProduct`](#iproduct) Product - описание проданного товара

# IProduct
Описание проданного товара

Имеет следующие свойства:
- `int` Id - идентификатор товара в системе Digiseller
- `string` Name - наименование товара
- [`IPriceList`](#ipricelist) Prices - прайс-лист товара

# IPriceList
Описание цен товара

Имеет следующие свойства:
- `decimal` RUR - цена в российских рублях
- `decimal` USD - цена в долларах США
- `decimal` EUR - цена в евро
- `decimal` UAH - цена в украинских гривнах