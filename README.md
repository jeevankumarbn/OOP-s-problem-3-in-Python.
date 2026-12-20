class Employee:
    def __init__(self, name, designation, salary=30000):
        self.name = name
        self.designation = designation
        self.salary = salary

    def display(self):
        print(f"Our {self.designation} Mr. {self.name} earns about {self.salary}")

e1 = Employee("Ravi", "Senior Manager")
e2 = Employee("Shashi", "Junior Manager", 40000)
e3 = Employee("Akash", "Senior Engineer", 50000)

e1.display()
e2.display()
e3.display()
