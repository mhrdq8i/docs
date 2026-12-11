ws# Memory Management

## Memory Segmentation Schema

```bash
            +------------------+
            |                  |
    ⌈       |  Code Segment    |    Binary of source code
 Static     |                  |
 Memory     +------------------+
 Layout     |                  |
    ⌊       |  Data Segment    |    Static, Global variables & Constants
            |                  |
            +------------------+
            |                  |
    ⌈       |  Heap Segment    |    Dynamic variable size allocation
 Dynamic    |                  |
 Memory     +------------------+
 Layout     |                  |
    ⌊       |  Stack Segment   |    Local variables & functions
            |                  |
            +------------------+
```

- Initialized (data)
- Uninitialized (bss)
- Read-Only Section
- Read-Write Section

## Sections

ELF/EXE OS file structure

| Section | Contents | Access |
| - | - | - |
| .text | Machine code | read + execute |
| .rodata | Constant data (string literals, tables) | read-only |
| .data | Initialized global data | read + write |
| .bss | Uninitialized global data (zeroed) | read + write |

## Data Segment

```bash
High addresses
+---------------------------+
| Stack                     |  ← grows downward ↓
| - local variables         |
| - function call frames    |
| - return addresses        |
| - saved registers         |
+---------------------------+
|          ...              |  (empty space)
+---------------------------+
| Heap                      |  ← grows upward ↑
| - dynamic allocations     |
+---------------------------+
| .bss                      |  read/write (zeroed)
| - uninitialized globals   |
+---------------------------+
| .data                     |  read/write (initialized)
| - initialized globals     |
| - static variables        |
+---------------------------+
| .rodata                   |  read-only
| - string literals         |
| - constants               |
+---------------------------+
| .text                     |  read + execute
| - machine instructions    |
+---------------------------+
Low addresses
```

📜 .text و .rodata → داخل Code/Text Segment

این بخش نیز در عمل درست است، اما باید دقت کرد که .rodata «داده» است، نه «کد». با این حال، چون هر دو فقط‌خواندنی هستند (.text حتی اجراپذیر)، لینکر معمولاً آن‌ها را در یک سگمنت فقط‌خواندنی مشترک به نام Text Segment (یا Code Segment) قرار می‌دهد:

    .text: دستورالعمل‌های ماشین → خواندن + اجرا.

    .rodata: داده‌های ثابت (String Literalها، جدول‌ها) → فقط خواندن.

گاهی لینکرها .rodata را در یک سگمنت فقط‌خواندنی جداگانه قرار می‌دهند، اما در هر صورت هرگز با داده‌های قابل نوشتن (.data/.bss) در یک سگمنت قرار نمی‌گیرد.

### Section (file) + Segment (memory)

| Sections | Typical segment | Key characteristic |
| :--- | :--- | :--- |
| **`.data` + `.bss`** | **Data Segment** | **Writable** |
| **`.text` + `.rodata`** | **Code/Text Segment** | **Read-only** (`.text` is also executable) |

## Share Memory Structure For a Thread

```bash
+--------------------+
|    ...             |
|    Code     ┑      |
|    Data  section   |
|    Heap     ┙      |
|    as same as      |
|    above           |
|    ...             |
+--------------------+
|   Stack (Thread 1) |      Share the stack segment
|                    |
|   Local Variables  |
|   and Functions    |
|                    |
+--------------------+
|   Stack (Thread 2) |
|                    |
|   Local Variables  |
|   and Functions    |
|                    |
+--------------------+
|   Stack (Thread 3) |
|                    |
|   Local Variables  |
|   and Functions    |
|                    |
+--------------------+
```

## Memory Section by Threads

| Memory Region                                                                                               | Shared | Private |
| ----------------------------------------------------------------------------------------------------------- | ------ | ------- |
| Code Segment (Text)                                                                                         | Yes    | No      |
| Data Segment (**Initialized** global/static variables) <br> BSS (**Uninitialized** global/static variables) | Yes    | No      |
| Heap                                                                                                        | Yes    | No      |
| Mapped Memory                                                                                               | Yes    | No      |
| Thread-Local Storage (TLS)                                                                                  | No     | Yes     |
| Stack                                                                                                       | No     | Yes     |
| Registers (CPU)                                                                                             | No     | Yes     |

??? "Expand to show more images"

    ![pic1](../../assets/mm/memory-layout-in-c.png)
    ![pic2](../../assets/mm/memory-layout-in-c-2.jpg)
    ![pic3](../../assets/mm/memory-layout-section.jpg)

## External Resources

- [Memory Management in Operating System][MM-in-OS]
- [Memory Layout of C Programs][ML-of-C-Programs]
- [Memory Segmentation in 8086 Microprocessor][MS-in-8086-MP]
- [C Memory Division Text (code segment), Data and BSS][code-segment-data-bss]
- [Memory Management on C programming][MM-in-C]
- [Memory Layout in C][ML-in-C]

### How Does C Code Become Assembly

The compiler does a lot of stuff to **[translate C code to assembly]**

- Choose assembly instructions to implement C oeprations
- Implement C conditionals and loops using jumps and branches
- Choose registers and memory locations to store data
- Move data among the registers and memory to satifisy dependecies
- Coordinate function calls
- Try to make the assembly fast.

<!-- external links -->

[MM-in-OS]: https://www.geeksforgeeks.org/memory-management-in-operating-system/
[ML-of-C-Programs]: https://www.geeksforgeeks.org/memory-layout-of-c-program
[MS-in-8086-MP]: https://www.geeksforgeeks.org/memory-segmentation-8086-microprocessor
[code-segment-data-bss]: https://wahyu-ehs.medium.com/c-memory-division-text-code-segment-data-and-bss-ef7d76831d8b
[MM-in-C]: https://wahyu-ehs.medium.com/memory-management-on-c-programming-ce30135cfbcb
[ML-in-C]: https://www.javatpoint.com/memory-layout-in-c
[translate C code to assembly]: https://www.xta0.me/2021/07/13/MIT-6172-5.html
