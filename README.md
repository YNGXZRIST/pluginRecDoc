# Документация функции extractDataFromRecommendation

## Описание

Функция `extractDataFromRecommendation` предназначена для извлечения данных из источника рекомендаций на основе переданных инструкций. Поддерживает гибкую настройку извлечения, множественную фильтрацию, сортировку данных и ограничение количества результатов.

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
| `paths` | string[] | Да | Массив путей для извлечения данных. Поддерживает вложенные пути через точку (например, `'segment_analysis.analysis_by_bounce'`) |
| `filters` | Object[] \| Object | Нет | Массив объектов с настройками фильтрации или один объект фильтра |
| `sorting` | Object | Нет | Объект с настройками сортировки |
| `limit` | number \| null | Нет | Ограничение количества записей. При `null` возвращает все найденные записи |

### instruction.filters (Object[] | Object)
Настройки фильтрации данных. Может быть массивом фильтров или одним фильтром:

| Свойство | Тип | Описание |
|----------|-----|----------|
| `field` | string | Поле для фильтрации. Поддерживает вложенные пути через точку |
| `operation` | string | Операция фильтрации: `'equals'`, `'range'`, `'gt'`, `'gte'`, `'lt'`, `'lte'`, `'contains'`, `'max'`, `'min'` |
| `value` | any | Значение для фильтрации. Для `'range'` - объект `{min, max}` |

### instruction.sorting (Object)
Настройки сортировки данных:

| Свойство | Тип | Описание |
|----------|-----|----------|
| `field` | string | Поле для сортировки. Поддерживает вложенные пути через точку |
| `order` | string | Порядок сортировки: `'asc'` (по возрастанию), `'desc'` (по убыванию) |

### sourceData (Object)
Исходные данные рекомендаций для извлечения.

## Возвращаемое значение

- **Object** - Извлеченные данные с примененными фильтрами, сортировкой и ограничениями
- **Object с message** - Объект с сообщением для пользователя (при `extraction_type: 'clarification_needed'`)
- **null** - В случае ошибки обработки

## Примеры использования

### Извлечение конкретных данных

```javascript
const instruction = {
  extraction_type: 'data',
  paths: ['segment_analysis.analysis_by_bounce', 'general_conclusions.actual_metrics']
};

const result = extractDataFromRecommendation(instruction, sourceData);
```

### Извлечение с одним фильтром

```javascript
const instruction = {
  extraction_type: 'data',
  paths: ['segment_analysis.analysis_by_bounce'],
  filters: {
    field: 'average_cpa',
    operation: 'max',
    value: null
  },
  limit: 3
};

const result = extractDataFromRecommendation(instruction, sourceData);
```

### Извлечение с множественной фильтрацией

```javascript
const instruction = {
  extraction_type: 'data',
  paths: ['campaigns'],
  filters: [
    {
      field: 'status',
      operation: 'equals',
      value: 'active'
    },
    {
      field: 'budget',
      operation: 'gte',
      value: 1000
    },
    {
      field: 'name',
      operation: 'contains',
      value: 'promo'
    }
  ]
};

const result = extractDataFromRecommendation(instruction, sourceData);
```

### Извлечение с сортировкой

```javascript
const instruction = {
  extraction_type: 'data',
  paths: ['segment_analysis.analysis_by_cpa'],
  sorting: {
    field: 'spending',
    order: 'desc'
  }
};

const result = extractDataFromRecommendation(instruction, sourceData);
```

### Извлечение с фильтрацией, сортировкой и ограничением

```javascript
const instruction = {
  extraction_type: 'data',
  paths: ['segment_analysis.analysis_by_bounce'],
  filters: [
    {
      field: 'cr_percentage',
      operation: 'range',
      value: { min: 1, max: 5 }
    }
  ],
  sorting: {
    field: 'average_cpa',
    order: 'asc'
  },
  limit: 10
};

const result = extractDataFromRecommendation(instruction, sourceData);
```

### Получение всех записей без ограничений

```javascript
const instruction = {
  extraction_type: 'data',
  paths: ['campaigns'],
  filters: [
    {
      field: 'status',
      operation: 'equals',
      value: 'active'
    }
  ],
  limit: null // Возвращает все найденные записи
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
{
  field: 'segment',
  operation: 'equals',
  value: 'Высокий отказ'
}
```

### range
Фильтрует элементы, где значение поля находится в указанном диапазоне:
```javascript
{
  field: 'cr_percentage',
  operation: 'range',
  value: { min: 1.0, max: 5.0 }
}
```

### gt / gte
Фильтрует элементы, где значение поля больше / больше или равно указанному:
```javascript
{
  field: 'budget',
  operation: 'gt',
  value: 1000
}
```

### lt / lte
Фильтрует элементы, где значение поля меньше / меньше или равно указанному:
```javascript
{
  field: 'age',
  operation: 'lte',
  value: 30
}
```

### contains
Фильтрует элементы, где значение поля содержит указанную подстроку (без учета регистра):
```javascript
{
  field: 'name',
  operation: 'contains',
  value: 'promo'
}
```

### max
Сортирует по убыванию и может использоваться с ограничением:
```javascript
{
  field: 'spending',
  operation: 'max',
  value: null
}
```

### min
Сортирует по возрастанию и может использоваться с ограничением:
```javascript
{
  field: 'average_cpa',
  operation: 'min',
  value: null
}
```

## Порядок обработки данных

1. **Извлечение данных** по указанным путям из `sourceData`
2. **Применение фильтров** - последовательная обработка всех условий фильтрации
3. **Базовая сортировка** - если есть операции `max`/`min`/`range` в фильтрах
4. **Дополнительная сортировка** - если указано поле `sorting`
5. **Ограничение результата** - применение `limit` к финальному результату

## Обработка ошибок

Функция включает обработку ошибок:
- При возникновении ошибки выводит сообщение в консоль
- Возвращает `null` в случае неудачного выполнения
- Продолжает работу приложения без критических сбоев

## Вспомогательные методы

Функция использует следующие вспомогательные методы:

- `getNestedValue(obj, path)` - Получение значения по вложенному пути
- `setNestedValue(obj, path, value)` - Установка значения по вложенному пути
- `applyFilters(data, filters, sorting, limit)` - Применение фильтров к данным с поддержкой сортировки и ограничений
- `applySorting(data, sorting)` - Применение сортировки к данным
- `applyLimit(data, limit)` - Применение ограничения количества к данным

## Особенности реализации

- **Множественная фильтрация**: Поддержка массива фильтров для сложных условий
- **Рекурсивная обработка**: Фильтры и сортировка применяются ко всем массивам в извлеченных данных
- **Вложенные пути**: Поддержка доступа к вложенным свойствам через точку (`user.profile.age`)
- **Гибкие ограничения**: `limit: null` возвращает все записи, положительное число ограничивает результат
- **Обратная совместимость**: Поддержка как массива фильтров, так и одиночного фильтра
- **Комбинированные операции**: Возможность одновременного применения фильтрации, сортировки и ограничений

## Примечания

- Фильтры применяются последовательно в порядке их указания в массиве
- Сортировка `max`/`min` в фильтрах имеет приоритет над дополнительной сортировкой
- Операция `range` также поддерживает автоматическую сортировку по максимальному значению
- При `limit = 0` или отрицательном значении возвращаются все записи
- Все операции сравнения работают с числовыми значениями через `parseFloat()`
