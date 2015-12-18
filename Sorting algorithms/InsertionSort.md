InsertionSort is a sorting algorithm.

# How it works
The InsertionSort-algorithm iterates the array. With every iteration it removes the element at the index of the iterator and inserts this element in an array which is already sorted and consists of all the previous elements.
This can even be done in the same array, as the elements at previous indices are already sorted in that part of the array and you don't need an unsorted array when you need to sort one.

## Use Cases

#implementations
## Swift implementation
### In Place
```Swift
func insertionSort<T: Comparable>(inout array: [T]) {
	for i in 0..<array.count {
		var k = 0
		while(k < i && array[k] < array[i]) { k++ }
		array.insert(array.removeAtIndex(i), atIndex: k)
	}
}
```
### Out-of-place
```Swift
func insertionSort<T: Comparable>(array: [T]) -> [T] {
	for i in 0..<array.count {
		var k = 0
		while(k < i && array[k] < array[i]) { k++ }
		array.insert(array.removeAtIndex(i), atIndex: k)
	}
	return sorted
}
```
## Java implementation
### In Place
```Java

```
### Out-of-Place
```Java
```