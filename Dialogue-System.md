**Testbeds: TB_Dialogue**

Supported elements for the dialogue system:

---
# Tags
```sh
<Default>This is default text</> <KeywordA>this is fancy text</>
```
![FancyText](https://user-images.githubusercontent.com/18003946/209225340-dea70155-7e52-4ca4-98cd-94bd0a482e2a.png)



---
# Brackets

*Pauses* - Used to add delays in text scrolling
Add a variable number of dots to adjust the delay length
```sh
[...]
```
I want to add a feature in the future to specify how many seconds to delay for
[1.0] or something

---

*Parameters* - Used to pass generic string tag-like data into blueprint
```sh
[Jump]
[Sound=Pop_01]
[Anim=HappyReact_01]
```

---
# TODOs(ideas):

Speed - Modulate the speed of the following characters
   - Speed has some potential syntax conflicts with the pause as a number, example being: 
   [1.5], does this mean pause for 1.5 seconds? Or modulate speed by 1.5x?

Voice - Change the character/quality of the following voice lines( ex. Voice=Angry )

FX - Play FX
