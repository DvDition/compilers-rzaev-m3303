
### Задача А. Как пройти в библиотеку?

**Легенда:** Вы работаете в команде, которая поддерживает высоконагруженный сервис, преимущественно написанный на языке C++ (математическое ядро написано на чистом C для производительности и портируемости, а бизнес-логика — на C++). Ранее вся математическая логика была вшита в основной бинарник (статическая линковка), что раздувало его размер и мешало обновлять алгоритмы без перекомпиляции всего сервиса. Ваш тимлид поручил вам выделить математическое ядро в отдельную библиотеку. 

**Требования к окружению:** Linux (или WSL / Docker / Lima / ВМ на ваш выбор) с установленными `gcc`/`g++` и `binutils`.
**Формат сдачи:** Текстовый файл с ответами на вопросы и выводом команд.

Пы. Сы. Я использую Colima для macOS, она использует нативную виртуализацию архитектуры aarch64.

## Исходные файлы

Создайте три файла в одной директории.

**`vector_math.h`**
```c
#ifndef VECTOR_MATH_H
#define VECTOR_MATH_H

#ifdef __cplusplus
extern "C" {
#endif

extern const char* get_lib_version(void);
int dot_product(const int* a, const int* b, int n);

#ifdef __cplusplus
}
#endif

#endif
```

**`vector_math.c`** 
```c
#include "vector_math.h"

static const char* LIB_VERSION = "v2.4.1-release";

const char* get_lib_version(void) {
    return LIB_VERSION;
}

int dot_product(const int* a, const int* b, int n) {
    int sum = 0;
    for (int i = 0; i < n; i++) {
        sum += a[i] * b[i];
    }
    return sum;
}
```

**`main.cpp`**
```cpp
#include <cstdio>
#include <iostream>
#include "vector_math.h"

int main() {
    int v1[] = {1, 2, 3};
    int v2[] = {4, 5, 6};

    std::cout << "Library version: " << get_lib_version() << std::endl;
    std::cout << "Dot product result: " << dot_product(v1, v2, 3) << std::endl;

    return 0;
}
```

---
#### Этап 1. Статическая библиотека (`.a`)

Скомпилируйте код и свяжите со статической библиотекой.

> **Подсказка:** используйте `ar rcs` и `g++ -L.` для статической компоновки.

**Вопросы:**
1. Коротко опишите, что делают флаги утилиты `ar`: `r`, `c`, `s` . Что произойдёт, если запустить команду второй раз с тем же именем архива?

`r` - заменяет существующие или вставляет новые файлы в архив
`c` - не предупреждать, если библиотека должна быть создана
`s` - создать индекс архива

Если запустить команду второй раз с тем же именем архива, то благодаря флагу `r` произойдёт замена старого файла на новый.

2. С помощью утилиты `nm` посмотрите, что получилось в `main.o`. Как вы думаете, почему функция `main` не подверглась name mangling (имеет "чистое" имя), хотя файл скомпилирован компилятором C++?

main является специальной функцией программы и не может иметь никаких перегрузок, поэтому для неё name mangling не имеет смысла.

0000000000020010 d LIB_VERSION
000000000001fd50 a _DYNAMIC
000000000001ffb8 a _GLOBAL_OFFSET_TABLE_
0000000000000c08 R _IO_stdin_used
                 w _ITM_deregisterTMCloneTable
                 w _ITM_registerTMCloneTable
                 U _ZNSolsEPFRSoS_E@GLIBCXX_3.4
                 U _ZNSolsEi@GLIBCXX_3.4
0000000000000c5c r _ZNSt8__detail30__integer_to_chars_is_unsignedIjEE
0000000000000c5d r _ZNSt8__detail30__integer_to_chars_is_unsignedImEE
0000000000000c5e r _ZNSt8__detail30__integer_to_chars_is_unsignedIyEE
                 U _ZSt21ios_base_library_initv@GLIBCXX_3.4.32
                 U _ZSt4cout@GLIBCXX_3.4
                 U _ZSt4endlIcSt11char_traitsIcEERSt13basic_ostreamIT_T0_ES6_@GLIBCXX_3.4
                 U _ZStlsISt11char_traitsIcEERSt13basic_ostreamIcT_ES5_PKc@GLIBCXX_3.4
0000000000000da4 r __FRAME_END__
0000000000000c70 r __GNU_EH_FRAME_HDR
0000000000020018 D __TMC_END__
0000000000000278 r __abi_tag
0000000000020020 B __bss_end__
0000000000020018 B __bss_start
0000000000020018 B __bss_start__
                 w __cxa_finalize@GLIBC_2.17
