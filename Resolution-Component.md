* Allow for scrubbing
* highlight conflicts
* provide movement overview

I/O From Server:

* Detailed run-time information

I/O To Server:

* N/A

### Commands (Remove)

I want to support common mass-battle tactics.

Include:

* Movement
* Formation modification
* Charge
* Ranged Attack
* Brace
* Disengage, special reposition

#### Movement

Speed is continuous between 0 and a units max velocity.
It is chosen manually or by placment restrictions.
Short term fatigue, like a heat-gauge, forces a penalty on overexertion.

Movement consists of:

* Marching - Straight line or arc
* Reposition - Straight line in any direction, slow
* Wheel - Change frontage faster than rotation but requires more room, one corner is fixed
* Rotation - rotate about center, slower, but takes less room than wheel
* Charging - has to have some level of adaption
  * Choose unit in charge cone? Like hurricane cone
  * Re-targeting with basic rules

Turn angle calculations:

```
R = turn radius from center
D = distance from center to edge
V_1 = outer edge speed
V_2 = inner edge speed
V_1, V_2 >= 0, except when rotating, restricts mobility, too complicated otherwise
V_1, V_2 <= V_max
V_1 - V_2 <= V_shear, turning is slower than a straight line
V_1 - V_2 = turn shear, similar/related to turning radius
V = (V_1 + V_2)/2
R(V_1^-1 - V_2^-1) = D(V_1^-1 + V_2^-1)
```

#### Overrides

Overrides occur when a unit experiences unexpected behavior.
It creates simple unit autonomy.

Overrides occur when:

* Enemy charges
  * Brace, shoot?
  * Counter charge
  * Fallback, shoot?
* Enemy disengages
  * Hold
  * Follow