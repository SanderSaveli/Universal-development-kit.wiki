# Описание
Используется для построения экранов пользовательского интерфейса, которые могут анимировано появляться и скрываться. С помощью реализаций абстрактного класса [ShowHideAnimation](https://github.com/SanderSaveli/Universal-development-kit/blob/main/Runtime/Scripts/UIKit/Screens/ShowHideAnimation.cs) возможно задавать анимацию изменения статуса экрана.

---
# Поля

1. **ShowTime** `float` - Время анимации показа/скрытия экрана.
2. **DelayTime** `float` - Задержка перед началом анимации.
3. **IsDisableWhileHidden** `bool` - Отключать ли gameObject на котором находится компонент после скрытия экрана.  
4. **Background** `UiScreen` - Фоновый экран, который будет показываться/скрываться синхронно.
5. **UiScreenAnimator** `ShowHideAnimation` - Компонент, реализующий анимацию появления/скрытия.

---

# Методы

### Show
```cs
public virtual void Show(Action callback= null)
```

Отображает экран и задний фон с анимацией появления.  

1. callback `Action` - Функция, которая будет вызвана после завершения анимации открытия. Необязательный параметр. 

### ShowImmediately
```cs
public virtual void ShowImmediately()
```
Отображает экран и задний фон без анимации появления.  

### Hide
```cs
public virtual void Hide(Action callback= null)
```

Скрывает экран и задний фон с анимацией скрытия.
 
1. callback `Action` - Функция, которая будет вызвана после завершения анимации открытия. Необязательный параметр. 

### HideImmediately
```cs
public virtual void HideImmediately()
```
Скрывает экран и задний фон без анимации скрытия.  
