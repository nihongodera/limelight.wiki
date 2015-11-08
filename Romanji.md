#### Contents
  - [About](#about)
  - [Usage](#usage)
  - [Configuration](#configuration)

#### About
The Romanji plugin converts words from Japanese letters to romanji (English letters).  Currently, four different styles of romanji are supported: Traditional Hepburn, Modified Hepburn, Nihono-Shiki, and Kunrei-Shiki.    
    
Example:       
<ruby>翔太<rt>しょうた</rt></ruby>はお<ruby>婆<rt>ばあ</rt></ruby>さんと<ruby>群馬<rt>ぐんま</rt></ruby>に<ruby>行<rt>い</rt></ruby>って、いっぱい<ruby>抹茶<rt>まっちゃ</rt></ruby>を<ruby>飲<rt>の</rt></ruby>みました。  
  - [Traditional Hepburn](https://en.wikipedia.org/wiki/Hepburn_romanization): Shōta wa obaasan to Gumma ni itte, ippai matcha wo nomimashita.
  - [Modified Hepburn](https://en.wikipedia.org/wiki/Hepburn_romanization): Shōta wa obāsan to Gunma ni itte, ippai matcha o nomimashita.
  - [Nihono-Shiki](https://en.wikipedia.org/wiki/Nihon-shiki_romanization): Syôta ha obâsan to Gunma ni itte, ippai mattya wo nomimasita.
  - [Kunrei-Shiki](https://en.wikipedia.org/wiki/Kunrei-shiki_romanization): Syôta wa obâsan to Gunma ni itte, ippai mattya o nomimasita.   

Styles can be set in the [configuration](#configuration) file.

#### Usage
Romanji can be accessed for the entire text using the the LimelightResults object and romanji for individual words can be retrieved from the LimelightWord object.  Both objects use the toRomanji() method to access romanji.  

___
Get romanji for the entire text using the toRomanji() method.
```php
$results = $limelight->parse('ライムの果実はレモンに似ています。');

echo $results->toRomanji()->words();
```
> **Output:** Raimu no kajitsu wa remon ni niteimasu.
  
___

Get romanji for a single word.
```php
$results = $limelight->parse('ライムの果実はレモンに似ています。');

$word = $results->findIndex(2);

echo $word->toRomanji()->word();
```
> **Output:** kajitsu

#### Configuration
By default, Modified Hepburn style is used, but this can be changed in the config.php file.   
   
Default configuration:
```php
'Romanji' => [
    'style' => 'hepburn_modified'
]
```
Style values are as follows:
  - Modified Hepburn: 'hepburn_modified'
  - Traditional Hepburn: 'hepburn_traditional'
  - Nihon-Shiki: 'nihon_shiki'
  - Kunrei-Shiki: 'kunrei_shiki'