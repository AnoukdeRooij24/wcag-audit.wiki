## Lighthouse test

Score van de lighthouse accessibility:

![image](https://github.com/user-attachments/assets/3dec0e3b-f4f0-4bd4-ae97-d7f9d6fc122b)

***
### Buttons do not have an accessible name:
![image](https://github.com/user-attachments/assets/23783ccc-5670-4c68-a5dc-94905dcf3034)

De buttons hebben geen naam, waardoor het minder toegankelijk is voor mensen die niet kunnen zien wat er in de button staat.

Dit zou opgelost kunnen worden door:

`<BUTTON NAME="naam"> </BUTTON>`

***
### Image elements do not have [alt] attributes
![image](https://github.com/user-attachments/assets/9169d000-8030-46dd-afdd-e89c3a3380f0)

De afbeeldingen hebben geen alttekst. Hierdoor weten mensen die de afbeelding niet kunnen zien, niet waar de afbeelding over gaat.

Dit zou opgelost kunnen worden door:

`<img src="afbeelding.jpg"   alt=" Vul hier de alt tekst in die beschrijft wat er op de foto gebeurd" width="320" height="420"> `

***
### Links do not have a discernible name
![image](https://github.com/user-attachments/assets/47bf4f79-9b8a-463c-8b8f-f670d7fd8d90)

De links hebben geen naam, daardoor weet de gebruiker die de links niet kan lezen niet waar de link naar toe gaat.

Dit zou opgelost kunnen worden door:

`<a href="https://LINK"> NAAM VAN DE LINK</a>`


 



