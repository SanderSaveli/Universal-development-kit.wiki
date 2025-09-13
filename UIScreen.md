# Описание
Используется для построения экранов пользовательского интерфейса, которые могут анимировано появляться и скрываться. С помощью реализаций абстрактного класса [ShowHideAnimation](https://github.com/SanderSaveli/Universal-development-kit/blob/main/Runtime/Scripts/UIKit/Screens/ShowHideAnimation.cs) возможно задавать анимацию изменения статуса экрана.

---
# Пример использования
```cs
public class UiScreenDemo : MonoBehaviour
{
    [SerializeField] private UiScreen tab1;
    [SerializeField] private UiScreen tab2;

    [SerializeField] private Button btnTab1;
    [SerializeField] private Button btnTab2;
    [SerializeField] private Button btnStartGame;

    private UiScreen current;

    private void Start()
    {
        btnTab1.onClick.AddListener(() => Switch(tab1));
        btnTab2.onClick.AddListener(() => Switch(tab2, () => Debug.Log("Вкладка 2 открыта")));
        btnStartGame.onClick.AddListener(HideAll);
        Switch(tab1);
    }

    private void Switch(UiScreen target, System.Action callback = null)
    {
        if (current == target) return;
        current?.Hide();
        current = target;
        current.Show(callback);
    }

    private void HideAll()
    {
        tab1.HideImmediately();
        tab2.HideImmediately();
        Debug.Log("Игра началась");
    }
}
```
В примере демонстрируется работа с двумя экземплярами UiScreen.
При нажатии на кнопки выполняется переключение между вкладками: текущая скрывается с анимацией (Hide), целевая показывается с анимацией (Show). Для второй вкладки используется callback, который логирует сообщение после завершения анимации открытия. Кнопка «Начать игру» вызывает метод HideImmediately для обеих вкладок, мгновенно скрывая интерфейс.

---
# Параметры
public 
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
