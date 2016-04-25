#### Contents
  - [General](#general)   
  - [Method Index](#method-index)
  - [Methods](#methods) 

#### General
LimelightWord objects contain all information gained from the Limelight parse() method. Each LimelightWord object holds information for exactly one word. Unlike LimelightResults methods which are plural, LimelightWord methods are all singular.

All examples in this section will use the following text.
```php
$results = $limelight->parse('イギリス人のことを 「ライム野郎 （limey）」 と呼びます。');
```

#### Method Index
  - [convert()](#convert)
  - [furigana()](#furigana)
  - [get()](#get)
  - [grammar()](#grammar)
  - [lemma()](#lemma)
  - [parsed()](#parsed)
  - [parseLemma()](#parselemma)
  - [partOfSpeech()](#partOfSpeech)
  - [plugin()](#plugin)
  - [pronunciation()](#pronunciation)
  - [rawMecab()](#rawmecab)
  - [reading()](#reading)
  - [romaji()](#romaji)
  - [toArray()](#toArray)
  - [toHiragana()](#tohiragana)
  - [toJson()](#toJson)
  - [toKatakana()](#tokatakana)
  - [word()](#word)

#### Methods
###### convert()
// TODO

___

###### furigana()
Get furigana.
```php
$word = $results->pluck(12);

$output = $word->furigana();

// '<ruby>呼<rt>よ</rt></ruby>びます'
```  

___

###### get()
Get the word.
```php
$word = $results->pull(0);

$output = $word->get();

// 'イギリス人'
```

___

###### grammar()
Get any grammar notes for the word. Most words do not yet have grammar notes.
```php
$word = $results->pull(0);

$output = $word->grammar();
```

___

###### lemma()
Get the word's lemma (dictionary form).
```php
$word = $results->pull(12);

$output = $word->lemma();

// '呼ぶ'
```

___

###### parsed()
// TODO

___

###### parseLemma()
// TODO

___

###### partOfSpeech()
Get the word's part of speech.
```php
$word = $results->pull(0);

$output = $word->partOfSpeech();

// 'proper noun'
```

___

###### plugin()
// TODO

___

###### pronunciation()
Get the word's pronunciation. Long vowels are denoted by 'ー'.
```php
$word = $results->pull(6);

$output = $word->pronunciation();

// 'ヤロー'
```

___

###### rawMecab()
Get the word's Mecab tokens. Output will be an array of token arrays.
```php
$word = $results->pull(5);

$output = $word->rawMecab();
 
// [
//   [0] => [   
//     ['type'] => 'parsed', 
//     ['literal'] => 'ライム',  
//     ['partOfSpeech1'] => 'meishi',
//     ['partOfSpeech2'] => '一般',  
//     ['partOfSpeech3'] => '*',  
//     ['partOfSpeech4'] => '*',  
//     ['inflectionType'] => '*',  
//     ['inflectionForm'] => '*',  
//     ['lemma'] => 'ライム',  
//     ['reading'] => 'ライム',  
//     ['pronunciation'] => 'ライム'  
//   ]  
// ] 
``` 

___

###### reading()
Get the word's reading.
```php
$word = $results->pull(6);

$output = $word->reading();

// 'ヤロウ'
```  

___


###### romaji()
Get romaji.
```php
$word = $results->pull(0);

$output = $word->romaji();

// 'Igirisujin'
```

___

###### toArray()
// TODO

___

###### toHiragana()
Convert all kana to hiragana.
```php
$word = $results->pull(0);

$output = $word->toHiragana()->reading();

// 'いぎりすじん'
```

___

###### toJson()
// TODO

___

###### toKatakana()
Convert all kana to katakana.
```php
$word = $results->pull(12);

$output = $word->toKatakana()->word();

// '呼ビマス'
```
> **Output:** 呼ビマス    

___

###### word()
Get the word.
```php
$word = $results->pull(0);

$output = $word->word();

// 'イギリス人'
```