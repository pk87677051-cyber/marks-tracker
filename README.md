marks = []

for i in range(3):
    m = int(input("Marks: "))
    marks.append(m)

print(marks)

print("Total:", sum(marks))
print("Highest:", max(marks))
print("Lowest:", min(marks))

average = sum(marks) / len(marks)
print("Average:", average)

if average >= 40:
    print("Pass")
else:
    print("Fail")# marks-tracker
