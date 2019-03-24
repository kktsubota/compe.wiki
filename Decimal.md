python
```python
s = "010"
v = int(s, 2) # eval("0b" + s) is slow
'{:03b}'.format(v)
```

c++
```cpp
#include <bitset>

std::string s = "010";
std::bitset<8> binary(s);
int v = (int) binary.to_ulong();

std::bitset<8> binary_1(v);
binary_1.to_string();
```