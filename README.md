# First-Missing-Positive-in-array
nums=list(map(int,input("Enter array elements:").split()))
nums.sort()
r=1
for i in nums:
    if i==r:
        r+=1
print("First Missing Positive:",r)
