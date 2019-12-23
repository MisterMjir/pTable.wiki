# Method
The method struct. This allows an easy way to add and manage commands for ```Table::handleCommand()```.

[Header (method.h)](https://github.com/MisterMjir/pTable/blob/master/lib/include/method.h)

```c++
#ifndef METHOD
#define METHOD

#include <string>
#include <vector>

#define METHOD_ARGS const std::vector<std::string> &

struct Method
{
  std::string name;
  void (*method)(METHOD_ARGS);
  unsigned int argc;
  std::string info;
  void (*help)();
};

#endif
```

---
V 2.2.0