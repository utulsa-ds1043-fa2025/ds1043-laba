# Lab A: Sorting and Searching

Due: 2025-12-08 at 11:59 PM CST

## Instructions

You will submit two python files for this assignment, `laba.py` and a `test_laba.py` file containing test cases for each function contained in `laba.py`. Once completed, your `laba.py` should contain: 

- A docstring describing this file, similar to the following:
  ```
  """Lab A
  Module implementing BubbleSort, MergeSort, and Bisect Search.

  Completed by Student Name on Date for DS-1043"""
  ```
- Any `import` statements
- Any constant variable assignments
- Function definitions to solve the exercises in this lab.
- You do not need to include a \"main\" `if` block for this assignment.

## BubbleSort

Write a function that sorts `data` by repeatedly looping through the list, comparing each pair of elements and swapping them if they are out of order. Iteration stops when no swaps are performed in a loop.

```python
def bubble_sort(data: list, reverse=False) -> list:
	return data
```


## MergeSort

Write a function that sorts `data` by dividing the list into parts, sorting those parts, then merging the sorted lists. You may want to revisit the `merge` function from Lab 6. This time, you only need to merge two sorted list into one sorted list.

```python
def merge_sort(data: list, reverse=False) -> list:
	return data
```

## Bisect Search

Write a function that searches the `sorted_data` by dividing the data in half, deciding which half the value would be in, and repeating the search on the appropriate half until the value is found (in which case return the index of the value), or it is determined to be missing (in which case return ~-1~). You may implement this either recursively or iteratively.

``` python
def bisect_search(sorted_data: list, value) -> int:
	return -1
```


