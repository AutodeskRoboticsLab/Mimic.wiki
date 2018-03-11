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

<details><summary>_get_reconciled_rotation_value(robot, axis, rotation_axis, current_frame)</summary>
<p>  

    Determines the proper rotation value of an axis at the desired frame by comparing the evaluation to the closest keyframed value.
    
    :param robot: string; name of a selected robot being operated on  
    :param axis: int; number of the axis being evaluated  
    :param rotation_axis: string; axis that specified axis rotates about  
    :param current_frame: int; frame that is currently being evaluated  
    :return keyed_val: float; correct value of the axis in question  
    :return flip: bool; boolean signaling whether or not the axis evaluation needs to be flipped
</p>
</details>