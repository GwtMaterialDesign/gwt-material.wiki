### Introduction
Starting version 2.5.0 , we have reworked then Font Installation. Roboto font resources were extracted out from gwt-material project and let the developers apply there designated font resources on the app level - this feature will be comming on 2.5.0 .The benefit for this is gwt-material now removed the font resources (Which becomes lightweight) and developers can use any font resources instead of roboto. 

### Installation
1. Prepare any Font Resources Files (.ttf, .woff etc) and place it to your webapp/font directory.

<img src="https://i.imgur.com/WFaiVri.png" width="300px" />

2. Create your font.css (i.e [roboto.css](https://gist.github.com/kevzlou7979/decd0ff2c96bcfe43edb642c333ed74e)) and create a reference to your Font Resources Files using `@font-face`.

3. Include the css file on either using `<link href="font/roboto.css" />` into your index.html or using ClientBundle for dynamic injection.


