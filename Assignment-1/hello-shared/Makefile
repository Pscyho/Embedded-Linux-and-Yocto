CROSS_COMPILE ?= aarch64-linux-
CC := $(CROSS_COMPILE)gcc

CFLAGS  := -Wall -Wextra -O2
LDFLAGS := -Wl,-rpath,'$$ORIGIN'

.PHONY: all clean

all: hello libmessage.so

message.o: message.c message.h
	$(CC) $(CFLAGS) -fPIC -c -o $@ $<

libmessage.so: message.o
	$(CC) -shared -Wl,-soname,libmessage.so -o $@ $<

main.o: main.c message.h
	$(CC) $(CFLAGS) -c -o $@ $<

hello: main.o libmessage.so
	$(CC) -o $@ $< -L. -lmessage $(LDFLAGS)

clean:
	rm -f hello libmessage.so main.o message.o
