**Testbeds: TB_Dialogue**

Supported elements for the dialogue system:

---
# Dialogue Tree

Dialogue trees can be created from util functions by searching for:
'Make Dialogue'
There are many functions that cover different cases

You can also create Blueprint assets that derive from XDialogue
and construct those and pass those as dialogue objects

If you're creating a dialogue from WITHIN a dialogue BP child asset:
Override the BuildTree() function and

**Call CreateSequentialDialogue()**

This is by far the easiest way to create dialogue

Or manually setup a dialogue tree by setting the root page and appending
new pages to it

From the root page, call SetNextPage() and build a chain of pages




---
# Dialogue Content
---
## Tags

Tags change the style of the text.  
Font styles are stored in a table called 'FontStyleTable'

```sh
<Default>This is default text</> <KeywordA>this is fancy text</>
```
![FancyText](https://user-images.githubusercontent.com/18003946/209225340-dea70155-7e52-4ca4-98cd-94bd0a482e2a.png)



---
## Brackets

*Pauses* - Used to add delays in text scrolling
Add a variable number of dots to adjust the delay length
```sh
[...] - one . is defined as 0.25 seconds
[1.0] - Pauses for 1.0 seconds
```




---

*Parameters* - Used to pass generic string tag-like data into blueprint
```sh
[Jump]
[Sound=Pop_01]
[Anim=HappyReact_01]
```


Speed - Modulate the speed of the following characters, use <> angled brackets to denote speed changes
```sh
<1.5> - This dialogue plays out at 1.5x the base speed, ignoring any other speed modifications
<*1.5> - (Unimplemented) This dialogue plays at the character's base speed, multiplied by this number
```





---
# Implementation Notes:

**Base Typing Speed** is defined in terms of characters per second. Currently defined at 60  
**Character Typing Speed** is defined as relative to Base Typing Speed, value of 1.0 results in text playing out at Base Typing Speed  
**Page Speed** defaults to Character Typing Speed, but can be overridden

Speed changes modify the DialogueToken's duration parameter to change the playback rate





---
# TODOs(ideas):

## Implementation Ideas:
It would probably be good to make sure that we can append dialogue objects together
Also making the API clearer for creating dialogue from within XDialogue objects through BuildTree()

## Content Ideas
Voice - Change the character/quality of the following voice lines( ex. Voice=Angry )

FX - Play FX

Can't Skip - Make a tag that wouldn't prevent player from skipping past if it triggers a special event.

Have voice audio modulate the rate of text playback

Camera Controls
