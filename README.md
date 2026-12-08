# libft

A C library written from scratch: 34 functions (libc rewrites, string helpers, output to a file descriptor) and 9 linked-list functions, built into the static archive `libft.a`.

![The example below compiled against libft.a and run in a terminal](assets/demo.gif)

## Example

```c
#include <stdio.h>
#include "libft.h"

int	main(void)
{
	char	**parts = ft_split("  42,  -17 ,,1000  ", ',');
	t_list	*list = NULL;
	int		total = 0;
	char	*sum;

	for (int i = 0; parts[i]; i++)
	{
		ft_lstadd_back(&list, ft_lstnew(ft_strtrim(parts[i], " ")));
		printf("[%s] ", (char *)ft_lstlast(list)->content);
		total += ft_atoi(parts[i]);
		free(parts[i]);
	}
	free(parts);
	sum = ft_itoa(total);
	printf("\n%d numbers, sum %s\n", ft_lstsize(list), sum);
	free(sum);
	ft_lstclear(&list, free);
}
```

```
[42] [-17] [1000]
3 numbers, sum 1025
```

## What is in it

| Group | Functions |
|---|---|
| Characters | `ft_isalpha` `ft_isdigit` `ft_isalnum` `ft_isascii` `ft_isprint` `ft_toupper` `ft_tolower` |
| Memory | `ft_memset` `ft_bzero` `ft_memcpy` `ft_memmove` `ft_memchr` `ft_memcmp` `ft_calloc` |
| libc strings | `ft_strlen` `ft_strlcpy` `ft_strlcat` `ft_strchr` `ft_strrchr` `ft_strncmp` `ft_strnstr` `ft_strdup` |
| Numbers | `ft_atoi` `ft_itoa` |
| String helpers | `ft_substr` `ft_strjoin` `ft_strtrim` `ft_split` `ft_strmapi` `ft_striteri` |
| Output to an fd | `ft_putchar_fd` `ft_putstr_fd` `ft_putendl_fd` `ft_putnbr_fd` |
| Lists (`make bonus`) | `ft_lstnew` `ft_lstadd_front` `ft_lstadd_back` `ft_lstsize` `ft_lstlast` `ft_lstdelone` `ft_lstclear` `ft_lstiter` `ft_lstmap` |

## How it works

- `ft_memmove` copies forward when the destination is below the source and backward otherwise, so overlapping ranges come out right.
- `ft_calloc` returns `NULL` when `nmemb != 0 && size > SIZE_MAX / nmemb`, before multiplying the arguments.
- `ft_atoi` accumulates in a `long long` and checks against `LONG_MAX` before adding each digit. If the value would pass `LONG_MAX`, it returns `(int)LONG_MAX` for positive input or `(int)LONG_MIN` for negative input.
- `ft_split` counts the words first, allocates `count + 1` pointers and fills them, so repeated separators give no empty strings (the `,,` above).
- `ft_putstr_fd` writes in chunks of at most `WRITE_MAX` (2147479552 bytes, the most Linux `write` moves in one call) and stops on a write error.

## Build

```sh
make            # libft.a with the 34 core functions
make bonus      # the same archive with the list functions added
cc -Wall -Wextra -Werror main.c libft.a
```
