### Initialize Limelight
Make a new instance of Limelight\Limelight.
```php
$limelight = new Limelight();
```

### Parse Text
Use the parse() method on the Limelight object to parse Japanese text.
```php
$results = $limelight->parse('ライムが好きだけどライム色はちょっと変だと思います。');
```
The returned object is an instance of Limelight\Classes\LimelightResults.

### Using LimelightResults
The LimelightResults object contains an array of Limelight\Classes\LimelightWord objects which hold all the information gained from the parse. LimelightResults contains methods to get parse information about the entire text while LimelightWord has methods to get information about individual words. Reflecting this usage, methods on LimelightResults are plural and LimelightWord methods are singular.  
   
All examples in this section will use the following text.
```php
$results = $limelight->parse('メキシコ料理ではライムを使うことがよくあります。');
```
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
    
All methods take an optional spaces parameter that, when true, adds single, half-width spaces between words.
```php
echo $results->readings(true);
```
> **Output:** メキシコ リョウリ デ ハ ライム ヲ ツカウ コト ガ ヨク アリマス。 

___
    
A third optional divider parameter can be used to change the word divider.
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
  
Get text lemmas (dictionary form).
```php
echo $results->lemmas();
```
> **Output:** メキシコ料理ではライムを使うことがよくある。。    

___
  
Get text parts of speech. Spaces will appear between words by default. (Note that the method is called part**s**OfSpeech() rather than the awkward partOfSpeechs.)  
```php
echo $results->partsOfSpeech(true, '|');
```
> **Output:** proper noun|noun|postposition|postposition|noun|postposition|verb|noun|postposition|adverb|verb|symbol    

___
Conversion methods can be used before the above properties to convert items to hiragana, katakana, furigana, or romanji.
___

Convert text to hiragana.

```php
echo $results->toHiragana()->readings();
```
> **Output:** めきしこ りょうり で は らいむ を つかう こと が よく あります。    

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

___
  
Get a single word from the LimelightResults class by index with the getByIndex() method or by the actual word with the getByWord() method.
```php
$results = $limelight->parse('ライムジュース飲もうかな。');

$word1 = $results->getByIndex(0);

$word2 = $results->getByWord('ジュース');

echo 'Word1: ' . $word1->word . ' Word2: ' . $word2->word; // Output: Word1: ライム Word2: ジュース
```
Alternatively, loop through the array of words using the getNext() method.
```php
$results = $limelight->parse('イギリス人のことを ”ライム野郎 （limey）” と呼びます。');

foreach ($results->getNext() as $word) {
    echo $word->partOfSpeech . "\n";
}

// Output
// 
// proper noun
// postposition
// noun
// postposition
// symbol
// noun
// noun
// symbol
// proper noun
// symbol
// symbol
// postposition
// verb
// symbol
```
### 4. Using LimelightWord
LimelightWord objects contain all word information gained from Limelight.  Properties can either be accessed by using the property ($word->reading) or using the property method plus get() ($word->reading()->get()). 
  
Get the word from the LimelightWord object.
```php
// Word is ライム
$word = $wordObject->word; // Output: ライム
// Or
$word = $wordObject->word()->get(); // Output: ライム
```
  
Get the reading of the word from the LimelightWord object.
```php
// Word is 食べます
$reading = $wordObject->reading; // Output: タベマス
// Or
$reading = $wordObject->reading()->get(); // Output: タベマス
```
  
Get the pronunciation of the word from the LimelightWord object.
```php
// Word is 東京
$pronunciation = $wordObject->pronunciation; // Output: トーキョー
// Or
$pronunciation = $wordObject->pronunciation()->get(); // Output: トーキョー
```
  
Get the partOfSpeech of the word from the LimelightWord object.
```php
// Word is 東京
$partOfSpeech = $wordObject->partOfSpeech; // Output: proper noun
// Or
$partOfSpeech = $wordObject->partOfSpeech()->get(); // Output: proper noun
```
  
Convert a property to hiragana with toHiragana().
```php
// Word is 東京
echo $wordObject->reading; // Output: トウキョウ

echo $wordObject->reading()->toHiragana()->get(); // Output: とうきょう
```
  
Convert a property to katakana with toKatakana().
```php
// Word is おいしい
echo $wordObject->word; // Output: おいしい

echo $wordObject->word()->toKatakana()->get(); // Output: オイシイ
```
  
If the Furigana plugin is enabled (default), get the furigana of the word.
```php
// Word is 東京
echo $word->furigana; // Output: <ruby>東京<rt>とうきょう</rt></ruby>
// Or
echo $word->furigana()->get(); // Output: <ruby>東京<rt>とうきょう</rt></ruby>
```
By default, Limelight uses HTML5 ruby tags so in the browser, results will look like this: <ruby>東京<rt>とうきょう</rt></ruby>   
  
If the Romanji plugin is enabled (default), get the romanji of the word.
```php
// Word is 東京
echo $word->romanji; // Output: Tōkyō
// Or
echo $word->romanji()->get(); // Output: Tōkyō
```