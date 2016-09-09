Welcome to the GenericWebApi wiki!

I would like to develop a generic RESTFul Service that execute SQL Server stored procedures and returns the resultset as json.

This application uses MS SQL Server / AdventureWorks2014 Sample database.

routeTemplate: "api/{controller}/{proc}/{parameters}"

You can take the data from SQL Server database, just give stored procedure name and its paramaters,
Enjoy!

Mucahid Uslu
mucuslu@gmail.com

GET Sample;

http://localhost:6764/api/Values/uspGetManagerEmployees/?@BusinessEntityID=7

response,

[
{
RecursionLevel: 0,
OrganizationNode: "/1/1/4/",
ManagerFirstName: "Roberto",
ManagerLastName: "Tamburello",
BusinessEntityID: 7,
FirstName: "Dylan",
LastName: "Miller"
},
{
RecursionLevel: 1,
OrganizationNode: "/1/1/4/1/",
ManagerFirstName: "Dylan",
ManagerLastName: "Miller",
BusinessEntityID: 8,
FirstName: "Diane",
LastName: "Margheim"
},
{
RecursionLevel: 1,
OrganizationNode: "/1/1/4/2/",
ManagerFirstName: "Dylan",
ManagerLastName: "Miller",
BusinessEntityID: 9,
FirstName: "Gigi",
LastName: "Matthew"
},
{
RecursionLevel: 1,
OrganizationNode: "/1/1/4/3/",
ManagerFirstName: "Dylan",
ManagerLastName: "Miller",
BusinessEntityID: 10,
FirstName: "Michael",
LastName: "Raheem"
}
]

POST Sample;

http://localhost:6764/api/Values/uspGetManagerEmployees/

request,

{
    "@BusinessEntityID" : 7
}


response,

[
{
RecursionLevel: 0,
OrganizationNode: "/1/1/4/",
ManagerFirstName: "Roberto",
ManagerLastName: "Tamburello",
BusinessEntityID: 7,
FirstName: "Dylan",
LastName: "Miller"
},
{
RecursionLevel: 1,
OrganizationNode: "/1/1/4/1/",
ManagerFirstName: "Dylan",
ManagerLastName: "Miller",
BusinessEntityID: 8,
FirstName: "Diane",
LastName: "Margheim"
},
{
RecursionLevel: 1,
OrganizationNode: "/1/1/4/2/",
ManagerFirstName: "Dylan",
ManagerLastName: "Miller",
BusinessEntityID: 9,
FirstName: "Gigi",
LastName: "Matthew"
},
{
RecursionLevel: 1,
OrganizationNode: "/1/1/4/3/",
ManagerFirstName: "Dylan",
ManagerLastName: "Miller",
BusinessEntityID: 10,
FirstName: "Michael",
LastName: "Raheem"
}
]