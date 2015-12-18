BubbleSort is a sorting algorithm. 

# How it works
By iterating over the given array, the bubbleSort-algorithm tests if the element at the place of the iterator is actually "bigger" than the element at at the next place (iterator+1) and if so, it swaps these values. 

The array will be iterated until in one run there was no swap (so, the array is sorted), in the worst-case-scenario this will happen after n (being the count of the array) iterations (that means there have been around n<sup>2</sup> comparisons, (n-1)<sup>2</sup> to be precise).

The name derives from the idea that bubbles are rising, just a "big" element is rising to the end of the array.

[more information](https://en.wikipedia.org/wiki/Bubble_sort)

## Use cases / performance

The best-case-performance of bubbleSort is O(n), the worst-case-performance is O(n<sup>2</sup>).

BubbleSort shouldn't be used with arrays that are pretty long long, because BubbleSort is one of the slowest sorting algorithms. It works best when used for sorting small, nearly-sorted arrays, because if only one or two changes have to be made it is probably even faster than quickSort.

Normally being an in-place-algorithm, in the following it is implemented as out-of-place-algorithm, too, which is more memory-intensive but is needed in some situations.

#implementations
## Swift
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

### Out of Place
``` Swift
func bubbleSort<T: Comparable>(var array: [T]) -> [T] {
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
### In Place

``` Java
public static void bubbleSort(Comparable[] array) {
	boolean didChange = false;
	do {
		didChange = false;
		for(int i = 0; i < array.length-1; i++) {
			if(array[i].compareTo(array[i+1]) > 0) {
				didChange = true;
				Comparable tmp = array[i];
				array[i] = array[i+1];
				array[i+1] = tmp;
			}
		}
	}
	while(didChange);
}
```

### Out of Place

``` Java
public static Comparable[] bubbleSort(Comparable[] givenArray) {
	Comparable[] array = givenArray.clone();
	boolean didChange = false;
	do {
		didChange = false;
		for(int i = 0; i < array.length-1; i++) {
			if(array[i].compareTo(array[i+1]) > 0) {
				didChange = true;
				Comparable tmp = array[i];
				array[i] = array[i+1];
				array[i+1] = tmp;
			}
		}
	}
	while(didChange);
	return array;
}
```