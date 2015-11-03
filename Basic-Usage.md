# Basic Usage

## 1. Initialize Limelight
Make a new instance of Limelight\Limelight.
```php
$limelight = new Limelight();
```

## 2. Parse
Use the parse() method on the Limelight object to parse Japanese text.
```php
$results = $limelight->parse('ライムが好きだけどライム色はちょっと変だと思います。');
```
The returned object is an instance of Limelight\Classes\LimelightResults.

## 3. Using LimelightResults
The LimelightResults object contains an array of Limelight\Classes\LimelightWord objects which hold all the information gained from the parse.  
  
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
## 4. Using LimelightWord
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