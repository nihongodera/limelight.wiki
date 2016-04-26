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
Convert word properties to hiragana or katakana.
```php
$word = $results->pull(0);

$katakanaOutput = $word->word();

// 'イギリス人'

$coverted = $word->convert('hiragana');

$hiraganaOutput = $word->convert('hiragana')->word();

// 'いぎりす人'
```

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

// Grammar, if any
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
Returns true if word was successfully parsed, false if it was not. Occasionally, words are not able to be parsed by MeCab either because they are rare, slang, or written in uncommon way (e.g. kana instead of kanji).
```php
$word = $results->pull(0);

$output = $word->parsed();

// true
```

___

###### parseLemma()
Parse the lemma with Limelight to get lemma readings, furigana, romaji etc. Returns a LimelightWord instance.
```php
$word = $results->pull(12);

$output = $word->parseLemma()->reading();

// 'ヨブ'
```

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
Get plugin data by plugin name.
```php
$word = $results->pull(6);

$output = $word->plugin('romaji');

// 'yarō'
```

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
//   0 => [   
//     'type' => 'parsed', 
//     'literal' => 'ライム',  
//     'partOfSpeech1' => 'meishi',
//     'partOfSpeech2' => '一般',  
//     'partOfSpeech3' => '*',  
//     'partOfSpeech4' => '*',  
//     'inflectionType' => '*',  
//     'inflectionForm' => '*',  
//     'lemma' => 'ライム',  
//     'reading' => 'ライム',  
//     'pronunciation' => 'ライム'  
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
Get the objects public properties as an array.
```php
$word = $results->pull(6);

$output = $word->toArray();

// [
//   'rawMecab' => [
//     0 => [
//       'type => 'parsed',
//       'literal' => '野郎',
//       'partOfSpeech1' => 'meishi',
//       'partOfSpeech2' => '一般',
//       'partOfSpeech3' => '*',
//       'partOfSpeech4' => '*',
//       'inflectionType' => '*',
//       'inflectionForm' => '*',
//       'lemma' => '野郎',
//       'reading' => 'ヤロウ',
//       'pronunciation' => 'ヤロー'
//     ]
//   ],
//   'word' => '野郎',
//   'lemma' => '野郎',
//   'reading' => 'ヤロウ',
//   'pronunciation' => 'ヤロー',
//   'partOfSpeech' => 'noun',
//   'grammar' => 'NULL',
//   'parsed' => true,
//   'pluginData' => [
//     'Furigana' => '<ruby><rb>野郎</rb><rp>(</rp><rt>やろう</rt><rp>)</rp></ruby>',
//     'Romaji' => 'yarō'
//   ]
// ]
```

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
Convert the object to its JSON representation.
```php
$word = $results->pull(1);

$output = $word->toJson();

// '{"rawMecab":[{"type":"parsed","literal":"\u306e","partOfSpeech1":"joshi","partOfSpeech2":"rentaika","partOfSpeech3":"*","partOfSpeech4":"*","inflectionType":"*","inflectionForm":"*","lemma":"\u306e","reading":"\u30ce","pronunciation":"\u30ce"}],"word":"\u306e","lemma":"\u306e","reading":"\u30ce","pronunciation":"\u30ce","partOfSpeech":"postposition","grammar":null,"parsed":true,"pluginData":{"Furigana":"\u306e","Romaji":"no"}}'
```

___

###### toKatakana()
Convert all kana to katakana.
```php
$word = $results->pull(12);

$output = $word->toKatakana()->word();

// '呼ビマス'
``` 

___

###### word()
Get the word.
```php
$word = $results->pull(0);

$output = $word->word();

// 'イギリス人'
```