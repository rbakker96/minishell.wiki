# Based on code review to following learning points are identified

### **Avoid magic numbers**
Enums and defines are used in various parts of the code but overlooked at some places. Also need to get aware of existing defines for example  STDERR_FILENO. The use of these existing defines makes the code more self-explanatory. Desired design changes are : 
   
   - Avoid the use of magic numbers at all times.

### **Function ownership**  
In the current design/structure of the code, there is no clear ownership of resources used during runtime. The basic struct is initialized in the main and used in various places which makes it impossible to see the lifetime of these resources. This in combination with exit() calls in various places makes it easy to run into trouble. Desired design changes are :

   - If a resource, for example, a data struct, gets initialized that very function is responsible for the deallocation/release of that resource.
   - Avoid the use of exit() to prevent mistakes with shutdown routines. Use of exit() isn't desired in commercial software so getting used to designing learning projects in that matter will shape good coding habits. Use return() instead and check return values.
   - Avoid the use of one big struct that takes care of everything. This makes ownership, life cycles, and dependencies unclear.

### **Code robustness**
In some places, the code is fragile or inefficient due to various reasons. The following design choices should be avoided with any further project :  

   - Specific places in the code are holding fixes sizes for string literals, in cases of changes of these parameters problems could arise. This could be avoided by making the code more flexible to future change. 
   - DRY (Don't Repeat Yourself) principle, hasn't complied with enough. Some parts of the code hold a lot of repetition and boilerplate. Need to investigate the use of for example dispatch tables more.
   - The code needs to be more decoupled. This is pointed out with function ownership already but has a big effect on code robustness as well. Beter practice in function ownership will help with this.

### **Header files**
In this project, a big header file is used. Which gives efficiency problems with a lot of unused header inclusssions and uncertainty of dependencies. From this point forward the following principles need to be upheld : 

   -  Every .c file should be accompanied by a .h that only lists forward declarations in that .c. This way your project stays decoupled and the dependencies are clear.
   - Try to use the following tool to improve on efficiency - https://include-what-you-use.org/  
   - Make Doxygen a part of a regular build. So that it notifies me immediately when I forget to document something.

