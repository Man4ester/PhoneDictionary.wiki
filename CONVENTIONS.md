CONVENTIONS:

1. separate words in the names of methods, classes and variables by lowercase and uppercase without '_';
2. names in the database writes with lowercase and uppercase without '_';
3. methods MUST BE SHORT (less than 20 lines)
4. don't repeat your self;
5. documentation of your code;
6. use patterns;
7. getters and setters always located under all methods;
8. static fields and methods located at the beginning;
9. all static fields writes with UPPERCASE;
10. all interfaces should starts with I*Service;
11. all services should be the same like interfaces but without first 'I';
12. public interfaces and models must be in the 'phone-interfaces' project;
13. all services and not public interfaces and models must be in the 'phone' project;
14. branch configurations:
<br>* all spaces rewrites with '_';
<br>* if a modification
<br><br>- adding new functionality, the branch should starts with 'feature/#number ticket + ticket title';
<br><br>- fixing old functionality, the branch should starts with 'bugfix/#number ticket + ticket title';
<br>* all commits should contains shot description;
<br>* all titles should starts with number of the ticket;
<br>* author of the request doesn't have permissions to merge his modifications;