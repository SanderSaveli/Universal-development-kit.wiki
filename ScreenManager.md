# Описание
Предоставляет возможность управлять состоянием [UIScreen](https://github.com/SanderSaveli/Universal-development-kit/wiki/UIScreen) из одного места.

Все UiScreen логически делятся на две группы: экраны (Screens) и попапы (Popups) в зависимости от желаемого сценария поведения.
 - Одновременно может быть активен один, при открытии нового экрана предыдущий сразу же закрывается.
 - Попап так же может быть активен только один за раз. Отличие от экрана заключается в том, что при попытки открытия нового попапа активный не закрывается, и новый не показывается автоматически. Новый экран ставится в лист ожидания, в закрытом состоянии, после того, как активный попап будет явно закрыт, если лист ожидания не пустой, показывается следующий попап с самым большим значением order. Если попытка открытия попапа происходит когда ни один другой попап не активен, он откроется сразу же. 

Каждому [UIScreen](https://github.com/SanderSaveli/Universal-development-kit/wiki/UIScreen) определяется свое значение перечисления(enum) типа (названия) экрана. Списки типов экранов и попапов создаются в ручную, в зависимости от нужд разработчика и передаются в Generic типы ScreenType и PopupType соответственно. Теперь, для открытия того или иного [UIScreen](https://github.com/SanderSaveli/Universal-development-kit/wiki/UIScreen) нужно будет передавать лишь его тип.

---
# Пример использования
```cs
public class MainMenuScreenManager : ScreenManager<MenuScreenType, MenuPopupType>
{
    private SignalBus _signalBus;

    [Inject]
    public void Construct(SignalBus signalBus)
    {
        _signalBus = signalBus;
    }

    private void OnEnable()
    {
        _signalBus.Subscribe<SignalInputOpenMenuScreen>(OnInputOpenWindow);
        _signalBus.Subscribe<SignalInputOpenMenuPopup>(OnInputOpenPopup);
        _signalBus.Subscribe<SignalInputClosePopup>(HandleClosePopup);
    }

    private void OnDisable()
    {
        _signalBus.Unsubscribe<SignalInputOpenMenuScreen>(OnInputOpenWindow);
        _signalBus.Unsubscribe<SignalInputOpenMenuPopup>(OnInputOpenPopup);
        _signalBus.TryUnsubscribe<SignalInputClosePopup>(HandleClosePopup);
    }

    private void OnInputOpenWindow(SignalInputOpenMenuScreen ctx)
    {
        OpenScreen(ctx.WindowType);
    }

    private void OnInputOpenPopup(SignalInputOpenMenuPopup ctx)
    {
        AddToPopupQueue(ctx.Popup);
    }

    private void HandleClosePopup(SignalInputClosePopup ctx)
    {
        ClosePopup();
    }
}
```
Выше приведен пример реализации экранного менеджера, основанный на SignalBus. В поля Screens и Popups в инспекторе были переданы [UIScreen](https://github.com/SanderSaveli/Universal-development-kit/wiki/UIScreen), относящиеся к соответствующим типам MenuScreenType и MenuPopupType. Для попапов был настроен параметр order, отвечающий за то, в каком порядке будут показываться экраны, находящиеся в листе ожидания, сортировка производится по убыванию. 

---
# Параметры
public
1. **Screens** `List<ScreenParams<ScreenType>>` - Список всех используемых экранов.
2. **Popups** `List<PopupParams<PopupType>>` - Список всех используемых попапов.

private
1. **_startScreen** `ScreenType` - Тип начального экрана. 
---
# Методы 

### OpenScreen
```cs
public void OpenScreen(ScreenType screenType)
```
Скрывает открытый [UIScreen](https://github.com/SanderSaveli/Universal-development-kit/wiki/UIScreen) и показывает новый, соответствующий типу screenType. Для обоих экранов проигрывается соответствующая анимация смены состояния.   
1. screenType `ScreenType ` - Тип экрана, который будет открыт.

### CloseOpenedWindow
```cs
public void CloseOpenedWindow()
```
Скрывает открытый экран с анимацией. 

### AddToPopupQueue
```cs
public async void AddToPopupQueue(PopupType popup)
```
Добавляет [UIScreen](https://github.com/SanderSaveli/Universal-development-kit/wiki/UIScreen) соответствующий типу popup в лист ожидания для открытия. Если лист ожидания пуст, экран будет показан сразу, с анимацией.  
 1. screenType `ScreenType ` - Тип попапа, который будет добавлен в очередь.

### ClosePopup
```cs
public async void ClosePopup()
```
Закрывает открытый попап с анимацией, если лист ожидания не пуст, откроет следующий, с самым большим значением order.  

 