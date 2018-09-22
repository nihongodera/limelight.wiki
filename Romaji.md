#### Contents
  - [About](#about)
  - [Usage](#usage)
  - [Configuration](#configuration)

#### About
The Romaji plugin converts words from Japanese letters to romaji (English letters).  Currently, four different styles of romaji are supported: Traditional Hepburn, Modified Hepburn, Nihono-Shiki, and Kunrei-Shiki.    
    
Example:       
<ruby>翔太<rt>しょうた</rt></ruby>はお<ruby>婆<rt>ばあ</rt></ruby>さんと<ruby>群馬<rt>ぐんま</rt></ruby>に<ruby>行<rt>い</rt></ruby>って、いっぱい<ruby>抹茶<rt>まっちゃ</rt></ruby>を<ruby>飲<rt>の</rt></ruby>みました。  
  - [Traditional Hepburn](https://en.wikipedia.org/wiki/Hepburn_romanization): Shōta wa obaasan to Gumma ni itte, ippai matcha wo nomimashita.
  - [Modified Hepburn](https://en.wikipedia.org/wiki/Hepburn_romanization): Shōta wa obāsan to Gunma ni itte, ippai matcha o nomimashita.
  - [Nihono-Shiki](https://en.wikipedia.org/wiki/Nihon-shiki_romanization): Syôta ha obâsan to Gunma ni itte, ippai mattya wo nomimasita.
  - [Kunrei-Shiki](https://en.wikipedia.org/wiki/Kunrei-shiki_romanization): Syôta wa obâsan to Gunma ni itte, ippai mattya o nomimasita.   
  - [Wāpuro](https://en.wikipedia.org/wiki/W%C4%81puro_r%C5%8Dmaji): Shouta ha obaasan to Gunma ni itte, ippai maccha wo nomimashita.

Styles can be set in the [configuration](#configuration) file.

#### Usage
Romaji can be accessed for the entire text using the the LimelightResults object and romaji for individual words can be retrieved from the LimelightWord object.  Both objects use the romaji() method to access romaji.  

___
Get romaji for the entire text using the [romaji()](https://github.com/nihongodera/limelight/wiki/LimelightResults#romaji) method.
```php
$results = $limelight->parse('ライムの果実はレモンに似ています。');

$romaji = $results->romaji();

// [
//   'raimu',
//   'no',
//   'kajitsu',
//   'wa',
//   'remon',
//   'ni',
//   'niteimasu',
//   '.'
```

___
Use the [string()](https://github.com/nihongodera/limelight/wiki/LimelightResults#string) method to build string of all romaji in the text.
```php
$results = $limelight->parse('ライムの果実はレモンに似ています。');

$romaji = $results->string('romaji', ' ');

// 'raimu no kajitsu wa remon ni niteimasu.'
```

___

Get romaji for a single word with the [romaji()](https://github.com/nihongodera/limelight/wiki/LimelightWord#romaji) method.
```php
$results = $limelight->parse('ライムの果実はレモンに似ています。');

$romaji = $results->pull(2)->romaji();

// 'kajitsu'
```

#### Configuration
By default, Modified Hepburn style is used, but this can be changed in the config.php file.   
   
Default configuration:
```php
'Romaji' => [
    'style' => 'hepburn_modified'
]
```
Style values are as follows:
  - Modified Hepburn: 'hepburn_modified'
  - Traditional Hepburn: 'hepburn_traditional'
  - Nihon-Shiki: 'nihon_shiki'
  - Kunrei-Shiki: 'kunrei_shiki'
  - Wāpuro: 'wapuro'