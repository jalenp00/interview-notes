- Recursion 
	- Gets pushed into a call stack
	- The call stack is FILO
- Tree's
	- Use recursion to go through nodes
	- Breadth-First Search
		- Look at each row of nodes before traversing down
		- Queue
		- Used for shortest path
	- Depth-First Search
		- Traverse all the way down before evaluating
		- Stack
		- Used for Mazes
- Binary Search
	- You have a low variable set to 0 and a high variable set to length -1
	- You compare the middle value and depending on if its larger or smaller
	- you set the low to the middle + 1
	- or you set the high to the middle - 1
	- and then calculate the middle again
- QuickSort
	- Choose a pivot
		- last element in the array
	- partition
		- use a left and right pointer
		- move all elements less than the pivot to the left
		- move all elements greater than the pivot to the right
	- Recursively partition elements to the left and the right of the pivot
- Reverse an int
	- ```int beautifulDays = 0;
		for(int day = i; day <= j; day++) {
			int x = day;
			int reverse_x = 0;
			while(x!=0){
				reverse_x = reverse_x * 10 + x % 10;
				x /= 10;
			}
		}```
	