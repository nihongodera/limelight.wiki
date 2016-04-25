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
  - [get()](#get)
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
Convert text to furigana.
```php
// TODO
```    

___

###### get()
Get text words.
```php
$output = $results->get();

// TODO
```  

___

###### lemmas()
Get text lemmas (dictionary forms).
```php
$output = $results->lemmas();

// TODO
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
// TODO
```

___

###### plugin()
// TODO

___

###### pronunciations()
Get text pronunciations. Output is similar to readings, but long vowels are indicated by 'ー'.
```php
// TODO
```   

___

###### readings()
Get text readings.
```php
$output = $results->readings();

// TODO
```   

___

###### romaji()
Convert text to romaji.
```php
// TODO
```

___
###### string()
// TODO

___

###### toHiragana()
Convert text to hiragana.
```php
// TODO
```   

___

###### toKatakana()
Convert text to katakana.
```php
// TODO
```   

___

###### words()
Get text words.
```php
$output = $results->words();

// TODO
``` 
