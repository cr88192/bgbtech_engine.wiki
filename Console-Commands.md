Console is accessed via ALT+~. The console will render a translucent background when it is active, and will be fully transparent when it is not.

Commands:
* invul: Toggle invulnerability
* notarget: Toggle notarget
* noclip: No clipping (player can fly and move through stuff)
* give _x_: give a weapon or item
* give all: give all weapons and items
* map _mapname_: load a given map.
* fastmp: quickly regenerate MP.
* exec _script_: execute a console-script file
* ...

Alternately:
* _cvarname_: display contents of a cvar
* _cvarname_ _value_: assign a value to a cvar

* ; _scriptexpr_ : evaluate a BGBScript expression
* ...

Within console-script files:
 eval {
   _code_
 }

evaluate a block of script code.
