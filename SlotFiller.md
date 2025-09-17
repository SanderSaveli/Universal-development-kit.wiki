# Описание
Класс служит для автоматического создания и заполнения однотипных UI-элементов (слотов) на основе списка данных. Элементы- слоты должны реализовывать интерфейс ISlot и содержать в себе логику отображения или другой обработки полученных данных.

---
# Пример использования
```cs
using System.Collections.Generic;
using UnityEngine;
using Zenject;
using SanderSaveli.UDK.UI;

// Данные, которыми будут заполняться слоты
public class ItemData
{
    public string Title;
    public int Value;
}

// Конкретный слот для ItemData
public class ItemSlot : MonoBehaviour, ISlot<ItemData>
{
    [SerializeField] private TMPro.TextMeshProUGUI _title;
    [SerializeField] private TMPro.TextMeshProUGUI _value;

    public void Fill(ItemData data)
    {
        _title.text = data.Title;
        _value.text = data.Value.ToString();
    }
}

// Класс, который заполняет контейнер слотами
public class ItemSlotFiller : SlotFiller<ItemSlot, ItemData>
{
    public override void SlotCreated(ItemSlot slot)
    {
        // Дополнительная логика при создании нового слота
        Debug.Log("Создан новый слот: " + slot.name);
    }
}

// Пример использования
public class Example : MonoBehaviour
{
    [SerializeField] private ItemSlotFiller _slotFiller;

    private void Start()
    {
        var items = new List<ItemData>()
        {
            new ItemData { Title = "Меч", Value = 10 },
            new ItemData { Title = "Щит", Value = 15 },
            new ItemData { Title = "Зелье", Value = 5 }
        };

        _slotFiller.FillItems(items);
    }
}

```
В примере создаётся список ItemData и передаётся в ItemSlotFiller. Для каждого элемента списка создаётся ItemSlot, в котором отображаются данные (название и значение). Метод SlotCreated можно переопределить, чтобы добавить дополнительную логику при создании новых слотов.

---
# Параметры
protected
1. СontentPatent `Transform` - родительский объект, внутри которого будут размещаться созданные слоты.
2. Сontent 'TSlot' - префаб слота, который используется в качестве шаблона для каждого элемента списка. Каждый слот заполняется данными из списка.

# Методы 
### FillItems
`cs
public virtual void FillItems(List<T> items)
`
Создаёт слоты для каждого элемента из списка и передаёт в них соответствующие данные.
1. items `List<T>` - список данных, которыми будут заполнены слоты.

### SlotCreated
`cs
public virtual void SlotCreated(TSlot slot)
`
Вызывается при создании каждого нового слота, может быть использован для расширения логики создания слота.