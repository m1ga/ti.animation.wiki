_(Android only at the moment)_

## Methods:
Name | Parameter | Info
--- | --- | ---
start()| | Starts an animation from the beginning
pause()|| Pause an animation
resume()|| Resumes an animation from the current point
stop()|| Stops an animation an resets it
addEventListener(String event, Callback function)|Event name as string<br>Callback function| Adds events to the animation view
setFile(String path)|File path as string|Sets the current animation

## Properties:
Name | Parameter | Info
--- | --- | ---
progress|float|Get/set the current progress (in percentage)
loop|boolean|Get/set if the animation should loop
speed|float|Get/set the speed of the animation
duration|float|Get/set the duration of the animation
isPlaying|boolean|Get the animation status

## Events:
Name |  Info
--- |  ---
complete| When the animation is done
update| Fires during the animation