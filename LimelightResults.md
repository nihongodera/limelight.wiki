#### Contents
  - [General](#general)   
  - [Method Index](#method-index)
  - [Basic Methods](#basic-methods)   
  - [Conversion Methods](#conversion-methods)   
  - [Other Methods](#other-methods)

#### General
The LimelightResults object contains an array of Limelight\Classes\LimelightWord objects which hold all the information gained from the parse. LimelightResults contains methods to get parse information about the entire text while LimelightWord objects have methods to get information about individual words. Reflecting this usage, methods on LimelightResults are plural and LimelightWord methods are singular.  
   
All examples in this section will use the following text.
```php
$results = $limelight->parse('メキシコ料理ではライムを使うことがよくあります。');
```

#### Method Index
###### Basic Methods
  - [get()](#get)
  - [words()](#words)
  - [readings()](#readings)
  - [pronunciations()](#pronunciations)
  - [lemmas()](#lemmas)
  - [partsOfSpeech()](#partsOfSpeech)

###### Conversion Methods
  - [toHiragana()](#toHiragana)
  - [toKatakana()](#toKatakana)
  - [toKatakana()](#toKatakana)
  - [toRomaji()](#toRomaji)

###### Other Methods
  - [all()](#all)
  - [original()](#original)
  - [next()](#next)
  - [findWord()](#findword)
  - [findIndex()](#findindex)
  - [__toString()](#__tostring)

#### Basic Methods
All basic methods follow the same general syntax.
```php
/**
 * Get properties for entire text.
 *
 * @param bool   $spaces  [Put spaces between words. Optional.]
 * @param string $divider [Replace spaces with different word dividing character. Optional.]
 *
 * @return string/array
*/
method($spaces, $divider);
```
Both arguments are optional. For all methods except partsOfSpeech(), the default value of $spaces is **false**.
___

###### get()
Get text words.
```php
echo $results->get();
```
> **Output:** メキシコ料理ではライムを使うことがよくあります。  

___

###### words()
Get text words.
```php
echo $results->words();
```
> **Output:** メキシコ料理ではライムを使うことがよくあります。  

___

###### readings()
Get text readings.
```php
echo $results->readings();
```
> **Output:** メキシコリョウリデハライムヲツカウコトガヨクアリマス。    

___
    
All methods take an optional spaces argument that, when true, adds single, half-width spaces between words.
```php
echo $results->readings(true);
```
> **Output:** メキシコ リョウリ デ ハ ライム ヲ ツカウ コト ガ ヨク アリマス。 

___
    
A third optional divider argument can be used to change the word divider.
```php
echo $results->readings(true, '/');
```
> **Output:** メキシコ/リョウリ/デ/ハ/ライム/ヲ/ツカウ/コト/ガ/ヨク/アリマス/。 

___

###### pronunciations()
Get text pronunciations. Output is similar to readings, but long vowels are indicated by 'ー'.
```php
echo $results->pronunciations(true);
```
> **Output:** メキシコ リョーリ デ ワ ライム ヲ ツカウ コト ガ ヨク アリマス。    

___
  
###### lemmas()
Get text lemmas (dictionary forms).
```php
echo $results->lemmas();
```
> **Output:** メキシコ料理ではライムを使うことがよくある。

___
 
###### partsOfSpeech()
Get text parts of speech. Spaces will appear between words by default. (Note that the method is called part**s**OfSpeech() rather than the awkward partOfSpeechs.)  
```php
echo $results->partsOfSpeech(true, '|');
```
> **Output:** proper noun|noun|postposition|postposition|noun|postposition|verb|noun|postposition|adverb|verb|symbol    

#### Conversion Methods
Conversion methods can be used before the above properties to convert items to hiragana, katakana, furigana, or romaji.  Furigana and romaji conversion is performed by plugins. These plugins are activated by default, but if they have been deleted or un-registered in config.php, the conversion will fail.  
   
All methods take no arguments.  
___

###### toHiragana()
Convert text to hiragana.
```php
echo $results->toHiragana()->readings();
```
> **Output:** めきしこりょうりではらいむをつかうことがよくあります。    

___

###### toKatakana()
Convert text to katakana.
```php
echo $results->toKatakana()->words();
```
> **Output:** メキシコリョウリデハライムヲツカウコトガヨクアリマス。    

___

###### toFurigana()
Convert text to furigana.
```php
echo $results->toFurigana()->words();
```
> **Output:** メキシコ<ruby>料理<rt>りょうり</rt></ruby>ではライムを<ruby>使<rt>つか</rt></ruby>うことがよくあります。    

___

###### toRomaji()
Convert text to romaji.
```php
echo $results->toRomaji()->words();
```
> **Output:** Mekishiko ryōri de wa raimu o tsukau koto ga yoku arimasu.

#### Other Methods
___

###### all()
Get all LimelightWord objects in an array.
```php
$results->all();
```
___

###### original()
Get the original text.
```php
echo $results->original();
```
> **Output:** メキシコ料理ではライムを使うことがよくあります。   

___

###### next()
Get the next word from the array of LimelightWord objects.
```php
foreach ($results->next() as $word) {
    echo $word->toFurigana()->lemma() . "\n";
}
```
> **Output:**   
> メキシコ   
> <ruby>料理<rt>りょうり</rt></ruby>   
> で   
> は   
> ライム   
> を   
> <ruby>使<rt>つか</rt></ruby>う   
> こと   
> が  
> よく   
> あります   
> 。   

___

###### findWord()
Get an individual word from the results by word.
```php
$word = $results->findWord('ライム');
```
___

###### findIndex()
Get an individual word from the results by index.
```php
$word = $results->findIndex(0);
```
___

###### __toString()
Print general info about results.
```php
echo $results;
```
> **Output:**   
> Word:           メキシコ   
> Part of Speech: proper noun   
> Lemma:          メキシコ   
> Reading:        メキシコ   
> Pronunciation:  メキシコ   
>   
> Word:           料理   
> Part of Speech: noun  
> Lemma:          料理   
> Reading:        リョウリ   
> Pronunciation:  リョーリ   
>    
> Word:           で   
> Part of Speech: postposition   
> Lemma:          で   
> Reading:        デ   
> Pronunciation:  デ   
>    
> Word:           は   
> Part of Speech: postposition   
> Lemma:          は   
> Reading:        ハ   
> Pronunciation:  ワ   
   
> Word:           ライム   
> Part of Speech: noun   
> Lemma:          ライム   
> Reading:        ライム  
> Pronunciation:  ライム   
>    
> Word:           を  
> Part of Speech: postposition   
> Lemma:          を   
> Reading:        ヲ  
> Pronunciation:  ヲ   
>    
> Word:           使う   
> Part of Speech: verb   
> Lemma:          使う   
> Reading:        ツカウ   
> Pronunciation:  ツカウ   
>    
> Word:           こと   
> Part of Speech: noun   
> Lemma:          こと   
> Reading:        コト   
> Pronunciation:  コト   
>    
> Word:           が   
> Part of Speech: postposition   
> Lemma:          が  
> Reading:        ガ   
> Pronunciation:  ガ   
>    
> Word:           よく   
> Part of Speech: adverb   
> Lemma:          よく   
> Reading:        ヨク   
> Pronunciation:  ヨク   
> 
> Word:           あります   
> Part of Speech: verb   
> Lemma:          ある  
> Reading:        アリマス   
> Pronunciation:  アリマス   
>      
> Word:           。   
> Part of Speech: symbol   
> Lemma:          。   
> Reading:        。   
> Pronunciation:  。   

