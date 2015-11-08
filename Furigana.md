#### Contents
  - [About](#about)
  - [Usage](#usage)
  - [Configuration](#configuration)

#### About
Furigana makes reading Japanese easier by putting small kana letters above kanji. The Furigana plugin builds furigana for each word made by Limelight.  By default, furigana is made using the HTML5 ruby tag.  However, for users who wish to do something different, tags can be configured in config.php.

#### Usage
Furigana can be accessed for the entire text using the the LimelightResults object and furigana for individual words can be retrieved from the LimelightWord object.  Both objects use the toFurigana() method to access furigana.  

___
Get furigana for the entire text using the toFurigana() method.
```php
$results = $limelight->parse('ライムは、柑橘類の一種です。');

echo $results->toFurigana()->words();
```
> **Output:** ライムは、<ruby>柑橘類<rt>かんきつるい</rt></ruby>の<ruby>一種<rt>いちしゅ</rt></ruby>です。
  
___

Get furigana for a single word.
```php
$results = $limelight->parse('ライムは、柑橘類の一種です。');

$word = $results->findIndex(3);

echo $word->toFurigana()->word();
```
> **Output:** <ruby>柑橘類<rt>かんきつるい</rt></ruby>

#### Configuration
The furigana plugin uses HTML5 ruby wrappers to generate furigana. However, if you wish to use your own implementation, wrappers can be configured in the config.php file.  
  
The default configuration looks like this:
```php
'Furigana' => [
    'furigana_wrapper' => '<rt>{{}}</rt>',
    'kanji_furigana_wrapper' => '<ruby>{{}}</ruby>',
    'kanji_wrapper' => '',
    'word_wrapper' => '',
]
```
Double curly braces act as place holders between opening and closing tags.  
  
Tags are applied in the following order:

`<word_wrapper><kanji_furigana_wrapper><kanji_wrapper>`**kanji**`</kanji_wrapper><furigana_wrapper>`**furigana**`</furigana_wrapper></kanji_furigana_wrapper>`**other characters**`</word_wrapper>`
