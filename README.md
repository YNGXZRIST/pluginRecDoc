# Документация функции extractDataFromRecommendation

## Описание

Функция `extractDataFromRecommendation` предназначена для извлечения данных из источника рекомендаций на основе переданных инструкций. Поддерживает гибкую настройку извлечения, фильтрацию и сортировку данных.

## Синтаксис

```javascript
extractDataFromRecommendation(instruction, sourceData)
```

## Параметры

### instruction (Object)
Объект с инструкциями для извлечения данных:

| Свойство | Тип | Обязательный | Описание |
|----------|-----|--------------|----------|
| `extraction_type` | string | Да | Тип извлечения. При значении `'clarification_needed'` возвращает сообщение для уточнения |
| `message` | string | Нет | Сообщение для пользователя (используется при `extraction_type: 'clarification_needed'`) |
| `keys` | string[] | Да | Массив ключей для извлечения данных. Поддерживает вложенные пути через точку (например, `'segment_analysis.analysis_by_bounce'`). Специальное значение `'*'` извлекает все данные |
| `filters` | Object | Нет | Объект с настройками фильтрации |
| `sorting` | Object | Нет | Объект с настройками сортировки |

### instruction.filters (Object)
Настройки фильтрации данных:

| Свойство | Тип | Описание |
|----------|-----|----------|
| `field` | string | Поле для фильтрации |
| `operation` | string | Операция фильтрации: `'equals'`, `'range'`, `'max'`, `'min'` |
| `limit` | number | Ограничение количества элементов в результате |
| `value` | any | Значение для фильтрации (для операций `'equals'` и `'range'`) |

### instruction.sorting (Object)
Настройки сортировки данных:

| Свойство | Тип | Описание |
|----------|-----|----------|
| `field` | string | Поле для сортировки |
| `order` | string | Порядок сортировки: `'asc'` (по возрастанию), `'desc'` (по убыванию) |

### sourceData (Object)
Исходные данные рекомендаций для извлечения.

## Возвращаемое значение

- **Object** - Извлеченные данные с примененными фильтрами и сортировкой
- **Object с message** - Объект с сообщением для пользователя (при `extraction_type: 'clarification_needed'`)
- **null** - В случае ошибки обработки

## Примеры использования

### Извлечение всех данных

```javascript
const instruction = {
  extraction_type: 'full',
  keys: ['*']
};

const result = extractDataFromRecommendation(instruction, sourceData);
```

### Извлечение конкретных данных

```javascript
const instruction = {
  extraction_type: 'partial',
  keys: ['segment_analysis.analysis_by_bounce', 'general_conclusions.actual_metrics']
};

const result = extractDataFromRecommendation(instruction, sourceData);
```

### Извлечение с фильтрацией

```javascript
const instruction = {
  extraction_type: 'filtered',
  keys: ['segment_analysis.analysis_by_bounce'],
  filters: {
    field: 'average_cpa',
    operation: 'max',
    limit: 3
  }
};

const result = extractDataFromRecommendation(instruction, sourceData);
```

### Извлечение с сортировкой

```javascript
const instruction = {
  extraction_type: 'sorted',
  keys: ['segment_analysis.analysis_by_cpa'],
  sorting: {
    field: 'spending',
    order: 'desc'
  }
};

const result = extractDataFromRecommendation(instruction, sourceData);
```

### Извлечение с фильтрацией и сортировкой

```javascript
const instruction = {
  extraction_type: 'complex',
  keys: ['segment_analysis.analysis_by_bounce'],
  filters: {
    field: 'cr_percentage',
    operation: 'range',
    value: { min: 1, max: 5 }
  },
  sorting: {
    field: 'average_cpa',
    order: 'asc'
  }
};

const result = extractDataFromRecommendation(instruction, sourceData);
```

### Запрос уточнения

```javascript
const instruction = {
  extraction_type: 'clarification_needed',
  message: 'Пожалуйста, уточните параметры для анализа сегментов'
};

const result = extractDataFromRecommendation(instruction, sourceData);
// Возвращает: { message: 'Пожалуйста, уточните параметры для анализа сегментов' }
```

## Операции фильтрации

### equals
Фильтрует элементы, где значение поля точно совпадает с указанным:
```javascript
filters: {
  field: 'segment',
  operation: 'equals',
  value: 'Высокий отказ'
}
```

### range
Фильтрует элементы, где значение поля находится в указанном диапазоне:
```javascript
filters: {
  field: 'cr_percentage',
  operation: 'range',
  value: { min: 1.0, max: 5.0 }
}
```

### max
Сортирует по убыванию и ограничивает количество результатов:
```javascript
filters: {
  field: 'spending',
  operation: 'max',
  limit: 5
}
```

### min
Сортирует по возрастанию и ограничивает количество результатов:
```javascript
filters: {
  field: 'average_cpa',
  operation: 'min',
  limit: 3
}
```

## Обработка ошибок

Функция включает обработку ошибок:
- При возникновении ошибки выводит сообщение в консоль
- Возвращает `null` в случае неудачного выполнения
- Продолжает работу приложения без критических сбоев

## Вспомогательные методы

Функция использует следующие вспомогательные методы:

- `getNestedValue(obj, path)` - Получение значения по вложенному пути
- `setNestedValue(obj, path, value)` - Установка значения по вложенному пути
- `applyFilters(data, filters)` - Применение фильтров к данным
- `applySorting(data, sorting)` - Применение сортировки к данным

## Примечания

- Функция работает рекурсивно с вложенными объектами и массивами
- Поддерживает множественные ключи для извлечения данных из разных частей объекта
- Фильтрация и сортировка применяются ко всем массивам в извлеченных данных
- Специальный ключ `'*'` позволяет извлечь все данные целиком