0000000000020000 D __data_start
0000000000000a00 t __do_global_dtors_aux
000000000001fd48 d __do_global_dtors_aux_fini_array_entry
0000000000020008 D __dso_handle
0000000000020020 B __end__
000000000001fd40 d __frame_dummy_init_array_entry
                 w __gmon_start__
                 U __libc_start_main@GLIBC_2.34
                 U __stack_chk_fail@GLIBC_2.17
                 U __stack_chk_guard@GLIBC_2.17
0000000000020020 B _bss_end__
0000000000020018 D _edata
0000000000020020 B _end
0000000000000bf0 T _fini
0000000000000878 T _init
0000000000000940 T _start
                 U abort@GLIBC_2.17
0000000000000974 t call_weak_fn
0000000000020018 b completed.0
0000000000020000 W data_start
0000000000000990 t deregister_tm_clones
0000000000000b74 T dot_product
0000000000000a50 t frame_dummy
0000000000000b64 T get_lib_version
0000000000000a58 T main
00000000000009c0 t register_tm_clones


#### Этап 2. Динамическая библиотека (`.so`)

1. Попробуйте собрать `.so` **без** флага `-fPIC` и зафиксируйте результат:
   ```bash
   gcc -c vector_math.c -o vector_math_nopic.o
   gcc -shared -o libmath_broken.so vector_math_nopic.o
   ```

2. Скомпилируйте C-код с флагом PIC и соберите разделяемую библиотеку:
   ```bash
   gcc -c -fPIC vector_math.c -o vector_math_pic.o
   gcc -shared -o libmath_dynamic.so vector_math_pic.o
   ```

3. Слинкуйте C++-код с динамической библиотекой:
   ```bash
   g++ main.o -L. -lmath_dynamic -o app_dynamic
   ```

**Вопросы:**
1. Приведите текст полученной на шаге 1 ошибки. *Комментарий: для создания `.a`
флаг `-fPIC` не нужен, а для `.so` — обязателен. Подробное объяснение механизма,
стоящего за этим ограничением — таблицы GOT и позиционно-независимый код,
— будет дано на четвёртой лекции.*

В моём случае я не получил ошибку, так как использую Colima с виртуализацией aarch64.
Из-за особенностей архитектуры конфликта не возникла.

2. Сравните размеры сегментов `text` для `app_static` и `app_dynamic`
(через `size`). Куда делся код функций библиотеки в динамическом варианте?

text    data     bss     dec     hex filename
2897     728       8    3633     e31 app_static
2832     752       8    3592     e08 app_dynamic

Код функций динамической библиотеки не подставляется
компилятором в сам файл, он остаётся в libmath_dynamic.so, и в рантайме к нему можно обращаться.

#### Этап 3. Ошибка порядка компоновки

1. Попробуйте слинковать программу, 
поменяв аргументы местами (библиотека указана **до** объектного файла):
   ```bash
   g++ -L. -lmath_dynamic main.o -o app_wrong_order
   ```

2. Соберите программу в правильном порядке:
   ```bash
   g++ main.o -L. -lmath_dynamic -o app_correct
   ```

**Вопросы:**
1. Шаг 1 упадёт с ошибкой `undefined reference`. Объясните, почему это происходит, 
используя концепцию множеств компоновщика: `U` (неразрешённые ссылки), 
`D` (определённые символы) и `E` (извлечённые файлы). 

1. Сначала линковщик встречает libmath_dynamic.so, когда объектный файл main.o ещё не обработан. Поэтому в U пока нет ссылок на dot_product и get_lib_version.
2. Если включён режим --as-needed, библиотека считается неиспользуемой на момент её обработки и не добавляется в список необходимых динамических библиотек.
3. После этого обрабатывается main.o. В множество U добавляются ссылки на dot_product и get_lib_version.
4. Линковщик не возвращается к ранее обработанной библиотеке, поэтому эти ссылки остаются неразрешёнными. В результате возникает ошибка undefined reference.


#### Этап 4. Name mangling и `extern "C"`

 1. Откройте `vector_math.h` и закомментируйте блок `#ifdef __cplusplus ... extern "C" ... #endif`.
 2. Попробуйте снова собрать программу.

**Вопросы:**
1. Линковка упадёт с ошибкой `undefined reference`. Выполните `nm main.o | grep dot` и `nm libmath_dynamic.so | grep dot`. Как теперь выглядят имена функций `dot_product` и `get_lib_version` в объектном файле C++? 

/usr/bin/ld: main.o: in function `main':
main.cpp:(.text+0x74): undefined reference to `get_lib_version()'
/usr/bin/ld: main.cpp:(.text+0xb4): undefined reference to `dot_product(int const*, int const*, int)'
collect2: error: ld returned 1 exit status

nm main.o | grep dot 
U _Z11dot_productPKiS0_i

nm libmath_dynamic.so | grep dot
00000000000005a8 T dot_product