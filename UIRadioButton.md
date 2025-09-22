# Описание
Это конкретная реализация радио-кнопки [RadioButton](https://github.com/SanderSaveli/Universal-development-kit/wiki/RadioButton). Кнопка использует Button, Image и компонент текста для отображения состояния. При выборе или снятии выбора изменяются цвета изображения и текста, причём изменение цвета изображения происходит с анимацией. Событие OnSelectInput вызывается при клике по кнопке, уведомляя родительскую группу о выборе.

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

public class ColorRadioButton : UIRadioButton<SectionType>
{    }

```
Пример показывает, создание конкретную радио-кнопку ColorRadioButton, которая при выборе будет плавно менять цвет фона и текста (настраивается в инспекторе). 

---
# Параметры
public
1. Value `T` — значение, связанное с кнопкой.
2. OnSelectInput `Action<RadioButton<T>>` — событие выбора кнопки.
3. ImageColor `ImageColorByType` — компонент для управления цветом изображения с анимацией.
4. Text `CustomText` — компонент текста кнопки.
5. Button `Button` — кнопка для обработки клика.
6. SelectedImageColor `Custom_ColorStyle` — цвет изображения при выборе.
7. DeselectedImageColor `Custom_ColorStyle` — цвет изображения при снятии выбора.
8. SelectedTextColor `Custom_ColorStyle` — цвет текста при выборе.
9. DeselectedTexxtColor `Custom_ColorStyle` — цвет текста при снятии выбора.
---
# Методы 
### Select
`public override void Select()`

Вызывается при выборе кнопки. Меняет цвет изображения с анимацией и цвет текста на выделенный.

### Deselect
`public override void Deselect()`

Вызывается при снятии выбора кнопки. Меняет цвет изображения с анимацией и цвет текста на невыделенный.

### InputSelect
`private void InputSelect()`

Вызывается при клике по кнопке и инициирует событие OnSelectInput, уведомляя родительскую группу о выборе.