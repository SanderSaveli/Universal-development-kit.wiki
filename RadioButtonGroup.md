# Описание
Это базовый класс для управления группой [RadioButton](https://github.com/SanderSaveli/Universal-development-kit/wiki/RadioButton). Он гарантирует, что в группе всегда будет выбран один и только элемент. Компонент хранит коллекцию радио-кнопок, управляет их состоянием (Select/Deselect) и позволяет отслеживать изменения выбранного значения через событие OnValueChanged.

---
# Пример использования
```cs
using System;
using UnityEngine;
using SanderSaveli.UDK.UI;

public enum SectionType
{
    Section1,
    Section2,
    Section3
}

// Реализация радио-кнопки для выбора раздела
public class SectionRadioButton : RadioButton<SectionType>
{
    [SerializeField] private GameObject highlight;

    public override void Select()
    {
        highlight.SetActive(true);
    }

    public override void Deselect()
    {
        highlight.SetActive(false);
    }
}

// Группа радио-кнопок
public class SectionSelector : RadioButtonGroup<SectionType>
{
    private void Start()
    {
        // Подписываемся на событие
        OnValueChanged += section =>
        {
            Debug.Log($"Выбран раздел: {section}");
        };
    }
}

```
В примере происходит условное переключение между разделами при нажатии радиокнопок. SectionType - enum со всеми возможными значениями радио кнопок. В инспекторе были созданы три RadioButton и каждой в поле Value было передано соответствующее значение  SectionType. Все радио кнопки были занесены в List _radioButtons.
  
---
# Параметры

public
1. Value `T` — текущее выбранное значение радио-группы. Если пользователь ничего не выбрал, возвращает значение элемента, заданного как стартовый.
2. OnValueChanged `Action<T>` — событие, вызываемое при изменении выбранного значения.

private
1. _startSelectedElement `int` — индекс радио-кнопки, которая будет выбрана по умолчанию.
2. _radioButtons `List<RadioButton<T>>` — список радио-кнопок, входящих в группу.

---
# Методы 
### SetSelect
`public void SetSelect(T type)`

Устанавливает выбранной радио-кнопку, значение которой совпадает с переданным параметром.
1. type `T` — значение радио-кнопки, которую нужно выбрать.

### OnSelectInput
`protected void OnSelectInput(RadioButton<T> radioButton)`

Обрабатывает выбор новой кнопки. Снимает выделение с предыдущей, активирует новую и вызывает событие OnValueChanged.
1. radioButton RadioButton<T> — выбранная кнопка.