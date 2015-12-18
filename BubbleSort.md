BubbleSort is a sorting algorithm.

## Swift implementation
### In Place
```Swift
func bubbleSort<T: Comparable>(inout unsorted: [T]) {
	var didChange = false
	repeat {
		didChange = false
		for i in 0..<sorted.count - 1 {
			if sorted[i+1] < sorted[i] {
				didChange = true
				sorted.insert(sorted.removeAtIndex(i+1), atIndex: i);
			}
		}
	}
	while(didChange)
}
```

### returning the sorted array
``` Swift
func bubbleSort<T: Comparable>(unsorted: [T]) -> [T] {
	var didChange = false
	repeat
	{
		didChange = false
		for i in 0..<sorted.count - 1 {
			if sorted[i+1] < sorted[i] {
				didChange = true
				sorted.insert(sorted.removeAtIndex(i+1), atIndex: i);
			}
		}
	}
	while(didChange)
	return sorted
}
```

## Java