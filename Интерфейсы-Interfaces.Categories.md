# ICatalogCategory

Реализация данного интерфейса возвращается в методе [получения списка категорий](https://github.com/Mistand/Digiseller.Client.Core/wiki/%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%BA%D0%B0%D1%82%D0%B5%D0%B3%D0%BE%D1%80%D0%B8%D0%B9). 
Имеет следующие свойства:
- `int` Id  - идентификатор категории в системе Digiseller
- `string` Name - наименование категории в системе Digiseller
- `IEnumerable` ChildCategories - список дочерних категорий. Объекты реализуют интерфейс [`Interfaces.Categories.ICatalogCategory`](#%D0%9E%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5)