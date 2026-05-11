# CIS567-integrated-lab-1
This repository contains the source code for the first Integrated Lab for CIS567: Software Development for Managers. It demonstrates foundational Python 3 concepts, including variable management and logical structures..
# Read the two input integers
start_num = int(input())
end_num = int(input())

# Check if the second integer is less than the first
if end_num < start_num:
    print("Second integer can't be less than the first.")
else:
    # Use a while loop to increment by 5
    current_num = start_num
    while current_num <= end_num:
        # Print the current number followed by a space
        print(current_num, end=" ")
        current_num += 5
    
    # End the output with a newline
    print()
