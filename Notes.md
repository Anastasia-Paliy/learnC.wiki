1. Проблема с русской кодировкой

#include <locale.h>

int main(void)
{
  setlocale(LC_ALL, "Rus");