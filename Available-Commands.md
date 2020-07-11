# Single ADC Commands
## wakeup(adc)
### Parameters:
- ADC object

### Returns:
None

### Description:
The wakeup method will send the wakeup command to the ADC.

The wakeup command enables the ADC and allows for other commands to be received.

## sleep(adc)
### Parameters:
- ADC object

### Returns:
None

### Description:
The sleep method will send the sleep command to the ADC.

The sleep command puts the ADC in a low power state, meaning it will not respond to most commands.

Note that the sleep command will not disable the internal voltage reference.

## rst(adc)
### Parameters:
- ADC object

### Returns:
None

### Description:
The rst method will send the reset command to the ADC.

The reset command will reset the registers to defaults and reset the digital filter.

The reset command will not reset the serial interface.

## rreg(adc, register, count)
### Parameters:
- ADC object
- Register address
- Number of registers to read

### Returns:
Array of register values as integers.

### Description:

The rreg method will send the rreg command to the ADC, then receive the register values and return them as an array of integers.

# All ADC Commands