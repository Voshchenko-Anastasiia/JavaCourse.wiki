
***

# **Shuttle Sort**
**The Shuttle Sort** is similar to the Bubble Sort - in each pass through the numbers, we compare the n^th and (n + 1)^th numbers. It is different in that if we have to swap them, indicated by dashes in the table below. We then compare the smallest of this pair with the preceding number, and swap if necessary. Each time a swap is made, we compare with the previous number.

***

## **Code example:**
```
int[] array = {10, 2, 10, 3, 1, 2, 5};
System.out.println(Arrays.toString(array));
for (int i = 1; i < array.length; i++) {s
	if (array[i] < array[i - 1]) {
		swap(array, i, i - 1);
		for (int z = i - 1; (z - 1) >= 0; z--) {
			if (array[z] < array[z - 1]) {
				swap(array, z, z - 1);
			} else {
				break;
			}
		}
	}
}
System.out.println(Arrays.toString(array));
```

***

## **How sorting going:**
|Step | Array status |
|:--| ----------------- | 
|**_Original_ list:**| 65  54  43  32  21|
|_Pass:_ 1| **54**  _65_  43  32  21|
|_Pass:_ 2| _54_  **43**  _65_  32  21 <br /> **43**  _54_  65  32  21|
|_Pass:_ 3| _43  54_  **32**  _65_  21 <br /> _43_  **32**  _54_  65  21 <br /> **32**  _43_  54  65  21|
|_Pass:_ 4| _32  43  54_  **21**  _65_ <br /> _32  43_  **21**  _54_  65 <br /> _32_  **21**  _43_  54  65 <br /> **21**  _32_  43  54  65|
|**_Final_ list:**|21  32  43  54  65|

***
