# Comandos Básicos sql

## CREATE DATABASE 

Sintaxe:

`CREATE DATABASE databasename;`

Exemplo:

`CREATE DATABASE testDB;`

## DROP DATABASE

Sintaxe:

`DROP DATABASE databasename;`

Exemplo:

`DROP DATABASE testDB;`

## CREATE TABLE

Sintaxe:

`CREATE TABLE table_name (`
    `column1 datatype,`
    `column2 datatype,`
    `column3 datatype,`
   `....`
`);`

Exemplo:

`CREATE TABLE Persons (`
    `PersonID int,`
    `LastName varchar(255),`
    `FirstName varchar(255),`
    `Address varchar(255),`
    `City varchar(255)`
`);`

## DROP TABLE

Sintaxe:

`DROP TABLE table_name;`

Exemplo:

`DROP TABLE Shippers;`

## INSERT

Sintaxe:

`INSERT INTO table_name (column1, column2, column3, ...)`
`VALUES (value1, value2, value3, ...);`

Exemplo:

`INSERT INTO table_name`
`VALUES (value1, value2, value3, ...);`

## SELECT

Sintaxe:

`SELECT column1, column2, ...`
`FROM table_name;`

Exemplo:

`SELECT * FROM table_name;`

## ORDEM BY

Sintaxe:

`SELECT column1, column2, ...`
`FROM table_name`
`ORDER BY column1, column2, ... ASC|DESC;`

Exemplo:

`SELECT * FROM Customers`
`ORDER BY Country;`

