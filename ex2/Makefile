CFLAGS = -Wall -Werror
# LDFLAGS = -lm

.PHONY: all

all: servidor cliente

servidor: servidor.c
	gcc $(CFLAGS) servidor.c -o servidor

cliente: cliente.c
	gcc $(CFLAGS) cliente.c -o cliente

clean:
	rm -f servidor
	rm -f cliente
