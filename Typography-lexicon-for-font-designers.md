&#91;&nbsp; _Designing fonts_  &nbsp;&#93;&#91;&nbsp; [[Coding fontsl](/martindubenet/wed-dev-design/wiki/css-•-Typography-and-fonts)  &nbsp;&#93;

# Lexicon

> **©** The following datagrid contents are extracted from _[Google Fonts Knowledge](https://fonts.google.com/knowledge)_.

|Commun terms | Height ascenders VS descenders | Letter details
|:---:|:---:|:---:|
| ![Commun terms](https://fonts.gstatic.com/s/img/knowledge/modules/introducing_type/lessons/an_overview_of_latin_type_anatomy/images/an_overview_of_latin_type_anatomy_1_439626857.svg) | ![Height ascenders VS descenders](https://fonts.gstatic.com/s/img/knowledge/modules/introducing_type/lessons/an_overview_of_latin_type_anatomy/images/an_overview_of_latin_type_anatomy_2_439626857.svg) | ![Letter details](https://fonts.gstatic.com/s/img/knowledge/modules/introducing_type/lessons/an_overview_of_latin_type_anatomy/images/thumbnail_439626857.svg)

| [Diacritics (_accents_)](https://fonts.google.com/knowledge/glossary/diacritic_accent_marks) | [Apostrophes](https://fonts.google.com/knowledge/introducing_type/exploring_punctuation#apostrophes) VS [Hyphen](https://fonts.google.com/knowledge/introducing_type/exploring_punctuation#dashes) VS [Quotes](https://fonts.google.com/knowledge/introducing_type/exploring_punctuation#quotation-marks) | [Material Symbols](https://fonts.google.com/knowledge/glossary/material_symbols) |
|:---:|:---:|:---:|
| ![Diacritics](https://fonts.gstatic.com/s/img/knowledge/glossary/terms/diacritic_accent_marks/images/thumbnail_411126311.svg) | ![Apostrophes VS Hyphen VS Quotes](https://fonts.gstatic.com/s/img/knowledge/modules/introducing_type/lessons/exploring_punctuation/images/thumbnail_411126311.svg) | ![Material Symbols](https://fonts.gstatic.com/s/img/knowledge/glossary/terms/material_symbols/images/thumbnail_462178341.svg)

> More _**Goole Fonts**_ knowledges are available on their website: « [`—` _em dash unit_](https://fonts.google.com/knowledge/glossary/em) », « [dash VS hephem](https://fonts.google.com/knowledge/introducing_type/exploring_punctuation#dashes) « [_Latin type anatomy_](https://fonts.google.com/knowledge/introducing_type/an_overview_of_latin_type_anatomy) », « [_Exploring typeface weights_](https://fonts.google.com/knowledge/choosing_type/exploring_typefaces_with_multiple_weights_or_grades) », « [_Punctuation_](https://fonts.google.com/knowledge/introducing_type/exploring_punctuation) », « [_Typographic classifications_](https://fonts.google.com/knowledge/introducing_type/making_sense_of_typographic_classifications) », « [_Diacritics_](https://fonts.google.com/knowledge/glossary/diacritic_accent_marks) », « [_Blurry halation_](https://fonts.google.com/knowledge/choosing_type/exploring_typefaces_with_multiple_weights_or_grades#using-weights-or-grades-for-readability) », « [_Variable fonts_](https://fonts.google.com/knowledge/using_variable_fonts_on_the_web) ».
>
> Also the new [_Material Symbols_](https://fonts.google.com/knowledge/glossary/material_symbols) that we can adjust with **variables** are available from « [fonts.google.com/icons](https://fonts.google.com/icons?icon.set=Material+Symbols) ».

&nbsp;

## CSS properties for fonts

![4x Technical typography spacing references](https://i.ibb.co/vCJbXWD2/Typography-spacing-lexicon.png)

| Reference | CSS property | English printing terms | French printing terms
| :---: | :--- | :--- | :---
| **A**| `line-height` | Leading | L'interligne
| **B**| `font-size` | Font size | Le corps du charactères
| **C**| `vertical-align` | Baseline shift | La ligne de base
| **D**| `letter-spacing` | Tracking<br/>Kerning | Le crénage
|| `margin-bottom` | Buttom gutter | Justification de paragraphe
|| `text-align: left/right`<br>`flex-direction: flex-start/flex-end`<br>`justify-content: flex-start/flex-end` | Left or Right justified. | Justifié à gauche ou à droite.
|| `font-weight` | Weight | Le poids
|| `style` | Slant | L'inclinaison
||| Width | La chasse

### What is `em` !?
![1em typography reference](https://i.ibb.co/W4hQs6mD/1em-typography-reference.png)<br/>
This is a relative length unit that dynamically adapts to the font size. A value in `em` is relative to the width of the capital letter `M` in the assigned font family.

#### Differentiating `rem` from `em`
While the `em` size value is based on the last `font-size` value inherited from its parent, the [**`rem`** (_**R**elative em_)](https://www.sitepoint.com/understanding-and-using-rem-units-in-css/) value is relative to the base font size value assigned to the root `<body>` tag of an HTML document. The latter offers the advantage of not being affected by the laborious cascade of complex stylesheets, thus providing better adherence to original approved mockups.


## Other References
1. _**Microsoft**_ offers a complete [Typography documentation](https://learn.microsoft.com/en-us/typography/).
1. « _[Typography crash course | graphic design tutorial](https://www.youtube.com/watch?v=XD1y4Lf8DwE)_ » by @Daria
   > [![Thumbnail](https://img.youtube.com/vi/XD1y4Lf8DwE/0.jpg)](https://www.youtube.com/watch?v=XD1y4Lf8DwE)




&nbsp;

# My Fonts

## Great web fonts for

&nbsp;

### Accessibility   [⌝](https://fonts.google.com/share?selection.family=Atkinson%20Hyperlegible%7CLexend:wght@100;200;400;700)
> [Atkinson Hyperlegible](https://fonts.google.com/specimen/Atkinson+Hyperlegible) —
> [Lexend](https://fonts.google.com/specimen/Lexend)

### Front-end

> * `*` _Universal native OS fonts, supported in ALL 3 major Operating Systems._
> * _Ratings on a score from_ `0 > 5` _stars._ ☆☆☆☆☆
> * _All listed fonts supports latin punctuations.<br>French test string:_ `ÀÇçà haÏïtmMon-—l’éÉcoledDeGgarçon {(0>1<9)&(0123456789)}`)

| Name/Link | Serif | Readybility | Letters | Datasheets | <span title="Quantity of available font-weight">[Weights](https://fonts.google.com/knowledge/glossary/weight)</span> | <span title="Already embeded within Figma app">[Figma](https://www.figma.com/google-fonts/)</span> | Comment
| :--- | :---:| :---: | :---: | :---: | :---: | :---: | :---
| Arial* |🛑| 5 | 4 | 5 ||| Common but always great. 
| Consolas (OS Windows) |🛑| 5 | 3 | 5 ||| Perfect for digits and `<code>`. 
| [Fraunces](https://fonts.google.com/specimen/Fraunces) |✅| 4 | 5 | 2 |x9|| New-York style. Good heading `<h*>`.
| [IBM Plex Sans](https://fonts.google.com/specimen/IBM+Plex+Sans) |🛑| 4 | 4 | 4 |x7||
| [Inter](https://fonts.google.com/specimen/Inter) |🛑| 5 | 5 | 5 |x9|| Gemini: _The «Inter» font is one of the most popular and widely used fonts in Google Font's catalog._
| [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) |🛑| 4 | 2 | 5 |x8|| Perfect for digits and `<code>`.
| [Josefin Sans](https://fonts.google.com/specimen/Josefin+Sans) |🛑| ? | ? | ? |x7|✅| Heavy, medium width, elegant, geometric, vintage typeface meant to be used at larger sizes.
| [Kantumruy Pro](https://fonts.google.com/specimen/Kantumruy+Pro)|🛑| 5 | 4 | 3 |x7|| Stylish, more spaced and lightend then _Open Sans_.
| [Lato](https://fonts.google.com/specimen/Lato) |🛑| ? | ? | ? |x5|✅| Medium width, supports 100+ Latin-based languages.
| [Lexend](https://fonts.google.com/specimen/Lexend) |🛑| 5 | 5 | 5 |x9|| Proven UX
| [Lora](https://fonts.google.com/specimen/Lora) |✅| ? | ? | ? |x4|✅| Well balanced, roots in calligraphy.
| [Noto Sans](https://fonts.google.com/specimen/Noto+Sans) |🛑| 4 | 5 | 4 |x9|| Great reading. Good for body `<p>`.
| [Outfit](https://fonts.google.com/specimen/Outfit) |🛑| 5 | 5 | 5 |x9|| Airy line-height. Rounded shapes. Elegant whit a `font-weight: 300` for body `<p>`.
| [Montserrat](https://fonts.google.com/specimen/Montserrat) |🛑| ? | ? | ? |x9|✅| Heavy, large width.
| [Nunito](https://fonts.google.com/specimen/Nunito) |🛑| ? | ? | ? |x8|✅| Rounded, medium width.
| [Open Sans](https://fonts.google.com/specimen/Open+Sans) |🛑| ? | ? | ? |x6|✅| Heavy, medium width. Optimized for print, web, and mobile.
| [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) |🛑| 5 | 3 | 5 |x7|| Bulky line-height. Rouded shape.
| [Raleway](https://fonts.google.com/specimen/Raleway) |🛑| ? | ? | ? |x9|✅| Elegant, medium width.
| [Roboto](https://fonts.google.com/specimen/Roboto) |🛑| 5 | 5 | 4 |x9|✅| _**⚠Burned!**_ Used everywhere since MATERIAL librairy exist.
| [Space Mono](https://fonts.google.com/specimen/Space+Mono) |🛑| 5 | 4 | 5 ||| Airy rounded shapes. Great for digits and `<code>`.
| [Source Sans](https://fonts.adobe.com/fonts/source-sans) |🛑| ? | ? | ? ||✅| Adobes first open source typeface.
| Trebuchet MS* |🛑| 4 | 5 | 3 ||| Common but always great.
| [Ubuntu](https://fonts.google.com/specimen/Ubuntu) |🛑| ? | ? | ? ||✅| Heavy, large width.
| Verdana* |🛑| 5 | 1 | 5 ||| Created especially for Spreadsheet column/row readability


#### Readability

##### Width related styles

###### Wide  [⌝](https://fonts.google.com/share?selection.family=Lexend%20Exa:wght@200;400;700%7CLexend%20Giga:wght@200;400;700%7CMontserrat:wght@200;400;700)
> [Lexend Exa](https://fonts.google.com/specimen/Lexend+Exa) —
> [Lexend Giga](https://fonts.google.com/specimen/Lexend+Giga) —
> [Montserrat](https://fonts.google.com/specimen/Montserrat) —
> Verdana

###### Narrow
> [Abel](https://fonts.google.com/specimen/Abel) —
> [Antonio](https://fonts.google.com/specimen/Antonio)

##### Serif classic styles
> "Courrier New" —
> [Google Sans Code](https://fonts.google.com/specimen/Google+Sans+Code?)
> [EB Garamond](https://fonts.google.com/specimen/EB+Garamond) —
> [Libre Baskerville](https://fonts.google.com/specimen/Libre+Baskerville) —
> [Patua One](https://fonts.google.com/specimen/Patua+One) —
> Georgia —
> "Times New Roman"

##### Sans-Serif classic styles
> Arial —
> [Consolas](https://learn.microsoft.com/en-us/typography/font-list/consolas) (_Microsoft_ [$](https://www.myfonts.com/collections/consolas-font-microsoft-corporation)) —
> Helvetica ( $) —
> Verdana


#### Style

##### Cartoon dialogs (_Bandes dessinées_)   [⌝](https://fonts.google.com/share?selection.family=Bangers%7CBevan:ital@0;1%7CLuckiest%20Guy%7CMarhey)
> [Bangers](https://fonts.google.com/specimen/Bangers) —
> [Bevan](https://fonts.google.com/specimen/Bevan) —
> [Luckiest Guy](https://fonts.google.com/specimen/Luckiest+Guy) —
> [Marhey](https://fonts.google.com/specimen/Marhey)

##### Disco
> [Monoton](https://fonts.google.com/specimen/Monoton)

##### Human hand

###### Handdrawn (_manuscrit_)
> [Rubik Dirt](https://fonts.google.com/specimen/Rubik+Dirt)
#### Handwritten
> [Amatic SC](https://fonts.google.com/specimen/Amatic+SC) —
> [Meddon](https://fonts.google.com/specimen/Meddon)

##### Rustic military
> [Stardos Stencil](https://fonts.google.com/specimen/Stardos+Stencil)

##### Rounded Serif
> [Comfortaa](https://fonts.google.com/specimen/Comfortaa) —
> [Corben](https://fonts.google.com/specimen/Corben) —
> [Coustard](https://fonts.google.com/specimen/Coustard)


##### Technology
###### Terminals     [⌝](https://fonts.google.com/share?selection.family=Bungee%7CCoda:wght@400;800%7CElectrolize%7CLexend:wght@100;200;400;700%7COswald:wght@200;400;700%7CQuantico:wght@400;700%7CRoboto:wght@100;300;400;700)
> [Bungee](https://fonts.google.com/specimen/Bungee) —
> [Coda](https://fonts.google.com/specimen/Coda) —
> [Electrolize](https://fonts.google.com/specimen/Electrolize) —
> [Oswald](https://fonts.google.com/specimen/Oswald) —
> [Quantico](https://fonts.google.com/specimen/Quantico)

###### Computer pixels    &nbsp;[⌝](https://fonts.google.com/share?selection.family=Monofett%7CSilkscreen)
> [Monofett](https://fonts.google.com/specimen/Monofett) —
> [Silkscreen](https://fonts.google.com/specimen/Silkscreen)

##### Vintage typewriter
> Courrier New (_css =_ `"Courrier New"`) —
> [Google Sans Code](https://fonts.google.com/specimen/Google+Sans+Code?)
> [Cutive Mono](https://fonts.google.com/specimen/Cutive+Mono)

##### Event related
1. ~Spring flowers~ —
1. Scary Halloween
   > [Creepster](https://fonts.google.com/specimen/Creepster)
1. ~Snowy Xmast Winter~

&nbsp;

# OS safe fonts
The following fonts are safe to use across **ALL Operation Systems** (_without loading them_) : Android, iOS, Linux, macOS and Windows.

> `"Andale Mono"` —
> `Arial` —
> `"Courrier New"` —
> `Georgia` —
> `Impact` —
> `"Times New Roman"` —
> `"Trebuchet MS"` —
> `Verdana`



&nbsp;

&nbsp;