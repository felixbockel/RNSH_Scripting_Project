# Segmentation methodology

## Chestwall

After image enhancement, chestwall location is estimated from the grey-value intensity profile. The report describes use of the global maximum for relatively clear images.

Where bolus produces a stronger peak than the chestwall, the second maximum may correspond to the chestwall. Dynamic delivery, EDW/Yaw effects and MLC movement can increase noise and reduce contrast, making segmentation more difficult.

## Breast tissue

An initial grey-value threshold method was found to be unstable because grey values varied between image frames. The report describes a field-edge method in which the breast-tissue boundary is estimated from the intersection between a line associated with the field-edge peak and the slope of the grey-value intensity profile.

Breast tissue is treated as a secondary motion source when the chestwall is obscured.

## SCF orientation

The report states that SCF images are rotated by 90 degrees because the chestwall orientation differs from that in whole-breast images. This allows the same general segmentation approach to be applied.

## Failed segmentation

The described output matrices use NaN values where segmentation fails. The report notes that low-MU fields may not show a sufficiently distinct chestwall peak, and no definitive improvement was documented for that case.

## Interpretation

The methodology is an intensity-profile and image-processing approach developed for the specific commissioning context. It should not be interpreted as a universally robust segmentation algorithm or as a clinically validated substitute for other motion-monitoring systems.
