# Описание
Это универсальный пул объектов, позволяющий эффективно управлять созданием и повторным использованием экземпляров префаба.
Он уменьшает затраты на частые вызовы Instantiate и Destroy, предоставляя готовые объекты из очереди и возвращая их обратно в пул при деактивации.

Пул можно настроить заранее, указав стартовый размер и шаг расширения, а также выбрать, наполнять ли его при инициализации или создавать объекты по мере необходимости. Каждый объект должен реализовывать интерфейс IPoolableObject<T>, чтобы корректно уведомлять пул о возврате.

---
# Пример использования
```cs
public class Bullet : MonoBehaviour, IPoolableObject<Bullet>
{
    public event Action<Bullet> OnBackToPool;

    public void OnActive()
    {
        // Логика при активации пули
    }

    private void Update()
    {
        // Пример возврата в пул после выхода за границы
        if (transform.position.magnitude > 50f)
            OnBackToPool?.Invoke(this);
    }
}

public class Gun : MonoBehaviour
{
    [SerializeField] private Bullet bulletPrefab;
    private ObjectPool<Bullet> bulletPool;

    private void Start()
    {
        bulletPool = new ObjectPool<Bullet>(bulletPrefab, transform, true, 20, 10);
    }

    private void Update()
    {
        if (Input.GetKeyDown(KeyCode.Space))
        {
            Bullet bullet = bulletPool.Get();
            bullet.transform.position = transform.position;
            bullet.transform.forward = transform.forward;
        }
    }
}
```
Gun использует пул для управления пулями. При выстреле объект извлекается из пула и активируется. Когда пуля выходит за пределы сцены, она возвращается обратно в пул через событие OnBackToPool.

---
# Параметры
public
1. PoolSize `int` — текущий размер пула.
2. PoolIncreaseStep `int` — шаг увеличения пула при нехватке объектов.

protected
1. _pool `Queue<T>` — очередь доступных объектов.
2. _allPoolObjects `HashSet<T>` — множество всех созданных объектов, включая те, что сейчас неактивны.
3. _objectPrefab `T` — префаб объекта, из которого создаётся пул.
4. _currentPoolSize `int` — фактическое количество созданных объектов.
5. _poolParent `Transform` — родительский объект для иерархии пула.

---
# Методы 
### Get
`public T Get()`

Возвращает объект из пула. Если пул пуст, автоматически расширяется. Активирует объект и вызывает метод OnActive.

### Dispose
`public void Dispose(bool destroyObjects = true)`

Очищает пул. При необходимости уничтожает все созданные объекты и отписывает их от событий.
destroyObjects bool — если true, объекты будут уничтожены через Object.Destroy.