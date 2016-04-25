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
  - [convert()](#convert)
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

$output = [];

foreach($chunks as $chunk) {
    $output[] = $chunk->pluck('word')->all();
}

// [['ライム', 'を', 'かじる'], ['の', 'は', '無謀'], ['。']]
```

___

###### convert()
Convert the collection items to hiragana or katakana.
```php
$hiragana = $results->convert('hiragana');

$hiraganaOutput = $hiragana->pluck('reading')->all();

// ['らいむ', 'を', 'かじる', 'の', 'は', 'むぼう', '。']

$katakana = $hiragana->convert('katakana');

$katakanaOutput = $katakana->pluck('reading')->all();

// ['ライム', 'ヲ', 'カジル', 'ノ', 'ハ', 'ムボウ', '。']
```

___

###### count()
Return the number items in the collection.
```php
$output = $result->count();

// 7
```

___

###### diff()
Compare the collection against the given collection.
```php
$results2 = $limelight->parse('をかじるのは無謀。');

$difference = $results->diff($results2);

$output = $difference->pluck('word')->all();

// ['ライム']
```

___

###### every()
Create a new collection consisting of every n-th element.
```php
$everyThird = $results->every(3);

$output = $everyThird->pluck('word')->all();

// ['ライム', 'の', '。']
```
Pass an optional offset as the second argument.
```php
$everySecond = $results->every(2, 1);

$output = $everySecond->pluck('word')->all();

// ['を', 'の', '無謀']
```

___

###### except()
Get all items except for those with the specified keys.
```php
$exceptFirst = $results->except(0);

$output = $exceptFirst->pluck('word')->all();

// ['を', 'かじる', 'の', 'は', '無謀', '。']
```
An array of keys may also be passed.
```php
$allButLast = $results->except([0, 1, 2, 3, 4, 5]);

$output = $allButLast->pluck('word')->all();

// ['。']
```

___

###### filter()
Run a filter over each of the items in the collection.
```php
$filtered = $results->filter(function ($item, $key) {
    return $item->word !== 'ライム';
});

$output = $filtered->pluck('word')->all();

// ['を', 'かじる', 'の', 'は', '無謀', '。']
```
Passing no argument removes any empty collection items.
```php
$messy = $results->push([])->push([]);

$messyOutput = $messy->pluck('word')->all();

// ['ライム', 'を', 'かじる', 'の', 'は', '無謀', '。', NULL, NULL]

$filtered = $messy->filter();

$filteredOutput = $filtered->pluck('word')->all();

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

$output = $noThird->pluck('word')->all();

// ['ライム', 'を', 'の', 'は', '無謀', '。']
```

___

###### groupBy()
Group the collection by a field.
```php
$grouped = $results->groupBy('partOfSpeech');

$output = [];

foreach ($grouped as $key => $group) {
    $output[$key] = $group->pluck('word')->all();
}

// [
//     'noun' => ['ライム', 'の', '無謀'],
//     'postposition' => ['を', 'は'],
//     'verb' => ['かじる'],
//     'symbol => ['。']
// ]
```
A callback may also be passed.
```php
$grouped = $results->groupBy(function ($item, $key) {
    return mb_strlen($item->word);
});

$output = [];

foreach ($grouped as $key => $group) {
   $output[$key] = $group->pluck('word')->all();
}

// [
//     '1' => ['を', 'の', 'は', '。'],
//     '2' => ['無謀'],
//     '3' => ['ライム', 'かじる']
// ]
```

___

###### implode()
Concatenate values of a given key as a string.
```php
$output = $results->implode('reading');

// 'ライムヲカジルノハムボウ。'
```

___

###### intersect()
Intersect the collection with the given items.
```php
$missingThree = $results->except([0, 1, 2]);

$intersected = $results->intersect($missingThree);

$output = $missingThree->pluck('word')->all();

// ['の', 'は', '無謀', '。']
```

___

###### isEmpty()
Determine if the collection is empty or not.
```php
$results->isEmpty();

// false
```

___

###### keys()
Get the keys of the collection items.
```php
$keys = $results->keys()->all();

// [0, 1, 2, 3, 4, 5, 6]
```

___

###### last()
Get the last item from the collection.
```php
$last = $results->last();

// Last LimelightWord object in collection
```
When passed a function containing a truth test, the last item that passes the test will be returned.
```php
$last = $results->last(function ($item, $key) {
    return $item->partOfSpeech === 'noun';
});

// Last LimelightWord object in collection that is a noun
```

___

###### map()
Run a map over each of the items.
```php
$output = $results->map(function ($item, $key) {
    return $item->word;
})->all();

// ['ライム', 'を', 'かじる', 'の', 'は', '無謀', '。']
```

___

###### merge()
Merge the collection with the given items.
```php
$resultsCopy = $results;

$merged = $results->merge($resultsCopy);

$output = $merged->pluck('word')->all();

// ['ライム', 'を', 'かじる', 'の', 'は', '無謀', '。', 'ライム', 'を', 'かじる', 'の', 'は', '無謀', '。']
```

___

###### only()
Get the items with the specified keys.
```php
$onlyFirstTwo = $results->only([0, 1]);

$output = $onlyFirstTwo->pluck('word')->all();

// ['ライム', 'を']
```

___

###### pluck()
Get the values of a given key.
```php
$output = $results->pluck('word')->all();

// ['ライム', 'を', 'かじる', 'の', 'は', '無謀', '。']
```

___

###### pop()
Get and remove the last item from the collection.
```php
$last = $results->pop();

// Last LimelightWord object in collection
```

___

###### prepend()
Push an item onto the beginning of the collection.
```php
$first = $results->first();

$doubleFirst = $results->prepend($first);

$output = $doubleFirst->pluck('word')->all();

// ['ライム', 'ライム', 'を', 'かじる', 'の', 'は', '無謀', '。']
```

___

###### pull()
Get and remove an item from the collection by key.
```php
$second = $results->pull(1);

// Second LimelightWord object in collection
```

___

###### push()
Push an item onto the end of the collection.
```php
$last = $results->last();

$doubleLast = $results->push($last);

$output = $doubleLast->pluck('word')->all();

// ['ライム', 'を', 'かじる', 'の', 'は', '無謀', '。', '。']
```

___

###### reject()
Create a collection of all elements that do not pass a given truth test.
```php
$onlyVerbs = $results->reject(function ($value, $key) {
    return $value->partOfSpeech !== 'verb';
});

$output = $onlyVerbs->pluck('word')->all();

// ['かじる']
```

___

###### shift()
Get and remove the first item from the collection.
```php
$last = $results->shift();

// Last LimelightWord object in collection
```

___

###### slice()
Slice the collection array.
```php
$sliced = $results->slice(3);

$output = $sliced->pluck('word')->all();

// ['の', 'は', '無謀', '。']
```
Pass an optional second parameter to limit the size of the slice.
```php
$sliced = $results->slice(3, 1);

$output = $sliced->pluck('word')->all();

// ['の']
```

___

###### splice()
Splice a portion of the collection array.
```php
$results->splice(3);

$output = $results->pluck('word')->all();

// ['ライム', 'を', 'かじる']
```
Pass an optional second parameter to limit the size of the slice.
```php
$results->splice(3, 3);

$output = $results->pluck('word')->all();

// ['ライム', 'を', 'かじる', '。']
```
Pass a replacement for the spliced portion as the third argument.
```php
$first = $results->only(0);

$results->splice(3, 4, $first->all());

$output = $results->pluck('word')->all();

// ['ライム', 'を', 'かじる', 'ライム']
```

___

###### take()
Take the first n number of items using a positive number.
```php
$firstTwo = $results->take(2);

$output = $firstTwo->pluck('word')->all();

// ['ライム', 'を']
```
Take the last n number of items using a negative number.
```php
$firstTwo = $results->take(-2);

$output = $firstTwo->pluck('word')->all();

// ['無謀', '。']
```

___

###### toArray()
Get the collection of items as a plain array.
```php
$array = $results->toArray();

// Array of all collection items
// Nested objects also in array form
```

___

###### toJson()
Get the collection of items as JSON.
```php
$json = $results->toJson();

// Collection items as JSON string
```

___

###### transform()
Transform each item in the collection using a callback.
```php
$results->transform(function ($item, $key) {
    return $item->word;
});

$output = $results->all();

// ['ライム', 'を', 'かじる', 'の', 'は', '無謀', '。']
```

___

###### unique()
Return only unique items from the collection array.
```php
$copy = $results;

$merged = $results->merge($copy);

$doubleOutput = $merged->pluck('word')->all();

// ['ライム', 'を', 'かじる', 'の', 'は', '無謀', '。', 'ライム', 'を', 'かじる', 'の', 'は', '無謀', '。']

$unique = $merged->unique();

$uniqueOutput = $unique->pluck('word')->all();

// ['ライム', 'を', 'かじる', 'の', 'は', '無謀', '。']
```
A callback may also be used to determine uniqueness.
```php
$unique = $results->unique(function ($item) {
    return $item->partOfSpeech;
});

$output = $unique->pluck('word')->all();

// ['ライム', 'を', 'かじる', '。']
```

___

###### values()
Reset the keys on the underlying array if keys are numeric.
```php
$results->forget([0, 2, 4]);

$keys = $results->keys()->all();

// [1, 3, 5, 6]

$resetValues = $results->values();

$keys = $resetValues->keys()->all();

// [0, 1, 2, 3]
```

___

###### where()
Filter items by the given key value pair.
```php
$words = $results->where('word', 'ライム');

$output = $words->pluck('word')->all();

// ['ライム']
```

___

###### zip()
Zip the collection together with one or more arrays.
```php
$zipped = $results->only(0)->pluck('word')->zip(['value']);

$output = $zipped->flatten()->toArray();

// ['ライム', 'value']
```
