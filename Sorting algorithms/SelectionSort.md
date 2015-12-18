SelectionSort is a sorting algorithm.

# implementations
##Swift
###In Place
```Swift
func selectionSort<T: Comparable>(inout array: [T]) {
	var left = 0
	repeat {
		var min = left
		for i in left+1..<array.count {
			if(array[i] < array[min]) { min = i }
		}
		(array[left], array[min]) = (array[min], array[left])
                //swap
		left++
	}
	while (left < array.count);
}
```