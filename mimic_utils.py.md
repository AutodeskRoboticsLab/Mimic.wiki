## Functions

<details><summary>_accumulate_rotation(a_in, a_0)</summary>
<p>
Compares current axis value with its previous value to determine if there has been a 360 degree flip in the Axis' evaluation.

e.g. If a_0 = 94 and a_in = -265 instead of -266, this function would output a_out = 95
    
:param a_in: float; current evaluation of axis rotation
:param a_0: float; previous evaluation of axis rotation
:return a_out: float
</p>
</details>