# Описание
UI-компонент, реализующий переключатель «вкл/выкл» в виде кружка перемещающегося с левого на правое положение и обратно. Компонент позволяет задать начальное состояние (IsOnAtStart), изменить визуальные параметры, такие как цвет в активном и неактивном состоянии, тип и скорость анимации, а также смещение движущейся части переключателя.

---
# Пример использования
```cs
using UnityEngine;

public class ToggleAudioSourceExample : MonoBehaviour
{
    [SerializeField] private UIToggleSwitch toggle;
    [SerializeField] private AudioSource targetAudioSource;

    private void Start()
    {
        // Устанавливаем начальное состояние "вкл"
        toggle.SetValueImmediately(true);
        targetAudioSource.mute = false;

        // Подписываемся на событие переключателя
        toggle.OnToggle += HandleToggle;
    }

    private void HandleToggle(bool isOn)
    {
        // Включаем/выключаем звук у конкретного источника
        targetAudioSource.mute = !isOn;
        Debug.Log("AudioSource звук " + (isOn ? "включен" : "выключен"));
    }

    private void OnDestroy()
    {
        // Отписываемся от события
        toggle.OnToggle -= HandleToggle;
    }
}
```
При запуске сцены переключатель сразу устанавливается в активное состояние (true), а AudioSource играет со звуком.
Клик по переключателю включает или выключает звук, управляя свойством mute конкретного AudioSource.

---
# Параметры
public

1. OnToggle `Action<bool>` — событие, вызываемое при смене состояния.
2. Value `bool` — текущее состояние переключателя.
3. Handler `RectTransform` — элемент, который визуально перемещается при переключении.
4. IsOnAtStart `bool` — начальное состояние переключателя при старте сцены.
5. AnimateTime `float` — длительность анимации переключения.
6. AnimateType `Ease` — тип анимации из библиотеки DOTween.
7. ColorOn `Color` — цвет задней панели переключателя в состоянии "Вкл".
8. ColorOff `Color` — цвет задней панели переключателя в состоянии "Выкл".
9. AncorMinX `float` — расстояние от края до Handler во включенном состоянии.
10. AncorMaxX `float` — расстояние от края до Handler в включённом состоянии.

---
# Методы 
### SetValue
`public void SetValue(bool isOn)`

Меняет состояние переключателя и воспроизводит анимацию.
1. isOn `bool` — новое состояние переключателя.

### SetValueImmediately
`public void SetValueImmediately(bool isOn)`

Меняет состояние переключателя без анимации. Используется для установки начального состояния.
1. isOn `bool` — новое состояние переключателя.