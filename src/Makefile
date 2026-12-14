
ifeq ($(OS),Windows_NT)
  BIN := abc.exe
else
  BIN := abc
endif

all:
	gcc -O3 -fexpensive-optimizations -flto *.c -o $(BIN)
