# Enchantments

File: Cfg\Artifact\enchantments.cfg

	Enchantment
	{
		Name=Willpower
		# snip
		MinValue=1,3,5,6,7,8,15,18,21,24,27,31,34,37,40,43
		MaxValue=3,5,7,8,9,10,19,22,25,28,32,36,40,44,48,51
		# snip
	}

`MinValue` and `MaxValue` are arrays with values used to calculate the actual value.

In the save-data, we have:
* `ValueIndex` – An index in the mentioned arrays. Possible range: 0 to length of array minus 1.
* `Scale` – A percentage that scales the value between the minimum and maximum value. Possible range: 0.0 to 1.0.

## Formula

    MinValue = MinValue[ValueIndex]
    MaxValue = MaxValue[ValueIndex]
    Value = round(MinValue + (MaxValue - MinValue) * Scale))

## Notes

As of game version 1.4.1, a bounds check is apparently not done for `ValueIndex`, so quite interesting values can be achieved by exceeding the index bounds.