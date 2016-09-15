### incorrect checksum for freed object - object was probably modified after being freed.
### *** set a breakpoint in malloc_error_break to debug

Ce problème peut être du lors du mauvaise allocation dynamique avec malloc.

Problème :

`char *ptr;`

`ptr = (char *)malloc(sizeof(char) * 10);`

Solution :

`char *ptr;`

`ptr = (char *)malloc(sizeof(ptr) * 10);`

Ne pas mettre le type a sizeof mais directement la variable.
