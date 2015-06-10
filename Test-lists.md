## Unauthenticated

1. Check that all main navigation pages load

### Blanket 

1. Make sure **Width** range runs from 1-50. 
    * Success: validation error shows when 51 of higher or <1 is entered.     
    * Failure: site does not accept 1-50.
2. Make sure **Height** range runs from 1-50. 
    * Success: validation error shows when 51 of higher or <1 is entered. 
    * Problem: site does not accept 1-50.
1. Make sure **Colors per Square** range runs from 1-10. 
    * Success: validation error shows when 11 of higher or <1 is entered. 
    * Problem: site does not accept 1-10.

### Color

1. When you pick a color the correct color is put into the hidden input field.
    * Success: hex code number displays in the hidden field.
    * Failure: the wrong hex code number displays in the hidden field.
1. Make sure **Remove** selection removes the correct color. 
    * Success: selection was removed. 
    * Failure: selection remained.
    * Failure: different selection was removed. 

**Richness**, **Yarn weight** will be included in Blanket generation later on.

## Blanket Generation
1. Run a color square pattern and enter **Generate**.
    * Failure: wrong color/s shows in design.
    * Failure: wrong **Richness** in design.
    * Failure: wrong **Yarn Weight** in design.
    * Failure: wrong number of **Colors per Square** than requested when entered **Generate**.
    * Success: pattern runs as entered when entered **Generate**.

## Authenticated
1. Check that all main navigation pages load
