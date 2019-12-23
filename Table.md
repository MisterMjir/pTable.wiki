# Table
The table class, which is the API to do all the pTable stuff.

[Header (table.h)](https://github.com/MisterMjir/pTable/blob/master/lib/include/table.h)
[Source (table.cpp)](https://github.com/MisterMjir/pTable/blob/master/lib/src/table.cpp)

This is a static class, make sure to call ```Table::init()``` before any other Table method and ```Table::close()``` before your program end. There should not be any memory leaks.

## Public Members
### ```static void init()```
This method should be called before any other table methods. It calls [```addElements()```](#static-void-addElements) and [```addMethods()```](#static-void-addMethods) to initialize and fill in data.
### ```static void close()```
This method should be called before the program terminates. It calls [```destroy()```](#static-void-destroy) to clean up memory.
### ```static void handleCommand(const std::string &command)```
### ```template <typename T> static Element* getElement(T query, bool (*expression)(Element*, T))```
### ```static Element* queryElement(const std::string &arg)```
### ```static void printElement(Element*)```
### ```static void printElements()```
### ```static void helpHelp(const std::vector<std::string> &args)```

## Private Members
### ```Table()```
### ```~Table()```
### ```static void destroy()```
### ```static void addElements()```
### ```static void addElement(const std::string &name, const std::string &symbol, int atomicNumber, int period, int group, float electronegativity, int radius)```
### ```static void addMethod(const std::string &name, void (*method)(const std::vector<std::string> &), int argc, const std::string &info, void (*help)())```
### ```static void addMethods()```
### ```static void displayElement(const std::vector<std::string> &args)```
### ```static void compareElements(const std::vector<std::string> &args)```
### ```static std::vector<Element*> table```
### ```static std::vector<Method*> methods```