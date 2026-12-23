# Student-Dashboard
# Student Dashboard

students = {}

def add_student():
    print("\n===== ADD STUDENT =====")

    student_id = input("Enter Student ID: ")

    if student_id in students:
        print("Student already exists!")
        return

    name = input("Enter Student Name: ")
    department = input("Enter Department: ")
    year = input("Enter Year: ")

    marks = []

    for i in range(1, 4):
        mark = float(input(f"Enter Subject {i} Marks: "))
        marks.append(mark)

    total = sum(marks)
    average = total / 3

    students[student_id] = {
        "Name": name,
        "Department": department,
        "Year": year,
        "Marks": marks,
        "Total": total,
        "Average": average
    }

    print("Student added successfully!")


def view_students():
    print("\n===== STUDENT DETAILS =====")

    if not students:
        print("No student records found!")
        return

    for student_id, details in students.items():
        print("\nStudent ID:", student_id)

        for key, value in details.items():
            print(key + ":", value)


def search_student():
    student_id = input("Enter Student ID: ")

    if student_id in students:
        print("\nStudent Found!")

        for key, value in students[student_id].items():
            print(key + ":", value)

    else:
        print("Student not found!")


def delete_student():
    student_id = input("Enter Student ID to delete: ")

    if student_id in students:
        del students[student_id]
        print("Student deleted successfully!")

    else:
        print("Student not found!")


while True:

    print("\n===== STUDENT DASHBOARD =====")
    print("1. Add Student")
    print("2. View Students")
    print("3. Search Student")
    print("4. Delete Student")
    print("5. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        add_student()

    elif choice == "2":
        view_students()

    elif choice == "3":
        search_student()

    elif choice == "4":
        delete_student()

    elif choice == "5":
        print("Thank you for using Student Dashboard!")
        break

    else:
        print("Invalid choice! Try again.")
