# loop

``` c
void loop()
```
```LUA
function loop()
```

loop is a function that is called once every frame so normally 60 times per second.
However you cant draw in it, because the function is executed after the draw on screen. To draw for example a printS you have to use vblank.
