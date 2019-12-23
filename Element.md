# Element
The element struct.

[Header (element.h)](https://github.com/MisterMjir/pTable/blob/master/lib/include/element.h)

```c++
#ifndef ELEMENT
#define ELEMENT

#include <string>

struct Element
{
  std::string name;
  std::string symbol;
  uint8_t atomicNumber;
  int8_t period;
  int8_t group;
  float electronegativity;
  short int radius;
};

#endif
```
# Notes
Make sure you cast ```uint8_t``` and ```int8_t``` datatypes to ```int``` if you want to print them in ```std::cout``` or something, just remember that they are treated as ```char```s.

---
V 2.2.0