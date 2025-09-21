# Описание
Абстрактный класс для управления текстами приложения с поддержкой локализации.
Позволяет загружать тексты из файла или сервера, хранить их в таблице и получать строковые значения в зависимости от текущего языка.

---
# Пример использования
```cs
using Newtonsoft.Json;
using System;
using System.Collections.Generic;
using UnityEngine;

namespace SanderSaveli.UDK
{
    public class TestTextManager : TextsManager<LanguageType, TableTextStruct>
    {
        private IStorageService _storageService;

        private void Awake()
        {
            _storageService = new JsonToFileStorageService();
        }

        public override string GetCurrentLanguageValue(TableTextStruct texts)
        {
            switch (Language)
            {
                case LanguageType.EN:
                    return texts.EN;
                case LanguageType.RU:
                    return texts.RU;
                default:
                    throw new Exception($"There is no case for language type: {Language}");
            }
        }

        protected override void GetTextFromFile(Action<string> callback)
        {
            _storageService.Load(Path, callback);
        }

        protected override void GetTextFromServer(Action<string> callback)
        {
            StartCoroutine(APIServer.GET(URL, callback, HandleRespanceError));
        }

        protected override Dictionary<string, TableTextStruct> ParseResponce(string responce)
        {
            List<TableTextStruct> textStructs = JsonConvert.DeserializeObject<List<TableTextStruct>>(responce);

            Dictionary<string, TableTextStruct> pairs = new Dictionary<string, TableTextStruct>();

            foreach (TableTextStruct item in textStructs)
            {
                if (pairs.TryGetValue(item.KEY, out TableTextStruct str))
                {
                    Debug.LogError($"Multiple keys found {item.KEY}");
                }
                pairs.Add(item.KEY, item);
            }
            return pairs;
        }

        protected override void SaveToFile(string data)
        {
            _storageService.Save(Path, data, HandleSaveStatus);
        }

        private void HandleSaveStatus(bool isSuccsess)
        {
            if (!isSuccsess)
            {
                Debug.LogError("Error save in file");
            }
        }

        private void HandleRespanceError(string error)
        {
            Debug.LogError($"Error get text from server {error}");
        }
    }
}

```
TestTextManager — конкретная реализация абстрактного TextsManager, предназначенная для работы с локализованными текстами на языках EN и RU. Для работы класса были дополнительно созданы:
1. LanguageType - enum со всеми поддерживаемыми вариантами языка, в данном случае EN и RU.
2. TableTextStruct - serializable структура, представляющая все поля одной записи в таблице текстов, т.е. поля KEY, RU (вариант текста на русском) и EN (вариант текста на английском).

Класс предоставляет конкретную реализацию для следующих функций: 
1. GetCurrentLanguageValue - выбирает нужное поле из структуры TableTextStruct в зависимости от текущего языка.
2. GetTextFromFile - реализуется логика локального сохранения таблицы с текстами. 
3. GetTextFromServer - реализуется логика получения таблицы текстов с сервера. 
4. ParseResponce - реализуется логика десериализации таблицы текстов.
5. SaveToFile - реализуется логика локального сохранения таблицы текстов.

---
# Параметры

public
* Language `TLanguage` — текущий выбранный язык.
* OnLanguageChanged `Action` — событие, вызываемое при смене языка.

protected
* URL `string` — адрес сервера, откуда загружаются тексты.
* Path `string` — путь к локальному файлу с текстами.
* _isLocalInBuild `bool` — определяет, будут ли использоваться локальные тексты в билде.
* _tableTexts `Dictionary<string, TextTable>` — таблица текстов с ключами и их значениями для разных языков.

---
# Методы 

### ChangeLanguage
`public void ChangeLanguage(TLanguage locate)`

Меняет текущий язык приложения и вызывает событие OnLanguageChanged.

1. locate `TLanguage `— язык, который необходимо установить.

### GetText
`public string GetText(string key, Action<string> lazy)`

Возвращает текст по ключу. Если тексты ещё не загружены, запрос добавляется в отложенные и будет выполнен позже.

1. key `string` — ключ текста.
2. lazy `Action<string>` — колбэк, вызываемый после загрузки текста (если данные ещё не загружены).

### GetCurrentLanguageValue
`public abstract string GetCurrentLanguageValue(TextTable texts)`

Возвращает строковое значение из таблицы текстов в зависимости от текущего языка.
1. texts `TextTable `— структура одной текстовой записи из таблицы, откуда нужно вернуть значение, соответствующее текущему языку.

### LoadTexts
`protected void LoadTexts()`

Загружает тексты из файла или с сервера, в зависимости от параметра _isLocalInBuild.

### GetTextFromServer
`protected abstract void GetTextFromServer(Action<string> callback)`

Загружает тексты с сервера. Должен быть реализован в наследнике.
1. callback `Action<string>` — метод, который должен быть вызван после получения ответа. String - представление таблицы с текстами.

### GetTextFromFile
`protected abstract void GetTextFromFile(Action<string> callback)`

Загружает тексты из локального файла. Должен быть реализован в наследнике.
1. callback `Action<string>` — метод, который будет вызван после чтения файла. String - представление таблицы с текстами. 

### ParseResponce
`protected abstract Dictionary<string, TextTable> ParseResponce(string responce)`

Разбирает строку с данными и возвращает таблицу текстов. Должен быть реализован в наследнике.
1. responce `string `— данные с текстами ранее переданные в callback GetTextFromFile или GetTextFromServer.

### SaveToFile
`protected abstract void SaveToFile(string data)`

Сохраняет тексты в локальный файл. Должен быть реализован в наследнике.
1. data string — данные для сохранения.