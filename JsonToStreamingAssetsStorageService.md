# Описание
JsonToStreamingAssetsStorageService — реализация интерфейса [IStorageService](https://github.com/SanderSaveli/Universal-development-kit/wiki/IStorageService), которая сохраняет и загружает данные в формате JSON в папку StreamingAssets.

Данные сначала сохраняются во временный файл в persistentDataPath, а затем копируются в StreamingAssets, что позволяет избежать проблем с одновременным доступом.

Предназначен для работы с данными, которые должны быть доступны в сборке проекта (например, предзагруженные конфигурации или текстовые ресурсы).

Имеет зависимость от [Newtonsoft.Json](https://docs.unity3d.com/Packages/com.unity.nuget.newtonsoft-json@2.0/manual/index.html)

---
# Пример использования
```cs
IStorageService storage = new JsonToStreamingAssetsStorageService();

// Сохранение данных
GameConfig config = new GameConfig { Volume = 0.8f, Difficulty = "Hard" };
storage.Save("gameConfig", config, success => Debug.Log("Saved: " + success));

// Загрузка данных
storage.Load<GameConfig>("gameConfig", data => {
    if (data != null)
        Debug.Log("Loaded difficulty: " + data.Difficulty);
    else
        Debug.Log("Data not found or failed to load");
});
```
Пример показывает, как сохранить объект GameConfig в StreamingAssets и загрузить его обратно. При сохранении данные сначала записываются во временный файл, затем копируются в StreamingAssets. При загрузке проверяется наличие файла, а при ошибках вызывается callback с null (или default(T)).

---
# Методы 
### Save
`public void Save(string key, object data, Action<bool> callback = null)`

Сохраняет объект данных в JSON-файл в StreamingAssets. Используется временный файл для безопасной записи, затем копирует его в StreamingAssets.

1. key string — имя файла для сохранения (без расширения).
2. data object — объект для сохранения.
3. callback Action<bool> — необязательный колбэк, вызываемый после завершения операции; true если сохранение прошло успешно, иначе false.

### Load
`public void Load<T>(string key, Action<T> callback)`

Загружает JSON-файл из StreamingAssets и десериализует его в объект типа T.

1. key string — имя файла для загрузки (без расширения).
2. callback Action<T> — колбэк, получающий загруженный объект. В случае ошибки или отсутствия файла вызывается с default(T).