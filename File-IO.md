# Examples

The following code snippets assume you have this at the top of your file.

```cpp
#include <fstream>
#include <iostream>
#include <sstream>
#include <stdexcept>
#include <string>

using namespace std; // this is bad practice, but it makes
                     // the following snippets less verbose
```

Although the subsequent examples use `int`, if you had a file with with
whitespace separated words, then you could parse them in the exact same way just
by changing `int` to `string`.

## Reading From Input Files

### Fixed Number of Inputs Per Line

Assuming you have an input file with the form:

```txt
1 2
3 4
5 6
```

You can easily parse this using streams.

```cpp
void print_lines(string input_file_name) {
    ifstream ifs(input_file_name); // open the input file into a file stream

    if (!ifs.is_open()) {
        throw runtime_error("Couldn't open file!");
    }

    string line;
    int first_num, second_num;
    while (getline(ifs, line)) { // read lines from `ifs` into `line`
        istringstream line_sstream(line); // open `line` as a stream

        line_sstream >> first_num;
        line_sstream >> second_num;

        cout << "parsed " << first_num << " and " << second_num << endl;
    }

    ifs.close()
}
```

### Variable Number of Input Per Line

Assuming you have an input file with the form:

```txt
1 2
3 4 5 6
7
```

You can parse it in almost exactly the same way as the previous example, except
using a `while` loop to handle the variable amount of numbers per line.

```cpp
void print_dynamic_lines(string input_file_name) {
    ifstream ifs(input_file_name); // open the input file into a file stream

    if (!ifs.is_open()) {
        throw runtime_error("Couldn't open file!");
    }

    string line;
    int curr_num;
    while (getline(ifs, line)) { // read lines from `ifs` into `line`
        istringstream line_sstream(line); // turn `line` into a stream

        cout << "[ ";
        while (line_sstream >> curr_num) { // terminates when you've
            cout << curr_num << " ";       // exhausted the entire stream
        }
        cout << "]" << endl;
    }

    ifs.close()
}
```

## Writing to Output Files

Again, streams make this really easy. The code looks very similar to the
previous examples, except the direction of the arrows is flipped.

```cpp
void write_to_file(string input_file_name) {
    ofstream ofs(input_file_name); // open output file into a file stream

    if (!ofs.is_open()) {
        throw runtime_error("Couldn't open file!");
    }

    ofs << "first line in the file" << endl;

    int nums[] = {2, 4, 8, 16, 32, 64};

    ofs << "( ";
    for (int num : nums) {
        ofs << num << " ";
    }
    ofs << ")" << endl;

    ofs.close()
}
```

This code will create a new file (if necessary) and it'll look like this:

```txt
first line in the file
( 2 4 8 16 32 64 )
```

# Further Reading

- [streams - G4G](https://www.geeksforgeeks.org/basic-input-output-c/)
- [`ifstream` - cpp reference](https://cplusplus.com/reference/fstream/ifstream/)
- [`istringstream` - cpp reference](https://cplusplus.com/reference/sstream/istringstream/)
