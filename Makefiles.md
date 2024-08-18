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

## `Makefile:n: *** missing separator. Stop.`

This usually happens when you try to indent your makefile with tabs instead of spaces.

Unfortunately, Codio replaces tabs with spaces by default (ugh). To fix this,
click the `View` button at the top of the Codio project page and disable soft tabs.

In case you need a real tab character: "	"
