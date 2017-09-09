**CLOCK DIV/MULT MOD FOR WHITE WHALE**

this mod allows you to divide and/or multiply the incoming clock (it's possible to do both, so you could multiply by 5 and divide by 3, for instance). it works with any clock - external, internal, `WW.SYNC`. div/mult settings can be set individually per pattern. all clock settings are stored with presets.

**CLOCK SETTINGS**

there is a new page for clock settings, with a button to select it, and an additional button that allows you to start/stop the sequencer. the buttons are located in the top row, next to `meta` and `alt`:

`[ ... | start/stop | clock settings | meta | alt]`

on the clock settings page the bottom 3 rows are:

`[division value 1..16]`  
`[multiplication value 1..16]`  
`[reset setting | ... not used ... | direct mode | tap tempo]`
  
_reset setting_: when enabled it will reset position (and pattern in series) when the sequencer is stopped  
_direct mode_: when enabled it simply follows the incoming clock, div/mult settings are ignored  
_tap tempo_: sets tap tempo or injects glitchy clock  

**HOW IT WORKS**

the sequencer runs on its own internal clock, at the rate determined by dividing/multiplying the incoming clock rate according to the current settings. in addition to tracking the rate it also maintains a proper phase lock at all times. it will remember the rate even if the incoming clock stops (to allow for tap tempo functionality), which means the sequencer will keep on running even if you stop the incoming clock. if you need to stop it just use the start/stop button.

any of the following will be treated as an incoming clock:
- the internal white whale clock controlled by the knob (if nothing is plugged into the clock input)
- an external clock plugged into the clock input
- `WW.SYNC` teletype op
- tap tempo button press

this means if you want to use tap tempo make sure to stop all the clocks by plugging a dummy cable into the clock input, and then tap the desired rate with the tap tempo button. it can also be fun to confuse the clock by using the button in conjunction with other clock sources. when using tap tempo it will use the average of the last 3 taps. for internal or external clock it always uses the last interval without averaging.

in some cases you might prefer the sequencer to follow the external clock directly - this is necessary when using irregular clocks or swing. to do so open the clock settings page and enable the direct mode (bottom row, 2nd button from the right). in this mode div/mult settings are ignored. by default the direct mode is disabled. this setting is also stored with presets.

PHASE LOCK

when in pattern mode the sequencer clock is locked to the incoming clock phase. this means then when you change div/mult settings it will adjust accordingly without any glitches. this makes it very playable - change div/mult as part of your performance!

in series it's more complicated - since you can chain patterns with different lengths and different div/mult settings the phase relationship with the main clock will change on each pattern. as an example, if you just have one pattern with div/mult of 1/1 repeated the phase offset is always 0. but if you add another pattern with div/mult of 1/4 and the length of 1 step, once you play that and then switch to the first pattern it will now be behind the main clock by 1/4 of the full interval. whitewhale will track this accurately, so the phase relationship will be always properly maintained.

there is one exception however, if you change the incoming clock rate significantly sometimes it can shift the phase offset as it settles into the new position. if this happens you have 2 options - either stop the external clock or the sequencer, wait until the appropriate moment and start it again. the reset setting can be helpful here to time the beginning of your pattern or series with the next beat. the reset setting can be enabled on the clock settings page (the leftmost button in the bottom row).

OTHER

the clock output will use divided/multiplied clock, so you can use whitewhale as a clock divider/multiplier for other modules. with this mod it does not use the pulse width of the incoming clock but a short trigger instead.