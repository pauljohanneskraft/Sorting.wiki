BubbleSort is a sorting algorithm.

<code> 
    func bubbleSort<T: Comparable>(inout unsorted: [T]) {
	    var sorted : [T] = []
	    for i in 0..<unsorted.count{
		    sorted.append(unsorted[i]);
	    }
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
    }
</code>