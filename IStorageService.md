# Описание
Интерфейс для реализации сервисов сохранения и загрузки данных.
Позволяет абстрагироваться от конкретного способа хранения и предоставляет единый способ работать с сохранением и чтением данных через ключи.

Имеет несколько реализаций: 
* [JsonToStreamingAssetsStorageService](https://github.com/SanderSaveli/Universal-development-kit/wiki/JsonToStreamingAssetsStorageService) - сохраняет и загружает данные в формате JSON в папку StreamingAssets. Предназначен для работы с данными, которые должны быть доступны в сборке проекта (например, предзагруженные конфигурации или текстовые ресурсы).
* [JsonToFileStorageService](https://github.com/SanderSaveli/Universal-development-kit/wiki/JsonToFileStorageService) - охраняет и загружает данные в виде JSON-файлов на локальной файловой системе.

---
# Пример использования
```cs
using Newtonsoft.Json;
using System;
using System.IO;
using UnityEngine;

namespace SanderSaveli.UDK
{
    public class JsonToFileStorageService : IStorageService
    {
        public void Save(string key, object data, Action<bool> callback = null)
        {
            string path = BuildPath(key);
            string directory = Path.GetDirectoryName(path);
            if (!Directory.Exists(directory))
                Directory.CreateDirectory(directory);

            string jsonFile = JsonConvert.SerializeObject(data);

            using (var fileStream = new StreamWriter(path))
            {
                fileStream.Write(jsonFile);
            }
            callback?.Invoke(true);
        }

        public void Load<T>(string key, Action<T> callback)
        {
            string path = BuildPath(key);

            using (var fileStream = new StreamReader(path))
            {
                string jsonFile = fileStream.ReadToEnd();
                T data = JsonConvert.DeserializeObject<T>(jsonFile);

                callback.Invoke(data);
            }
        }

        private string BuildPath(string key) =>
             Path.Combine(Application.persistentDataPath, key);
    }
}

```

JsonToFileStorageService — конкретная реализация интерфейса IStorageService, которая сохраняет и загружает данные в виде JSON-файлов на локальной файловой системе.

---

# Методы 
### Save
`public void Save(string key, object data, Action<bool> callback = null)`

Сохраняет объект данных по указанному ключу.
1. key `string` — ключ для сохранения данных.
2. data `object` — объект данных для сохранения.
3. callback `Action<bool>` — необязательный колбэк, вызываемый после завершения операции; передаёт true, если сохранение прошло успешно, и false в случае ошибки.

### Load
`public void Load<T>(string key, Action<T> callback)`

Загружает объект данных по ключу и возвращает его через колбэк.
1. key string — ключ для загрузки данных.
2. callback Action<T> — колбэк, который получает загруженный объект типа T.