```python
import mysql.connector
from prettytable import PrettyTable

cnx = mysql.connector.connect(user='root', password='*********',
                              host='localhost',
                              database='Northwind')
cursor = cnx.cursor()

print("\nCategorías:")
query = ("SELECT CategoryID, CategoryName FROM Categories ORDER BY CategoryID")
cursor.execute(query)

table = PrettyTable(["ID", "Nombre"])
for (CategoryID, CategoryName) in cursor:
    table.add_row([CategoryID, CategoryName])
print(table)


print("\nProductos:")
query = ("SELECT ProductID, ProductName, CategoryID FROM Products ORDER BY ProductID")
cursor.execute(query)

table = PrettyTable(["ID", "Nombre", "Categoría"])
for (ProductID, ProductName, CategoryID) in cursor:
    table.add_row([ProductID, ProductName, CategoryID])
print(table)


print("\nEmpleados:")
query = ("SELECT EmployeeID, FirstName, LastName FROM Employees ORDER BY EmployeeID")
cursor.execute(query)

table = PrettyTable(["ID", "Nombre", "Apellido"])
for (EmployeeID, FirstName, LastName) in cursor:
    table.add_row([EmployeeID, FirstName, LastName])
print(table)


cnx.close()
```








➤[HOME<=](https://github.com/RABZ49/Prototipo/wiki)

➤[Proceso](https://github.com/RABZ49/Prototipo/wiki/Proceso)

➤[Base de datos usada ](https://github.com/RABZ49/Prototipo/wiki/Base-de-dato-usada-para-el-prototipo.)
