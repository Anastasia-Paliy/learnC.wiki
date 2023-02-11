1. Корректная обработка русской кодировки
```
#include <locale.h>

int main(void)
{
  setlocale(LC_ALL, "Rus");
  ...
}
```

2. 