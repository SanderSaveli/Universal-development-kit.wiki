# Описание
Это абстрактный класс для реализации отдельной радио-кнопки, которая хранит значение типа TValue и уведомляет [RadioButtonGroup](https://github.com/SanderSaveli/Universal-development-kit/wiki/RadioButtonGroup) о выборе. Позволяет задать собственное поведение при выборе и снятии выделения через методы Select() и Deselect().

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

public class ColorRadioButton : RadioButton<SectionType>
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

public class ColorSelector : MonoBehaviour
{
    [SerializeField] private ColorRadioButton redButton;

    private void Start()
    {
        redButton.OnSelectInput += button =>
        {
            Debug.Log("Выбран цвет: " + button.Value);
        };
    }
}
```
Пример показывает, создание конкретную радио-кнопку ColorRadioButton, которая при выборе включает подсветку. Подписка на OnSelectInput позволяет реагировать на выбор пользователя и выводить значение кнопки в консоль. Но для обработки событий выбора кнопки рекомендовано использовать OnValueChanged у [RadioButtonGroup](https://github.com/SanderSaveli/Universal-development-kit/wiki/RadioButtonGroup).

---
# Параметры
public

1. Value `TValue` — значение, связанное с кнопкой.
2. OnSelectInput `Action<RadioButton<TValue>>` — событие, вызываемое при выборе кнопки.
---
# Методы 
### Select
`public abstract void Select()`

Определяет поведение кнопки при выборе. Реализуется в наследниках.

### Deselect
`public abstract void Deselect()`

Определяет поведение кнопки при снятии выбора. Реализуется в наследниках.