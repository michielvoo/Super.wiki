The Super Nintendo hardware supports windowing, a way to mask backgrounds and sprites. Windows are configured in `WIN1L`, `WIN1R`, `WIN2L` and `WIN2R`, which set pixel position of the left and right side of window 1 and window 2 respectively. 

For each individual background layer one or both windows can be selected and set to mask inside our outside the defined window area. `W12SEL.0` sets window 1 to mask outside its area, `W12SEL.1` assigns windows 1 to background layer 1. `W12SEL.2` and `W12SEL.3` do the same for window 2 (and background layer 1). The next sets of 4 bits in `W12SEL` and `W34SEL` cover corresponding settings for background layers 2, 3 and 4. `WOBJSEL` does the same for the sprite layer and for colors.

Both windows can be applied to a background layer. The way background layer 1-4 are masked by combining the areas covered by both windows is set in `WBGLOG.0-1`, `WBGLOG.2-3`, `WBGLOG.4-5` and `WBGLOG.6-7` respectively. For masking the sprite layer with 2 windows `WOBJLOG.0-1` should be set. One of 4 modes can be set:

-   OR: %00
-  AND: %01
-  XOR: %10
- XNOR: %11

To enable masking for any of the four background layers or for the sprite layer set the corresponding bit in `TMW` or `TSW` (in case of a subscreen designation).

To do: color masking settings in `WOBJSEL4-7` and `WOBJLOG.2-3`.
