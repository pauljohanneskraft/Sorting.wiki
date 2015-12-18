SelectionSort is a sorting algorithm.

# implementations
##Swift
###In Place
```Swift
func selectionSort<T: Comparable>(inout array: [T]) {
	var leftIndex = 0
	repeat {
		var min = leftIndex
		for i in leftIndex+1..<array.count {
			if(array[i] < array[min]) { min = i }
		}
		(array[leftIndex], array[min]) = (array[min], array[leftIndex]) //swap
		leftIndex++
	}
	while (leftIndex < array.count);
}
```