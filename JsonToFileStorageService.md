# Описание

Конкретная реализация интерфейса [IStorageService](https://github.com/SanderSaveli/Universal-development-kit/wiki/IStorageService), которая сохраняет и загружает данные в виде JSON-файлов на локальной файловой системе.

* Автоматически создаёт папку для хранения файлов, если её ещё нет.
* Использует Newtonsoft.Json для сериализации и десериализации объектов.
* Работает с любыми объектами, поддерживающими сериализацию в JSON.

Имеет зависимость от [Newtonsoft.Json](https://docs.unity3d.com/Packages/com.unity.nuget.newtonsoft-json@2.0/manual/index.html)

---
# Пример использования
```cs
IStorageService storage = new JsonToFileStorageService();

// Сохранение данных
PlayerData playerData = new PlayerData { Score = 100, Name = "Player1" };
storage.Save("playerData.json", playerData, success => Debug.Log("Saved: " + success));

// Загрузка данных
storage.Load<PlayerData>("playerData.json", data => Debug.Log("Loaded score: " + data.Score));
```

Показывает сохранение и загрузку объекта PlayerData в JSON-файл с помощью JsonToFileStorageService. После сохранения вызывается callback с результатом, а при загрузке данные передаются в callback для дальнейшего использования

---
# Методы
### Save
`public void Save(string key, object data, Action<bool> callback = null)`

Сохраняет объект данных в JSON-файл по указанному ключу. Если папка для файла ещё не существует, создаёт её.
1. key string — имя файла или путь относительно persistentDataPath.
1. data object — объект для сохранения.
1. callback Action<bool> — необязательный колбэк, вызываемый после сохранения; true, если операция успешна.

### Load
`_public void Load<T>(string key, Action<T> callback)_`

Загружает JSON-файл по ключу и десериализует его с помощью Newtonsoft в объект типа T.

1. key string — имя файла или путь относительно persistentDataPath.
1. callback Action<T> — колбэк, получающий загруженный объект.