# Digiseller .NET Core Client

Digiseller .NET Core Client - объектная библиотека для удобной работы с Digiseller API для создания собственных интернет-магазинов, разработанная для .NET Core.

Клиент инициализируется путём создания объекта класса `DigisellerClient`, который имеет два **обязательных** параметра:
- sellerId - идентификатор продавца в системе Digiseller
- uid - уникальный ключ продавца/партнёра.

При реализации работы с системой Digiseller, советуем использовать клиент в единственном экземпляре (singleton).

Пример инициализации клиента:
```csharp
var sellerId = 123456;
var uId = "uidhere";

var client = new DigisellerClient(sellerId, uId);
...
```

**Просьба обратить внимание, что методы, инициализирующие вызовы методов `DigisellerClient`, должны быть асинхронными. Если этого не сделать, то `HttpClient` может "упасть" и не выдать никакого исключения. Данная проблема действительна на .NET Core 1.2 и более ранних версиях**

### Методы:
- [Список категорий](https://github.com/Mistand/Digiseller.Client.Core/wiki/%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%BA%D0%B0%D1%82%D0%B5%D0%B3%D0%BE%D1%80%D0%B8%D0%B9)
- [Товары из категории](https://github.com/Mistand/Digiseller.Client.Core/wiki/%D0%A2%D0%BE%D0%B2%D0%B0%D1%80%D1%8B-%D0%B8%D0%B7-%D0%BA%D0%B0%D1%82%D0%B5%D0%B3%D0%BE%D1%80%D0%B8%D0%B8)
- [Описание товара](https://github.com/Mistand/Digiseller.Client.Core/wiki/%D0%9E%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%B0)
- [Отзывы о товаре](https://github.com/Mistand/Digiseller.Client.Core/wiki/%D0%9E%D1%82%D0%B7%D1%8B%D0%B2%D1%8B-%D0%BE-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%B5)
- [Товары продавца](https://github.com/Mistand/Digiseller.Client.Core/wiki/%D0%A2%D0%BE%D0%B2%D0%B0%D1%80%D1%8B-%D0%BF%D1%80%D0%BE%D0%B4%D0%B0%D0%B2%D1%86%D0%B0)
- [Скидка по товару](https://github.com/Mistand/Digiseller.Client.Core/wiki/%D0%A1%D0%BA%D0%B8%D0%B4%D0%BA%D0%B0-%D0%BF%D0%BE-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D1%83)
- [Поиск по товарам](https://github.com/Mistand/Digiseller.Client.Core/wiki/%D0%9F%D0%BE%D0%B8%D1%81%D0%BA-%D0%BF%D0%BE-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%B0%D0%BC)
- [Список последних продаж](https://github.com/Mistand/Digiseller.Client.Core/wiki/%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%BF%D0%BE%D1%81%D0%BB%D0%B5%D0%B4%D0%BD%D0%B8%D1%85-%D0%BF%D1%80%D0%BE%D0%B4%D0%B0%D0%B6)
- [Добавление товара в корзину](https://github.com/Mistand/Digiseller.Client.Core/wiki/%D0%94%D0%BE%D0%B1%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%B0-%D0%B2-%D0%BA%D0%BE%D1%80%D0%B7%D0%B8%D0%BD%D1%83)
- [Получение списка товаров корзины + обновление числа единиц товара в корзине](https://github.com/Mistand/Digiseller.Client.Core/wiki/%D0%9F%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D1%81%D0%BF%D0%B8%D1%81%D0%BA%D0%B0-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%BE%D0%B2-%D0%BA%D0%BE%D1%80%D0%B7%D0%B8%D0%BD%D1%8B---%D0%BE%D0%B1%D0%BD%D0%BE%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D1%87%D0%B8%D1%81%D0%BB%D0%B0-%D0%B5%D0%B4%D0%B8%D0%BD%D0%B8%D1%86-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%B0-%D0%B2-%D0%BA%D0%BE%D1%80%D0%B7%D0%B8%D0%BD%D0%B5)