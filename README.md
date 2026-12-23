# ft_printf

A custom formatted-output library written in C for the 1337 / 42 Network curriculum. It uses variadic arguments and individual format handlers to produce output and report its length.

## Supported conversions

| Conversion | Output |
| --- | --- |
| `%c` | Character |
| `%s` | String |
| `%p` | Pointer address |
| `%d`, `%i` | Signed decimal |
| `%u` | Unsigned decimal |
| `%x`, `%X` | Lowercase / uppercase hexadecimal |
| `%%` | Literal percent sign |

This is a subset of standard printf; flags, field width and precision are not implemented.

## Build

```sh
git clone https://github.com/aelasefa/ft_printf.git
cd ft_printf
make
```

The Makefile builds the bundled Libft helpers and links them with the format handlers into `libftprintf.a`.

Save as `example.c`:

```c
#include "ft_printf.h"

int main(void)
{
    ft_printf("Number: %d, Hex: %x, String: %s\n", 42, 42, "hello");
    return (0);
}
```

```sh
cc -Wall -Wextra -Werror example.c libftprintf.a -o example
./example
```

Intended output: `Number: 42, Hex: 2a, String: hello`. On Apple Silicon, the multi-conversion smoke test currently fails due to the way the variadic argument list is forwarded; the build itself succeeds. This portability issue is not fixed here.

## Code layout

- `ft_printf.c`: variadic entry point and format dispatch.
- `print_*.c`: format-specific output.
- `libft/`: bundled helper library.

Use `make clean`, `make fclean` or `make re` for build cleanup and rebuilding.
