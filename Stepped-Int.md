Simple integer provider that allows snapping to nearest step value. 

When sealed agreement is finalized into a regular agreement - value from a SteppedInt will be chosen at random (within min-max bounds) and rounded up to a step, but not larger than a max value.

---

Given the **SteppedInt** [__min = 2, max = 14, step = 4__] 
- if random value chosen to be **9** - it will be rounded to **12** as it is the next "step" from 8. 
- if random value chosen to be **13** - it will be rounded to **16** as it is the next "step" from 12. **BUT** it is then clamped to the _max_ value and we get **14** as the result.

Possible values for the example above would be: [4, 8, 12, 14].

---

### Example json
```json
{
  "min": 2,
  "max": 14,
  "step": 4
}
```
_step_ is optional. If omitted - it is defaulted to **1**.
