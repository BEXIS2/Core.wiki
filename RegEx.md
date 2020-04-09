# Are there examples of Regex?
## Examples

---

### First & Middle Name

([A-Za-z]*( |-|)[A-Za-z]*[ ]) 

**Examples** :
Max-Max Mustermann, Max Max Mustermann, Max Mustermann, Musterman, Max Max 

**Results** :
Max-Max, Max Max, Max

---
### LastName
([A-Za-z]*$)|([A-Za-z]*,) 

**Examples** :
Max-Max Mustermann, Max Max Mustermann, Max Mustermann 
 
**Results** :
Mustermann