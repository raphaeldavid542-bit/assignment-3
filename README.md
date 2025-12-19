
TASK 1



Normal variable stores a value directly,the variable name refers to a specific memory location that holds the value,to modify the value you assign a new variable using the assignment operator =
Pointer stores the memory address of another variable,the pointer points to a memory location where a value is stored,to modify the value you change the value at the address using derefencing.

Variable declaration - A variable is declared by specifying its data type and name.
Variable definition - a variable is defined when memory is allocated and optionally initialized.

Pointer declaration - A pointer is declared using * to indicate that it holds an address.Address of a variable is obtained using &.

Derefencing a pointer - this means accessing the values stored at the memory address held by a pointer.
The operator * is used to derefence a pointer.

Pointers are preferred over normal variables when: Modifying variables inside functions, Dynamic memory allocation is required, passing large data structures, working with arrays and strings, impelementing data structures.
Some of the limitations of pointers are: They can cause crashes, can cause memory leaks if allocated memory is not freed, complex debugging compared to variables, dangling pointers access freed memory.

call by value - a copy of the variable is passed to the function. changes inside the function do not affect the original variable.
call by reference - the address of the variable is passed. Changes affect the original variable.

scenarios when call by value is preferred: when original data must not be changed, for small data types, improve safety and readability.
scenarios when call by reference is preferred: when function must modify original data, to improve perfomance with large data, when returning multiple values.
