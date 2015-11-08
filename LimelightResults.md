### Contents
  - [General](#general)   
  - [Basic Methods](#basic-methods)   
  - [Conversion Methods](#conversion-methods)   

### General
The LimelightResults object contains an array of Limelight\Classes\LimelightWord objects which hold all the information gained from the parse. LimelightResults contains methods to get parse information about the entire text while LimelightWord objects have methods to get information about individual words. Reflecting this usage, methods on LimelightResults are plural and LimelightWord methods are singular.  
   
All examples in this section will use the following text.
```php
$results = $limelight->parse('メキシコ料理ではライムを使うことがよくあります。');
```
### Basic Methods
All methods follow the same general syntax.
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

Get text words.
```php
echo $results->words();
```
> **Output:** メキシコ料理ではライムを使うことがよくあります。  

___
  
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
  
Get text pronunciations. Output is similar to readings, but long vowels are indicated by 'ー'.
```php
echo $results->pronunciations(true);
```
> **Output:** メキシコ リョーリ デ ワ ライム ヲ ツカウ コト ガ ヨク アリマス。    

___
  
Get text lemmas (dictionary forms).
```php
echo $results->lemmas();
```
> **Output:** メキシコ料理ではライムを使うことがよくある。

___
  
Get text parts of speech. Spaces will appear between words by default. (Note that the method is called part**s**OfSpeech() rather than the awkward partOfSpeechs.)  
```php
echo $results->partsOfSpeech(true, '|');
```
> **Output:** proper noun|noun|postposition|postposition|noun|postposition|verb|noun|postposition|adverb|verb|symbol    

### Conversion Methods
Conversion methods can be used before the above properties to convert items to hiragana, katakana, furigana, or romanji.  Furigana and romanji conversion is performed by plugins. These plugins are activated by default, but if they have been deleted or un-registered in config.php, the conversion will fail.  
   
All methods take no arguments.  
___

Convert text to hiragana.

```php
echo $results->toHiragana()->readings();
```
> **Output:** めきしこりょうりではらいむをつかうことがよくあります。    

___

Convert text to katakana.

```php
echo $results->toKatakana()->words();
```
> **Output:** メキシコリョウリデハライムヲツカウコトガヨクアリマス。    

___

Convert text to furigana.

```php
echo $results->toFurigana()->words();
```
> **Output:** メキシコ<ruby>料理<rt>りょうり</rt></ruby>ではライムを<ruby>使<rt>つか</rt></ruby>うことがよくあります。    

___

Convert text to romanji.

```php
echo $results->toRomanji()->words();
```
> **Output:** Mekishiko ryōri de wa raimu o tsukau koto ga yoku arimasu.
