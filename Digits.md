python
```python
s = "010"
v = int(s, 2)
```

c++
```cpp
#include <bitset>

std::string s = "010";
std::bitset<8> binary(s);
int v = (int) binary.to_ulong();
```