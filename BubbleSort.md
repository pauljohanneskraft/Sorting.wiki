BubbleSort is a sorting algorithm. 

## How it works
By iterating over the given array, it tests if the element at the place of the iterator is actually "bigger" than the element at the i+1 - place and if so, it swaps these values. The array will be iterated until in one run there was no swap (so, the array is sorted), in the worst-case-scenario this will happen after n (being the count of the array) iterations. So the best-case-performance of the algorithm is O(n), the worst-case-performance is O(n<sup>2</sup>).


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