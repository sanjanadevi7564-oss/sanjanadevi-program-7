# sanjanadevi-program-7# Linear Search
def linear_search(arr, x):
    for i in range(len(arr)):
        if arr[i] == x:
            return i
    return -1


# Binary Search
def binary_search(arr, x):
    low = 0
    high = len(arr) - 1

    while low <= high:
        mid = (low + high) // 2

        if arr[mid] == x:
            return mid
        elif arr[mid] < x:
            low = mid + 1
        else:
            high = mid - 1

    return -1


# Input
arr = list(map(int, input("Enter elements: ").split()))
x = int(input("Enter element to search: "))

# Linear Search
result1 = linear_search(arr, x)

# Binary Search (array must be sorted)
arr.sort()
result2 = binary_search(arr, x)

print("Linear Search Index:", result1)
print("Binary Search Index:", result2)
