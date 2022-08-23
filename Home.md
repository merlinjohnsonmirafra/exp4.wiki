# **Structure**  

 A structure contains different data types with different sizes which grouped under one single structure name. Structure  is originally unpacked form by default, but we can use 'struct packed' keyword  for converting  into packed structure. Structure is different from normal array because array uses only same type of elements with sizes whereas structure uses different data types.    

![image](https://user-images.githubusercontent.com/110484152/186200139-5258a878-c717-4c94-8fa4-33a53a8d7680.png)

## **Unpacked Structure**  
 
Unpacked structure is the default structure syntax. The unpacked structure declared using 'struct' keyword. The  different variables holds different data inside the structure known as members of the structure. Here members were treated as independent variables. when we want to assign values to  the members of structure, then use 'structure name. variable'.    

Assignments To Struct Members:

structure name = '{..,....,..}; 

### **syntax:**

struct{  
list of  different types of variables with sizes  
} structure name;    

### **Example:**  


### **Output**  



## **Packed structure**  
 
Packed structure can explicitly done using packed keyword. It stores all members of structures in the form of contiguous form in a specified order.
The datatypes used for packed structures are bit ,logic ,reg. Also we can use vectors ad datatypes such as byte,int .  

Note: Structure cannot be packed if it cannot be represented as a vector.   
