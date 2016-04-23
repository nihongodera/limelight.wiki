#### Contents
  - [General](#general)   
  - [Method Index](#method-index)
  - [Methods](#methods)   

#### General
The LimelightResults object extends the abstract Collection class and has access to all its methods. Methods in this class were adapted from [Laravel's Collection class](https://github.com/illuminate/support/blob/master/Collection.php). For more examples and information, visit the [Laravel documentation](https://laravel.com/docs/master/collections).    
     
All examples in this section will use the following text.
```php
$results = $limelight->parse('ライムをかじるのは無謀。');
```

#### Method Index
  - [all()](#all)
  - [chunk()](#chunk)
  - [count()](#count)
  - [diff()](#diff)
  - [every()](#every)
  - [except()](#except)
  - [filter()](#filter)
  - [first()](#first)
  - [flatten()](#flatten)
  - [forget()](#forget)
  - [groupBy()](#groupBy)
  - [implode()](#implode)
  - [intersect()](#intersect)
  - [isEmpty()](#isEmpty)
  - [keys()](#keys)
  - [last()](#last)
  - [map()](#map)
  - [merge()](#merge)
  - [only()](#only)
  - [pluck()](#pluck)
  - [pop()](#pop)
  - [prepend()](#prepend)
  - [pull()](#pull)
  - [push()](#push)
  - [reject()](#reject)
  - [shift()](#shift)
  - [slice()](#slice)
  - [splice()](#splice)
  - [take()](#take)
  - [toArray()](#toArray)
  - [toJson()](#toJson)
  - [transform()](#transform)
  - [unique()](#unique)
  - [values()](#values)
  - [where()](#where)
  - [zip()](#zip)

#### Methods

###### all()
Get all words from the collection.
```php
$all = $results->all();

// Array of all LimelightWord objects
```

___

###### chunk()
Break the collection of words into smaller collections of given size.
```php
$chunks = $results->chunk(3);

foreach($chunks as $chunk) {
    $chunk->pluck('word')->all();
}

// ['ライム', 'を', 'かじる'], ['の', 'は', '無謀'], ['。']
```

___

###### count()
Return the number items in the collection.
```php
$count = $result->count();

// 7
```

___

###### diff()
Compare the collection against the given collection.
```php
$results2 = $limelight->parse('をかじるのは無謀。');

$difference = $results->diff($results2);

$difference->pluck('word')->all();

// ['ライム']
```

___

###### every()
Create a new collection consisting of every n-th element.
```php
$everyThird = $results->every(3);

$everyThird->pluck('word')->all();

// ['ライム', 'の', '。']
```
Pass an optional offset as the second argument.
```php
$everySecond = $results->every(2, 1);

$everySecond->pluck('word')->all();

// ['を', 'の', '無謀']
```

___

###### except()
Get all items except for those with the specified keys.
```php
$exceptFirst = $results->except(0);

$exceptFirst->pluck('word')->all();

// ['を', 'かじる', 'の', 'は', '無謀', '。']
```
An array of keys may also be passed.
```php
$allButLast = $results->except([0, 1, 2, 3, 4, 5]);

$allButLast->pluck('word')->all();

// ['。']
```

___

###### filter()
Run a filter over each of the items in the collection.
```php
$filtered = $results->filter(function ($item, $key) {
    return $item->word !== 'ライム';
});

$filtered->pluck('word')->all();

// ['を', 'かじる', 'の', 'は', '無謀', '。']
```
Passing no argument removes any empty collection items.
```php
$messy = $results->push([])->push([]);

$messy->pluck('word')->all();

// ['ライム', 'を', 'かじる', 'の', 'は', '無謀', '。', NULL, NULL]

$filtered = $messy->filter();

$filtered->pluck('word')->all();

// ['ライム', 'を', 'かじる', 'の', 'は', '無謀', '。']
```

___

###### first()
Get the first item from the collection.
```php
$first = $results->first();

// First LimelightWord object in collection
```
When passed a function containing a truth test, the first item that passes the test will be returned.
```php
$first = $results->first(function ($item, $key) {
    return $item->word === 'を';
});

// First LimelightWord object that passed truth test
```

___

###### flatten()
Get a flattened array of the items in the collection.
```php
$expanded = $results->splice(0, 2)->pluck('pluginData');

// [['Furigana' => 'ライム', 'Romaji' => 'raimu'], ['Furigana' => 'を', 'Romaji' => 'o']]

$flat = $expanded->flatten();

// ['ライム', 'raimu', 'を', 'o']
```

___

###### forget()
Remove an item from the collection by key.
```php
$noThird = $results->forget(2);

$noThird->pluck('word')->all();

// ['ライム', 'を', 'の', 'は', '無謀', '。']
```

___

###### groupBy()
// description
```php
// example
```
> **Output:** // output

___

###### implode()
// description
```php
// example
```
> **Output:** // output

___

###### intersect()
// description
```php
// example
```
> **Output:** // output

___

###### isEmpty()
// description
```php
// example
```
> **Output:** // output

___

###### keys()
// description
```php
// example
```
> **Output:** // output

___

###### last()
// description
```php
// example
```
> **Output:** // output

___

###### map()
// description
```php
// example
```
> **Output:** // output

___

###### merge()
// description
```php
// example
```
> **Output:** // output

___

###### only()
// description
```php
// example
```
> **Output:** // output

___

###### pluck()
// description
```php
// example
```
> **Output:** // output

___

###### pop()
// description
```php
// example
```
> **Output:** // output

___

###### prepend()
// description
```php
// example
```
> **Output:** // output

___

###### pull()
// description
```php
// example
```
> **Output:** // output

___

###### push()
// description
```php
// example
```
> **Output:** // output

___

###### reject()
// description
```php
// example
```
> **Output:** // output

___

###### shift()
// description
```php
// example
```
> **Output:** // output

___

###### slice()
// description
```php
// example
```
> **Output:** // output

___

###### splice()
// description
```php
// example
```
> **Output:** // output

___

###### take()
// description
```php
// example
```
> **Output:** // output

___

###### toArray()
// description
```php
// example
```
> **Output:** // output

___

###### toJson()
// description
```php
// example
```
> **Output:** // output

___

###### transform()
// description
```php
// example
```
> **Output:** // output

___

###### unique()
// description
```php
// example
```
> **Output:** // output

___

###### values()
// description
```php
// example
```
> **Output:** // output

___

###### where()
// description
```php
// example
```
> **Output:** // output

___

###### zip()
// description
```php
// example
```
> **Output:** // output
