Welcome to the Coding-Cuddlers wiki!
 This will be the  project location for the coding for the Acronym Processor.

Use this to help develop and run tests through for the coding and keep to the standards.
1. Choose Industry-Specific Coding Standards
Coding best practices and standards vary depending on the industry a specific product is being built for. The standards required for coding software for luxury automobiles will differ from those for gaming software.

For example, MISRA C and C++ were written for the automotive industry and are considered the de-facto standards for building applications that emphasize safety. They are the absolute best practices for writing code in the industry.

Adhering to industry-specific coding standards in software engineering makes writing correct code that matches product expectations easier. Writing code that will satisfy the end-users and meet business requirements becomes easier.

Also Read: [Understanding the Software Development Process](https://www.browserstack.com/guide/learn-software-development-process)

2. Focus on Code readability
Readable code is easy to follow and optimizes space and time. Here are a few ways to achieve that:

Write as few lines as possible.
Use appropriate naming conventions.
Segment blocks of code in the same section into paragraphs.
Use indentation to mark the beginning and end of control structures. Specify the code between them.
Don’t use lengthy functions. Ideally, a single function should carry out a single task.
Use the DRY (Don’t Repeat Yourself) principle. Automate repetitive tasks whenever necessary. The same piece of code should not be repeated in the script.
Avoid Deep Nesting. Too many nesting levels make code harder to read and follow.
Capitalize SQL special words and function names to distinguish them from table and column names.
Avoid long lines. It is easier for humans to read blocks of lines that are horizontally short and vertically long.
3. Standardize Headers for Different Modules
It is easier to understand and maintain code when the headers of different modules align with a singular format. For example, each header should contain:

Module Name
Date of creation
Name of creator of the module
History of modification
Summary of what the module does
Functions in that module
Variables accessed by the module
4. Don’t use a Single Identifier for multiple purposes
Ascribe a name to each variable that clearly describes its purpose. A single variable can’t be assigned various values or utilized for numerous functions. This would confuse everyone reading the code and make future enhancements more challenging. Always assign unique variable names.

5. Turn Daily Backups into an instinct
Multiple events can trigger data loss – system crash, dead battery, software glitch, hardware damage, etc. To prevent this, save code daily, and after every modification, no matter how minuscule it may be, back up the workflow on TFS, SVN, or any other version control mechanism.

6. Leave Comments and Prioritize Documentation
Don’t assume that just because everyone else viewing the code is a developer, they will instinctively understand it without clarification. Devs are human, and it is much easier to read comments describing code functions rather than scanning the code and making speculations.

Take an extra minute to write a comment describing the code function at various points in the script. Ensure that the comments guide any readers through the algorithm and logic implemented. Of course, this is only required when the code’s purpose is not apparent. Don’t bother leaving comments on self-explanatory code.

7. Try to formalize Exception Handling
‘Exception’ refers to problems, issues, or uncommon events that occur when code is run and disrupt the normal flow of execution. This either pauses or terminates program execution, a scenario that must be avoided.

However, when they do occur, use the following techniques to minimize damage to overall execution in terms of both time and dev effort:

Keep the code in a try-catch block.
Ensure that auto recovery has been activated and can be used.
Consider that it might be an issue of software/network slowness. Wait a few seconds for the required elements to show up.
Use real-time log analysis.
