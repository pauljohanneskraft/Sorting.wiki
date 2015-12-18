BubbleSort is a sorting algorithm.

## Swift implementation
### In Place
```Swift
func bubbleSort<T: Comparable>(inout array: [T]) {
	var didChange = false
	repeat {
		didChange = false
		for i in 0..<array.count - 1 {
			if array[i+1] < array[i] {
				didChange = true
				array.insert(array.removeAtIndex(i+1), atIndex: i);
			}
		}
	}
	while(didChange)
}
```

### returning the sorted array
``` Swift
func bubbleSort<T: Comparable>(array: [T]) -> [T] {
	var didChange = false
	repeat
	{
		didChange = false
		for i in 0..<array.count - 1 {
			if array[i+1] < array[i] {
				didChange = true
				array.insert(array.removeAtIndex(i+1), atIndex: i);
			}
		}
	}
	while(didChange)
	return array
}
```

## Java