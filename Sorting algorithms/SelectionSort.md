SelectionSort is a sorting algorithm.

# implementations
##Swift
###In Place
```Swift
func selectionSort<T: Comparable>(inout array: [T]) {
	var leftIndex = 0
	repeat {
		var minIndex = leftIndex
		for i in leftIndex+1..<array.count {
			if(array[i] < array[minIndex]) { minIndex = i }
		}
		(array[leftIndex], array[minIndex]) = (array[minIndex], array[leftIndex]) //swap
		leftIndex++
	}
	while (leftIndex < array.count);
}
```
### Out-of-place
```Swift
func selectionSort<T: Comparable>(var array: [T]) -> [T] {
    var leftIndex = 0
    repeat {
        var minIndex = leftIndex
        for i in leftIndex+1..<array.count {
            if(array[i] < array[minIndex]) { minIndex = i }
        }
        (array[leftIndex], array[minIndex]) = (array[minIndex], array[leftIndex]) //swap
        leftIndex++
    }
    while (leftIndex < array.count);
    return array;
}
```