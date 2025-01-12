# Example

This makefile assumes you have a project structure that looks like:

```txt
├── project_folder_name/
│   ├── class.cpp
│   ├── class.h
│   ├── main_prog.cpp
│   ├── Makefile
│   ├── utils.cpp
│   └── utils.h
```

It'll provide you with the commands `make`, `make clean`, and `make rebuild`

<!-- markdownlint-disable MD010 -->

```make
# Compiler
CXX = g++

# Compiler flags
CXXFLAGS = -std=c++11 -Wall -Wextra -Wpedantic

# Source files
SRCS = main_prog.cpp class.cpp utils.cpp

# Header files
HEADERS = class.h utils.h

# Object files
OBJS = $(SRCS:.cpp=.o)

# Executable name
EXEC = main_prog

# Default target
all: $(EXEC)

# Link object files to create the executable
$(EXEC): $(OBJS)
	$(CXX) $(CXXFLAGS) -o $@ $(OBJS)

# Compile source files into object files
%.o: %.cpp $(HEADERS)
	$(CXX) $(CXXFLAGS) -c $<

# Clean up build files
clean:
	rm -f $(OBJS) $(EXEC)

# Rebuild the project
rebuild: clean all
```

<!-- markdownlint-disable MD010 -->

# `Makefile:n: *** missing separator. Stop.`

This usually happens when you try to indent your makefile with tabs instead of
spaces.

Unfortunately, Codio replaces tabs with spaces by default (ugh). To fix this,
click the `View` button at the top of the Codio project page and disable soft
tabs. Even still, Soft Tabs will sometimes display as though they are disabled,
but will still be typing spaces. Double click the option to disable it for good.

<!-- markdownlint-disable-next-line MD010 -->

In case you need a real tab character: " "

# Writing Your Own Makefile

There are plenty of great tutorials out there on how to write a makefile, but if
you want the fanciest makefile you can possibly make,
[Automatic Variables](https://www.gnu.org/software/make/manual/html_node/Automatic-Variables.html#Automatic-Variables)
are what you're looking for. The provided page documents all these symbols, and
below, we have included a fancier makefile.

<!-- markdownlint-disable MD010 -->

```make
app_name = p5
CPP      = g++
CPPFLAGS = -std=c++20 -Wall -Wpedantic -Wextra

ifdef DEBUG
    CPPFLAGS += -ggdb3 -fsanitize=address
else
    CPPFLAGS += -O3
endif

$(app_name) : program5.o hashtable.o strrecord.o
	$(CPP) $(CPPFLAGS) $^ -o $@

program5.o : program5.cpp
	$(CPP) $(CPPFLAGS) -c $< -o $@

hashtable.o : hashtable.cpp
	$(CPP) $(CPPFLAGS) -c $< -o $@

strrecord.o : strrecord.cpp
	$(CPP) $(CPPFLAGS) -c $< -o $@

clean:
	rm -f ./*.o $(app_name) $(app_name)_*
```

<!-- markdownlint-enable MD010 -->

Makefiles can and do get a lot fancier than this, but there are a few things to
highlight here. The conditional compilation step. If `make DEBUG=1` is entered
into the console, `-ggdb3 -fsanitize=address` will be added to the compiler
flags, otherwise we compile with optimisations. I once knew someone who's
makefile would check the user running the command and would compile with
optimisation flags if the professor's account was compiling.

## Pre-Processors

Pre-Processors are a very broad in C, and it's worth looking into their power
individually. For the C people reading this, do not use `#define` for const,
it's bad practice!

On the topic of compiling, you can define Conditional Compilation within your
code to enable/disable blocks of code based on your compile settings. Let's say
you want debug output, but it slows down your program's execution time far too
much. Well, Pre-Processors to the rescue.

```cpp
Foo a;
a.doer();
#ifdef PRINTER
std::cout << a.toStr() << std::endl;
#endif
```

You can simply add the flag `-DPRINTER` to your compiler flags to enable this
block of code, otherwise it will not be included!
