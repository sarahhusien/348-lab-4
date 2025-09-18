CC = gcc

CFLAGS = -c -Wall

OBJECTS = main.o isOdd.o

all: main

main: $(OBJECTS)
	$(CC) $(OBJECTS) -o abc

%.o: %.c
	$(CC) $(CFLAGS) $<

clean:
	rm -rf *.o abc