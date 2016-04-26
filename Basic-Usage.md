#### Contents
  - [Parse Text](#parse-text)
  - [Get Results](#get-results)

#### Parse Text
Make a new instance of Limelight\Limelight.  Limelight takes no arguments.
```php
$limelight = new Limelight();
```

Use the parse() method on the Limelight object to parse Japanese text.
```php
$results = $limelight->parse('庭でライムを育てています。');
```
The returned object is an instance of [Limelight\Classes\LimelightResults](https://github.com/nihongodera/limelight/wiki/LimelightResults).

#### Get Results
Get results for the entire text using methods available on [LimelightResults](https://github.com/nihongodera/limelight/wiki/LimelightResults).
```php
$results = $limelight->parse('庭でライムを育てています。');

echo 'Words: ' . $results->string('word') . "\n";
echo 'Readings: ' . $results->string('reading') . "\n";
echo 'Pronunciations: ' . $results->string('pronunciation') . "\n";
echo 'Lemmas: ' . $results->string('lemma') . "\n";
echo 'Parts of speech: ' . $results->string('partOfSpeech') . "\n";
echo 'Hiragana: ' . $results->toHiragana()->string('word') . "\n";
echo 'Katakana: ' . $results->toKatakana()->string('word') . "\n";
echo 'Romaji: ' . $results->string('romaji', ' ') . "\n";
echo 'Furigana: ' . $results->string('furigana') . "\n";
```
> **Output:**    
> Words: 庭でライムを育てています。   
> Readings: ニワデライムヲソダテテイマス。   
> Pronunciations: ニワデライムヲソダテテイマス。   
> Lemmas: 庭でライムを育てる。   
> Parts of speech: noun postposition noun postposition verb symbol   
> Hiragana: にわでらいむをそだてています。   
> Katakana: ニワデライムヲソダテテイマス。  
> Romaji: niwa de raimu o sodateteimasu.   
> Furigana: <ruby><rb>庭</rb><rp>(</rp><rt>にわ</rt><rp>)</rp></ruby>でライムを<ruby><rb>育</rb><rp>(</rp><rt>そだ</rt><rp>)</rp></ruby>てています。   
       
Alter the collection of words however you like using the library of [collection methods](https://github.com/nihongodera/limelight/wiki/Collection-Methods).
     
Get individual words off the LimelightResults object by using one of several applicable [collection methods](https://github.com/nihongodera/limelight/wiki/Collection-Methods). Use methods available on the returned [LimelightWord](https://github.com/nihongodera/limelight/wiki/LimelightWord) object.
```php
$results = $limelight->parse('庭でライムを育てています。');

$word1 = $results->pull(2);

$word2 = $results->where('word', '庭');

echo $word1->string('romaji') . "\n";

echo $word2->string('furigana') . "\n";
```
> **Output:**  
> raimu   
> <ruby>庭<rt>にわ</rt></ruby>   
   
Methods on the LimelightResults object and the LimelightWord object follow the same conventions, but LimelightResults methods are plural (word**s**()) while LimelightWord methods are singular (word()).
  
Alternatively, loop through all the words on the LimelightResults object.
```php
$results = $limelight->parse('庭でライムを育てています。');

foreach ($results as $word) {
    echo $word->word() . ' is a ' . $word->partOfSpeech() . ' read like ' . $word->reading() . "\n";
}
```
> **Output:**    
> 庭 is a noun read like ニワ   
> で is a postposition read like デ   
> ライム is a noun read like ライム   
> を is a postposition read like ヲ   
> 育てています is a verb read like ソダテテイマス   
> 。 is a symbol read like 。   