
***
Here is a list of all the edit commands that you can use to edit your code on the Talk to Code software:

1. **Delete line [line_number]** : Delete a line of code 

2. **Delete block [block_name] at line [line_number]** : Delete a code block like if/else/while/for/do-while etc

3. **Delete function [function_name]** : Delete a function’s implementation

4. **Comment line [line_number]** : Comment a line of code

5. **Comment block [block_name]at line [line_number]** : Comment a code block like if/else/while/for/do-while etc

6. **Uncomment line [line_number]** : Uncomment a commented line

7. **Uncomment block [block_name] at line [line_number]** : Comment a code block like if/else/while/for/do-while etc

8. **Typecast variable [variable_name] as [data_type] at line [line_number]** : Typecast a variable to a new data type

9. **Rename variable [variable_name] to [new_variable_name]** : Rename variable of [variable_name] with nearest declaration to current cursor position

10. **Rename function [function_name] to [new_function_name]** : Rename function name all throughout

11. **Insert before line [line_num]** : Move cursor to before a line to insert something

12. **Insert before [block_name] block** : Move cursor to before nearest block of that type to insert something

13. **Cut line [line_num]** : Cut a line of code

14. **Cut block [block_name] at line [line_num]** : Cut a block of code of type if/else/while/for/do-while etc

15. **Copy line [line_num]** : Copy a line of code

16. **Copy block [block_name] at line [line_num]** : Copy a block of code of type if/else/while/for/do-while etc

17. **Paste above/below line [line_num]** : Pastes the recently cut or copy code above or below a reference line

18. **Find [word] and replace with [new_word]** : Find word and replace with new word across the whole document

***

A few things to note while using the edit commands: 
* Only use the edit commands on lines where you see code, it does not work on blank lines 
* Commenting a start of any block or function using ** Comment line [line_number] ** will lead to an error since the Abstract Syntax Tree can't parse code that is invalid.

