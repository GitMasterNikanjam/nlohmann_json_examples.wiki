
Since `nlohmann/json` is header-only, you can simply download the header file from the [GitHub repository](https://github.com/nlohmann/json):

1. Download the header file from the latest release.
   - Link: [nlohmann/json GitHub Releases](https://github.com/nlohmann/json/releases)
   
2. Include the header file in your project. Copy it to your `include` directory or any relevant directory in your project.

### 2. Use nlohmann/json in Your C++ Programs

#### Step 1: Include the JSON Header in Your Source Code

```cpp
#include <nlohmann/json.hpp>
```

You can now use `nlohmann::json` as a type in your code. It's typically aliased as `json` for easier use:

```cpp
using json = nlohmann::json;
```

#### Step 2: Sample C++ Program with `nlohmann/json`

Here is a full example showing how to use the library in a C++ program:

```cpp
#include <iostream>
#include <nlohmann/json.hpp>

using json = nlohmann::json;

int main() {
    // Create a JSON object
    json j;
    j["name"] = "Alice";
    j["age"] = 25;
    j["is_student"] = true;
    j["skills"] = {"C++", "Python", "JavaScript"};

    // Serialize JSON to string
    std::string jsonString = j.dump();
    std::cout << "Serialized JSON: " << jsonString << std::endl;

    // Parse JSON from string
    json parsed = json::parse(jsonString);
    std::cout << "Name: " << parsed["name"] << std::endl;
    std::cout << "Age: " << parsed["age"] << std::endl;

    return 0;
}
```

#### Step 3: Compile the Program

##### If you manually included the header file:

You can compile this program using any C++ compiler. For example, using **g++**:

```bash
g++ -std=c++11 -o my_program main.cpp
```
