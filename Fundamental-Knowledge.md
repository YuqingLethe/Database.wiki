#Terminology

### 1 Alternative Terminology
* Table-oriented: Table Row Column
* Set-oriented: Relation Tuple Attribute
* Record-oriented: Record Type/File Record Field

### 2. Functional Dependency
y=f(x), y depends on the function of the x.  
Dependency not only on one attribute, can be more than one --- candidate key

### 3. Composite Key

Foreign Key can be a single or composite key

### 4. Multivalued dependency


***


# Normalization
### 1.Boyce–Codd normal form 3.5NF 

(or BCNF or 3.5NF) is a normal form used in database normalization. It is a slightly stronger version of the third normal form (3NF). 

### 2. Multivalued dependency

# Query
### 1. Rules
Each column definition will be terminated by a comma.
The entire statement terminates with a right parenthesis.
### 2. DataType

###### 1. decimal[ (p[ , s] )]  numeric[ (p[ , s] )]
Fixed precision and scale numbers. When maximum precision is used, valid values are from - 10^38 +1 through 10^38 - 1. 

p (precision)
The maximum total number of decimal digits that will be stored, both to the left and to the right of the decimal point. The precision must be a value from 1 through the maximum precision of 38. The default precision is 18.

s (scale)
The number of decimal digits that will be stored to the right of the decimal point. This number is substracted from p to determine the maximum number of digits to the left of the decimal point. The maximum number of decimal digits that can be stored to the right of the decimal point. Scale must be a value from 0 through p. Scale can be specified only if precision is specified. The default scale is 0; therefore, 0 <= s <= p. Maximum storage sizes vary, based on the precision.