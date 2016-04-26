#### Contents
  - [General](#general)   
  - [Method Index](#method-index)
  - [Methods](#methods)   

#### General
The LimelightResults object contains an array of Limelight\Classes\LimelightWord objects which hold all the information gained from the parse. LimelightResults contains methods to get parse information about the entire text while LimelightWord objects have methods to get information about individual words. Reflecting this usage, methods on LimelightResults are plural and LimelightWord methods are singular.  
   
All examples in this section will use the following text.
```php
$results = $limelight->parse('メキシコ料理ではライムを使うことがよくあります。');
```

#### Method Index
  - [furigana()](#furigana)
  - [lemmas()](#lemmas)
  - [original()](#original)
  - [partsOfSpeech()](#partsOfSpeech)
  - [plugin()](#plugin)
  - [pronunciations()](#pronunciations)
  - [readings()](#readings)
  - [romaji()](#romaji)
  - [string()](#string)
  - [toHiragana()](#toHiragana)
  - [toKatakana()](#toKatakana)
  - [words()](#words)


#### Methods
###### furigana()
Get furigana for each word.
```php
$furigana = $results->furigana()->all();

// [
//   'メキシコ',
//   '<ruby><rb>料理</rb><rp>(</rp><rt>りょうり</rt><rp>)</rp></ruby>',
//   'で',
//   'は',
//   'ライム',
//   'を',
//   '<ruby><rb>使</rb><rp>(</rp><rt>つか</rt><rp>)</rp></ruby>う',
//   'こと',
//   'が',
//   'よく',
//   'あります',
//   '。'
// ]
```    

___

###### lemmas()
Get text lemmas (dictionary forms).
```php
$output = $results->lemmas()->all();

// [
//   'メキシコ',
//   '料理',
//   'で',
//   'は',
//   'ライム',
//   'を',
//   '使う',
//   'こと',
//   'が',
//   'よく',
//   'ある',
//   '。'
// ]
```

___

###### original()
Get the original text.
```php
$output = $results->original();

// メキシコ料理ではライムを使うことがよくあります。
```

___

###### partsOfSpeech()
Get text parts of speech. Spaces will appear between words by default. (Note that the method is called part**s**OfSpeech() rather than the awkward partOfSpeechs.)  
```php
$partsOfSpeech = $results->partsOfSpeech()->all();

// [
//   'proper noun',
//   'noun',
//   'postposition',
//   'postposition',
//   'noun',
//   'postposition',
//   'verb',
//   'noun',
//   'postposition',
//   'adverb',
//   'verb',
//   'symbol'
// ]
```

___

###### plugin()
Get any plugin data stored on the LimelightResults object.
```php
$furigana = $results->plugin('furigana');

// 'メキシコ<ruby><rb>料理</rb><rp>(</rp><rt>りょうり</rt><rp>)</rp></ruby>ではライムを<ruby><rb>使</rb><rp>(</rp><rt>つか</rt><rp>)</rp></ruby>うことがよくあります。'
```

___

###### pronunciations()
Get text pronunciations. Output is similar to readings, but long vowels are indicated by 'ー'.
```php
$pronunciations = $results->pronunciations()->all();

// [
//   'メキシコ',
//   'リョーリ',
//   'デ',
//   'ワ',
//   'ライム',
//   'ヲ',
//   'ツカウ',
//   'コト',
//   'ガ',
//   'ヨク',
//   'アリマス',
//   '。'
// ]
```   

___

###### readings()
Get text readings.
```php
$readings = $results->readings()->all();

// [
//   'メキシコ',
//   'リョウリ',
//   'デ',
//   'ワ',
//   'ライム',
//   'ヲ',
//   'ツカウ',
//   'コト',
//   'ガ',
//   'ヨク',
//   'アリマス',
//   '。'
// ]
```   

___

###### romaji()
Convert text to romaji.
```php
$romaji = $results->romaji()->all();

// [
//   'Mekishiko',
//   'ryōri',
//   'de',
//   'wa',
//   'raimu',
//   'o',
//   'tsukau',
//   'koto',
//   'ga',
//   'yoku',
//   'arimasu',
//   '.'
// ]
```

___
###### string()
Get values as string.
```php
$string = $results->string('word');

// 'メキシコ料理ではライムを使うことがよくあります。'
```
Pass a word divider as the second argument. If the word divider is a space, the space will not appear before symbols.
```php
$string = $results->string('romaji', ' ');

// 'Mekishiko ryōri de wa raimu o tsukau koto ga yoku arimasu.'
```

___

###### toHiragana()
Convert kana in all items to hiragana.
```php
$hiraganaReadings = $results->toHiragana()->readings()->all();

// [
//   'めきしこ',
//   'りょうり',
//   'で',
//   'は',
//   'らいむ',
//   'を',
//   'つかう',
//   'こと',
//   'が',
//   'よく',
//   'あります',
//   '。'
// ]
```   

___

###### toKatakana()
Convert kana in all items to hiragana.
```php
$katakanaWords = $results->toKatakana()->words()->all();

// [
//   'メキシコ',
//   '料理',
//   'デ',
//   'ワ',
//   'ライム',
//   'ヲ',
//   '使ウ',
//   'コト',
//   'ガ',
//   'ヨク',
//   'アリマス',
//   '。'
// ]
```   

___

###### words()
Get text words.
```php
$words = $results->words()->all();

// [
//   'メキシコ',
//   '料理',
//   'で',
//   'は',
//   'ライム',
//   'を',
//   '使う',
//   'こと',
//   'が',
//   'よく',
//   'あります',
//   '。'
// ]
``` 
