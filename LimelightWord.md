#### Contents
  - [General](#general)   
  - [Method Index](#method-index)
  - [Basic Methods](#basic-methods)   
  - [Conversion Methods](#conversion-methods)   
  - [Other Methods](#other-methods)

#### General
LimelightWord objects contain all information gained from the Limelight parse() method. Each LimelightWord object holds information for exactly one word. Unlike LimelightResults methods which are plural, LimelightWord methods are all singular.

All examples in this section will use the following text.
```php
$results = $limelight->parse('イギリス人のことを 「ライム野郎 （limey）」 と呼びます。');
```

#### Method Index
###### Basic Methods
  - [get()](#get)
  - [word()](#word)
  - [reading()](#reading)
  - [pronunciation()](#pronunciation)
  - [lemma()](#lemma)
  - [partOfSpeech()](#partOfSpeech)
  - [grammar()](#grammar)
  - [rawMecab()](#rawmecab)

###### Conversion Methods
  - [toHiragana()](#toHiragana)
  - [toKatakana()](#toKatakana)
  - [toKatakana()](#toKatakana)
  - [toRomaji()](#toRomaji)

###### Other Methods
  - [__toString()](#__tostring)

#### Basic Methods
All basic methods follow the same general syntax.
```php
/**
 * Get property.
 *
 * @return string/array
*/
method();
```
___

###### get()
Get the word.
```php
$word = $results->findIndex(0);

echo $word->get();
```
> **Output:** イギリス人

___

###### word()
Get the word.
```php
$word = $results->findIndex(0);

echo $word->word();
```
> **Output:** イギリス人

___

###### reading()
Get the word's reading.
```php
$word = $results->findIndex(6);

echo $word->reading();
```
> **Output:** ヤロウ   

___

###### pronunciation()
Get the word's pronunciation. Long vowels are denoted by 'ー'.
```php
$word = $results->findIndex(6);

echo $word->pronunciation();
```
> **Output:** ヤロー

___

###### lemma()
Get the word's lemma (dictionary form).
```php
$word = $results->findIndex(12);

echo $word->lemma();
```
> **Output:** 呼ぶ

___

###### partOfSpeech()
Get the word's part of speech.
```php
$word = $results->findIndex(0);

echo $word->partOfSpeech();
```
> **Output:** proper noun

___

###### grammar()
Get any grammar notes for the word. Most words do not yet have grammar notes.
```php
$word = $results->findIndex(0);

$word->grammar();
```

___

###### rawMecab()
Get the word's Mecab tokens. Output will be an array of token arrays.
```php
$word = $results->findIndex(5);

print_r($word->rawMecab());
```
> **Output**   
> Array  
> &nbsp;&nbsp;(  
> &nbsp;&nbsp;&nbsp;&nbsp;[0] => Array  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[type] => parsed  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[literal] => ライム  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[partOfSpeech1] => meishi  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[partOfSpeech2] => 一般  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[partOfSpeech3] => *  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[partOfSpeech4] => *  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[inflectionType] => *  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[inflectionForm] => *  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[lemma] => ライム  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[reading] => ライム  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[pronunciation] => ライム  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)  
> )  

#### Conversion Methods
Conversion methods can be used before the above properties to convert items to hiragana, katakana, furigana, or romaji.  Furigana and romaji conversion is performed by plugins. These plugins are activated by default, but if they have been deleted or un-registered in config.php, the conversion will fail.  
   
All methods take no arguments.  
___

###### toHiragana()
Convert text to hiragana.
```php
$word = $results->findIndex(0);

echo $word->toHiragana()->word();
```
> **Output:** いぎりすじん    

___

###### toKatakana()
Convert text to katakana.
```php
$word = $results->findIndex(12);

echo $word->toKatakana()->word();
```
> **Output:** ヨビマス    

___

###### toFurigana()
Convert text to furigana.
```php
$word = $results->findIndex(12);

echo $word->toFurigana()->word();
```
> **Output:** <ruby>呼<rt>よ</rt></ruby>びます    

___

###### toRomaji()
Convert text to romaji.
```php
$word = $results->findIndex(0);

echo $word->toRomaji()->word();
```
> **Output:** Igirisujin

#### Other Methods
###### __toString()
Get basic info about word.
```php
$word = $results->findIndex(6);

echo $word;
```
> **Output:**   
> Word:           野郎   
> Part of Speech: noun   
> Lemma:          野郎   
> Reading:        ヤロウ   
> Pronunciation:  ヤロー      
    



